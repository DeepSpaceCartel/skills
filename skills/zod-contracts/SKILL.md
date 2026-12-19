---
name: zod-contracts
description: One Zod 4 schema as the contract between a TypeScript API and its web front end in a monorepo - project-agnostic. Covers input and output types, strict and loose objects, optional/nullable/default, query-string coercion, refinements, transforms, codecs for dates, branded ids, discriminated unions, error formatting, metadata and registries, z.toJSONSchema and its unrepresentable types, NestJS `schema` options with StandardSchemaValidationPipe and StandardSchemaSerializerInterceptor, OpenAPI from the same schemas, parsing responses and forms in the browser, a shared contracts package, zod vs zod/mini vs zod/v4/core, and which contract changes break which side. Use when writing or reviewing shared request or response schemas, validating NestJS input or output with Zod, sharing types with a Next.js or other client, or changing a field both sides use. Not for OpenAPI document design (see openapi), JSON Schema itself (see json-schema), error body format (see rfc9457) or who may see a record (see access-control).
---

# Zod contracts

Write each request and response once, as a Zod schema in a package both applications import.
The API validates with it, the front end parses with it, TypeScript infers the types from it,
and the OpenAPI description is generated from it.

Written against **Zod 4.6.7** and the **NestJS 12** docs on 2026-12-18. Examples ran on Zod
4.6.7, `@nestjs/common` 12.7.3 and `@nestjs/swagger` 12.1.3. "Checked" marks behaviour seen in
those runs that the docs don't state.

## Rules

