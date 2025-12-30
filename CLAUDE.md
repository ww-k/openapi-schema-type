# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# OpenAPI Schema Type

## Project Overview

This is a TypeScript type definition library for OpenAPI Schema objects that provides complete type definitions for both OpenAPI 3.2 and 3.1 specifications based on JSON Schema 2020-12.

### Key Features

- ✅ Complete OpenAPI 3.2 and 3.1 Schema object support
- ✅ Based on JSON Schema 2020-12 specification
- ✅ Includes all official vocabularies: Core, Applicator, Unevaluated, Validation, Meta-Data, Format, Content
- ✅ Excludes boolean values to conform to OpenAPI specification
- ✅ Supports OpenAPI-specific extension fields (`x-*`)
- ✅ Supports Reference objects with `$ref`, `summary`, and `description` fields
- ✅ Full TypeScript type safety and documentation

### Architecture

The project is structured as follows:

- `index.d.ts` - Main entry point that exports both OpenAPI 3.1 and 3.2 schema types
- `typings/` - Contains generated TypeScript type definitions for OpenAPI 3.1 and 3.2
- `src/` - Contains the source JSON schema files used to generate TypeScript types
- `tests/` - Contains example usage of the type definitions

The core type definitions are generated from official OpenAPI JSON schema files and provide comprehensive coverage of the entire OpenAPI specification.

### Main Type Definitions

The package provides two main namespaces:
- `IOpenAPISpec32` - OpenAPI 3.2 specification types
- `IOpenAPISpec31` - OpenAPI 3.1 specification types

Key types include:
- `SchemaObject` - The main schema object type
- `ReferenceObject` - Reference object with `$ref` support
- `OpenAPIDocument` - Complete OpenAPI document type
- `ComponentsObject` - Components object with reusable schemas
- Various operation, parameter, response, and security types

## Development Commands

### Installing Dependencies

```bash
npm install
```

### Type Checking

This is a TypeScript type-only package, so you can check types with:

```bash
npx tsc --noEmit
```

### Testing

Currently, there are no automated tests configured in the package.json, but there's a usage example in `tests/index.ts` that demonstrates how to use the type definitions.

To run a basic validation of the types, you can:

```bash
# Create a simple test file and type check it
npx tsc tests/index.ts --noEmit
```

### Building

This package doesn't require a build process as it's entirely type definitions. The `index.js` file simply throws an error as it's meant to be a type-only package.

## Usage Guidelines

To use these types in your project:

1. Install the package: `npm install openapi-schema-type`
2. Import the types you need using ES6 module syntax:
   ```typescript
   // Import specific types
   import { InfoObject, SchemaObject, ReferenceObject, ComponentsObject } from "openapi-schema-type";

   // OpenAPI 3.2 specific types can be used directly
   const info: InfoObject = {
     title: "My API",
     version: "1.0.0"
   };

   const schema: SchemaObject = {
     type: "object",
     properties: {
       name: { type: "string" }
     }
   };
   ```

The package exports all type definitions as named exports, which can be imported directly using ES6 module syntax.

## Important Notes

- This package only provides TypeScript types - there is no runtime JavaScript code
- The `index.js` file throws an error as this is a type-only package
- All type definitions are based on official OpenAPI specifications
- The schema files in `src/` are the source of truth for generating the type definitions
- Extension fields (starting with `x-`) are supported through the `SpecificationExtensions` type