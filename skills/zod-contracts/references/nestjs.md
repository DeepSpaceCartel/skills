# Zod contracts in NestJS

NestJS 12 accepts any [Standard Schema](https://standardschema.dev/) library, Zod included,
with no adapter package. The validation pipe needs Nest 12.1 or later.

## Bind both directions

```ts
// file: apps/api/src/setup.ts
import {
  type INestApplication,
  StandardSchemaSerializerInterceptor,
  StandardSchemaValidationPipe,
} from '@nestjs/common';
import { Reflector } from '@nestjs/core';

export function useContracts(app: INestApplication) {
  app.useGlobalPipes(new StandardSchemaValidationPipe());
  app.useGlobalInterceptors(new StandardSchemaSerializerInterceptor(app.get(Reflector)));
}
```

Both leave alone any parameter or handler that declares no schema. That makes them safe to
bind globally, and it means a forgotten schema is silent: a body without one arrives
unvalidated, and a response without one goes out whole.

## Requests

`schema` works on `@Body()`, `@Query()` and `@Param()`, on the whole object or on one property.

```ts
// file: apps/api/src/teams.controller.ts
import { Body, Controller, Get, Param, Post, Query } from '@nestjs/common';
import * as z from 'zod';

const TeamId = z.uuid().brand<'TeamId'>();
const ListMembers = z.object({ limit: z.coerce.number().int().min(1).max(100).default(20) });

@Controller('teams')
export class TeamsController {
  @Get(':id/members')
  members(
    @Param('id', { schema: TeamId }) id: z.output<typeof TeamId>,
    @Query({ schema: ListMembers }) query: z.output<typeof ListMembers>,
  ) {
    return { id, limit: query.limit };
  }

  @Post('invitations')
  invite(@Body('email', { schema: z.email() }) email: string) {
    return { email };
  }
}
```

- The handler gets the schema's **output**, so type the parameter with `z.output`. With
  `new StandardSchemaValidationPipe({ transform: false })` it gets the original input; type it
  with `z.input`.
- Nothing ties the parameter's type to its schema. Infer the type from the same schema.
- Custom decorators from `createParamDecorator()` are skipped unless the pipe has
  `validateCustomDecorators: true`.
- The older pattern of a hand-written `ZodValidationPipe` is in the docs to show how pipes
  work. They recommend the built-in pipe for production.

## Errors

A failed request gets a 400 whose `message` is a list of strings such as
`"title: Too small: expected string to have >=1 characters"`. To send a structured body, pass
`exceptionFactory`. It receives the issues, each with a `message` and an optional `path`
whose segments are keys or objects with a `key`. `errorHttpStatusCode` changes only the
status. For the body's format see [rfc9457](../../rfc9457/SKILL.md).

## Responses

`@SerializeOptions({ schema })` on a handler or a controller selects the schema; the handler's
wins. The interceptor runs the returned value through it and sends the output.

- **An array is serialized element by element.** Pass the item's schema. An envelope such as
  `{ items, nextCursor }` is an object, so its schema covers the whole thing.
- `null`, `undefined`, primitives and `StreamableFile` are sent unchanged.
- **A mismatch is a 500.** The issues go to the log, not to the client. Cover each response
  in a test, or a renamed column surfaces in production (this pack's advice).
- The inferred return type isn't enforced by the decorator. Annotate the handler with the
  contract's type if you want the compiler to help.

## Dates

The interceptor *parses* the returned value, so it runs the input-to-output direction. A
`Date` under `z.iso.datetime()` gives a 500, and so does a `Date` under an ISO-to-`Date` codec
(checked). Two ways that work:

1. Keep the contract in strings and convert in the service: `row.createdAt.toISOString()`.
2. With a codec in the contract, encode in the handler and check the wire side:

```ts
// file: apps/api/src/events.controller.ts
import { Controller, Get, SerializeOptions } from '@nestjs/common';
import * as z from 'zod';

const isoDate = z.codec(z.iso.datetime(), z.date(), {
  decode: (text) => new Date(text),
  encode: (date) => date.toISOString(),
});
const Event = z.object({ name: z.string(), at: isoDate });

@Controller('events')
export class EventsController {
  @Get('next')
  @SerializeOptions({ schema: z.input(Event) })
  next() {
    return z.encode(Event, { name: 'launch', at: new Date(0) });
  }
}
```

The browser then gets a `Date` from `Event.parse(json)`. An inverted codec in
`@SerializeOptions()` also sends the right JSON, but the browser can't parse with that same
schema (checked), so it is no longer one contract.

## OpenAPI

`@nestjs/swagger` reads the `schema` of route parameters and converts it itself for libraries
with Standard JSON Schema, which Zod has since 4.2. It asks for the `openapi-3.0` target. Pass
a `standardSchemaConverter` to `SwaggerModule.createDocument()` only to take over the
conversion.

**Responses need one more line.** `@SerializeOptions({ schema })` alone leaves the response
without a schema in the document (checked on 12.1.3). Name it again:

```ts
// file: apps/api/src/documented.controller.ts
import { Controller, Get, SerializeOptions } from '@nestjs/common';
import { ApiOkResponse } from '@nestjs/swagger';
import { Document } from '@acme/contracts/documents';
import { DocumentsService } from './documents.service.js';

@Controller('documented')
export class DocumentedController {
  constructor(private readonly documents: DocumentsService) {}

  @Get('latest')
  @SerializeOptions({ schema: Document })
  @ApiOkResponse({ standardSchema: Document })
  latest() {
    return this.documents.latest();
  }
}
```

`standardSchema` is in the package's source and public types, but the docs chapters don't
mention it, so check it again when you upgrade. It converts the output side, and a schema with
a `.meta({ id })` lands in `components.schemas` (checked). For a list, pass `z.array(Document)` here,
while `@SerializeOptions()` keeps the item. Don't pass a Zod schema as `schema`: that option
takes a raw OpenAPI object, and Zod's internals end up in the document.

## Sources

[docs.nestjs.com](https://github.com/nestjs/docs.nestjs.com) at commit
`35fce711143a8d88e596ded3155baf455c9ea6d9`:

- [application/validation.md](https://github.com/nestjs/docs.nestjs.com/blob/35fce711143a8d88e596ded3155baf455c9ea6d9/content/application/validation.md):
  the pipe, its options, coercion, error shape.
- [application/serialization.md](https://github.com/nestjs/docs.nestjs.com/blob/35fce711143a8d88e596ded3155baf455c9ea6d9/content/application/serialization.md):
  the interceptor, arrays, 500 on mismatch.
- [pipes.md](https://github.com/nestjs/docs.nestjs.com/blob/35fce711143a8d88e596ded3155baf455c9ea6d9/content/pipes.md):
  the hand-written pipe and the advice to use the built-in one.
- [openapi/introduction.md](https://github.com/nestjs/docs.nestjs.com/blob/35fce711143a8d88e596ded3155baf455c9ea6d9/content/openapi/introduction.md)
  and [types-and-parameters.md](https://github.com/nestjs/docs.nestjs.com/blob/35fce711143a8d88e596ded3155baf455c9ea6d9/content/openapi/types-and-parameters.md):
  conversion of parameter schemas; raw definitions.

Others:

- [nestjs/agent-skills, validation.md](https://github.com/nestjs/agent-skills/blob/5e70f0b0b142d79a3da6004b0e6fd09fb8c260d9/plugins/nestjs/skills/nestjs-feature/references/validation.md):
  the 12.1 minimum.
- [nestjs/swagger 12.1.3, api-response.decorator.ts](https://github.com/nestjs/swagger/blob/dba43d67cfebd36b782d32bccf0101a87224165c/lib/decorators/api-response.decorator.ts)
  and [response-object-factory.ts](https://github.com/nestjs/swagger/blob/dba43d67cfebd36b782d32bccf0101a87224165c/lib/services/response-object-factory.ts):
  `standardSchema`.
- [Zod codecs.mdx](https://github.com/colinhacks/zod/blob/e3309646b9165cffa3e0af305d9c01f6167bc2da/packages/docs/content/codecs.mdx):
  `encode`, `decode`, `invertCodec`.