The behaviour in each rule comes from the docs or a check. What to do about it
in rules 2, 5, 6, 7 and 9 is a recommendation (this pack's advice).

1. **Describe the wire, not the database row.** JSON has no `Date`, `bigint`, `Map` or `Set`,
   and `z.toJSONSchema()` throws on them. Use `z.iso.datetime()` for a timestamp and convert
   at the edge, or use a [codec](references/schemas.md#dates-and-codecs).
2. **Keep request and response schemas apart.** A client sends a title; the API answers with
   an id and timestamps. One schema for both ends up with fields optional that never are.
3. **Name the side of the type you mean.** `z.infer` is `z.output`: the value after parsing.
   A form or client that builds a request needs `z.input`, where a defaulted field is optional.
4. **Run every response through its schema.** A TypeScript return type removes nothing at run
   time. `z.object()` strips undeclared keys, so a parsed response is an allowlist and a new
   database column can't leak.
5. **Choose the object kind on purpose.** `z.object()` strips unknown keys,
   `z.strictObject()` rejects them, `z.looseObject()` keeps them. Never use strict for a
   response the client reads: the next added field would break every open browser tab. Never
   use loose for one the API sends: it defeats rule 4.
6. **Put defaults on the create schema only.** Zod 4 applies a default inside an optional
   field too, so `.partial()` of a schema with defaults writes values the caller never sent.
7. **Don't trust the JSON Schema to hold every rule.** A `.refine()` leaves no trace in it
   (checked). Say the rule in `.meta({ description })`, and keep validating with Zod.
8. **Let the API decide.** The same schema in the browser gives faster messages. Requests
   also come from scripts and older versions of the app, so the API validates every one.
9. **Change a contract in steps that both old and new code accept.** The two sides never
   switch at the same moment. See [changing a contract](references/changing-contracts.md).

Validation says a request is well formed, not that this user may make it: see
[access-control](../access-control/SKILL.md).

## Example

The contract, in a shared package:

```ts
// file: packages/contracts/src/documents.ts
import * as z from 'zod';

export const DocumentId = z.uuid().brand<'DocumentId'>();
export type DocumentId = z.output<typeof DocumentId>;

export const Visibility = z.enum(['team', 'private']);

const writable = {
  title: z.string().trim().min(1).max(200),
  visibility: Visibility,
};

export const CreateDocument = z.strictObject({
  ...writable,
  visibility: Visibility.default('private'),
});
export type CreateDocumentInput = z.input<typeof CreateDocument>; // visibility optional
export type CreateDocument = z.output<typeof CreateDocument>; // visibility present

export const UpdateDocument = z.strictObject(writable).partial(); // no defaults here
export type UpdateDocument = z.output<typeof UpdateDocument>;

export const Document = z
  .object({
    id: DocumentId,
    title: z.string(),
    visibility: Visibility,
    createdAt: z.iso.datetime(),
    archivedAt: z.iso.datetime().nullable(),
  })
  .meta({ id: 'Document', description: 'A document in a project' });
export type Document = z.output<typeof Document>;
```

The API, with the pipe and the interceptor bound globally
([setup](references/nestjs.md#bind-both-directions)):

```ts
// file: apps/api/src/documents.controller.ts
import { Body, Controller, Get, Param, Post, SerializeOptions } from '@nestjs/common';
import { CreateDocument, Document, DocumentId } from '@acme/contracts/documents';
import { DocumentsService } from './documents.service.js';

@Controller('documents')
@SerializeOptions({ schema: Document })
export class DocumentsController {
  constructor(private readonly documents: DocumentsService) {}

  @Post()
  create(@Body({ schema: CreateDocument }) body: CreateDocument) {
    return this.documents.create(body); // extra columns are stripped on the way out
  }

  @Get(':id')
  findOne(@Param('id', { schema: DocumentId }) id: DocumentId) {
    return this.documents.findOne(id);
  }
}
```

The front end:

```ts
// file: apps/web/src/create-document.ts
import { Document, type CreateDocumentInput } from '@acme/contracts/documents';

export async function createDocument(input: CreateDocumentInput): Promise<Document> {
  const response = await fetch('/api/documents', {
    method: 'POST',
    headers: { 'content-type': 'application/json' },
    body: JSON.stringify(input),
  });
  if (!response.ok) throw new Error(`Creating the document failed: ${response.status}`);
  return Document.parse(await response.json());
}
```

`const document: Document = await response.json()` also compiles, because `json()` returns
`any`. It checks nothing, and a mismatch shows up later, somewhere else.

## Common mistakes

| Mistake | What happens | Instead |
|---|---|---|
| `z.coerce.boolean()` on a query string | `"false"` becomes `true` | `z.stringbool()` |
| `z.date()` in a response | `z.toJSONSchema()` throws, and the browser receives a string | `z.iso.datetime()` |
| `.optional()` for a value that may be `null` | `null` is rejected | `.nullable()`, or `.nullish()` for both |
| Returning a `Date` under `z.iso.datetime()` | Nest answers 500 | `toISOString()` in the service |
| An array schema in `@SerializeOptions()` | Nest applies it to each element: 500 | the schema of one item |
| `.transform()` in a shared schema | It can't be encoded, and its output has no JSON Schema | a codec, or convert after parsing |
| Sending Zod's messages as an API promise | The wording is the library's | your own error codes (see [rfc9457](../rfc9457/SKILL.md)) |
| Copying a Zod 3 snippet (`invalid_type_error`, `error.flatten()`) | removed or deprecated in Zod 4 | `error`, `z.flattenError()` |

## Where to look

| Reference | Covers |
|---|---|
| [`references/schemas.md`](references/schemas.md) | Input and output, object kinds, absent values, coercion, refinements, unions, brands, dates and codecs |
| [`references/json-schema.md`](references/json-schema.md) | `z.toJSONSchema()` options, what can't be represented, metadata, registries, use in OpenAPI |
| [`references/nestjs.md`](references/nestjs.md) | The validation pipe, the serializer interceptor, error bodies, Swagger |
| [`references/package-and-client.md`](references/package-and-client.md) | The contracts package, one zod copy, zod/mini and zod/v4/core, responses and forms in the browser |
| [`references/changing-contracts.md`](references/changing-contracts.md) | Which change breaks which side, unknown enum values, deploy order |

Related: [openapi](../openapi/SKILL.md), [json-schema](../json-schema/SKILL.md),
[semver](../semver/SKILL.md), [nextjs](../nextjs/SKILL.md).
