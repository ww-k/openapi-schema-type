# OpenAPI Schema Type

OpenAPI Schema 对象的 TypeScript 类型定义。

## 简介

本项目提供了 OpenAPI 3.2 和 3.1 规范中 Schema 对象的完整 TypeScript 类型定义。它基于 JSON Schema 2020-12 规范，特别针对 OpenAPI 的使用场景进行了优化，提供了类型安全的方式来定义和使用 OpenAPI Schema。

## 特性

- ✅ 完整的 OpenAPI 3.2 和 3.1 Schema 对象支持
- ✅ 基于 JSON Schema 2020-12 规范
- ✅ 包含所有官方词汇表：
  - **Core**: 核心标识和引用机制（`$id`, `$ref`, `$schema` 等）
  - **Applicator**: 应用器，定义如何应用子模式（`properties`, `items`, `allOf` 等）
  - **Unevaluated**: 处理未求值位置（`unevaluatedItems`, `unevaluatedProperties`）
  - **Validation**: 验证约束（`type`, `minimum`, `maxLength` 等）
  - **Meta-Data**: 元数据注解（`title`, `description`, `examples` 等）
  - **Format**: 格式注解（`format`）
  - **Content**: 内容编码（`contentEncoding`, `contentMediaType` 等）
- ✅ 排除布尔值模式以符合 OpenAPI 规范
- ✅ 支持 OpenAPI 特有的扩展字段（`x-*`）
- ✅ 支持引用对象（`ReferenceObject`）
- ✅ 完整的 TypeScript 类型提示和文档注释

## 安装

```bash
npm install openapi-schema-type
```

## 使用方法

### 基本用法

安装包后，类型定义会自动可用（通过 TypeScript 的类型声明文件）：

```typescript
/// <reference types="openapi-schema-type" />

// 或者在你的 tsconfig.json 中确保包含此包

// OpenAPI Schema 对象定义
const userSchema: IOpenAPISpec32.SchemaObject = {
  title: "User",
  description: "用户信息模式",
  type: "object",
  properties: {
    name: {
      type: "string",
      minLength: 1,
      maxLength: 100
    },
    age: {
      type: "integer",
      minimum: 0,
      maximum: 150
    },
    email: {
      type: "string",
      format: "email"
    }
  },
  required: ["name", "email"],
  additionalProperties: false
};
```

### 使用引用对象

```typescript
// 使用 $ref 引用
const addressSchema: IOpenAPISpec32.SchemaObject | IOpenAPISpec32.ReferenceObject = {
  $ref: "#/components/schemas/Address"
};

// 带有额外信息的引用对象
const detailedRef: IOpenAPISpec32.ReferenceObject = {
  $ref: "#/components/schemas/User",
  summary: "用户引用",
  description: "引用用户模式定义"
};
```

### 高级示例

```typescript
// 使用组合关键字
const polymorphicSchema: IOpenAPISpec32.SchemaObject = {
  oneOf: [
    { type: "string" },
    { type: "number" },
    {
      type: "object",
      properties: {
        value: { type: "string" }
      }
    }
  ]
};

// 使用扩展字段
const extendedSchema: IOpenAPISpec32.SchemaObject = {
  type: "object",
  properties: {
    name: { type: "string" },
    "x-internal-id": {
      type: "string",
      description: "内部使用的标识符"
    }
  }
};

// 完整的组件定义示例
const components: IOpenAPISpec32.ComponentsObject = {
  schemas: {
    User: {
      type: "object",
      properties: {
        id: { type: "string", format: "uuid" },
        name: { type: "string" },
        email: { type: "string", format: "email" },
        createdAt: { type: "string", format: "date-time" }
      },
      required: ["id", "name", "email"]
    },
    Address: {
      type: "object",
      properties: {
        street: { type: "string" },
        city: { type: "string" },
        country: { type: "string" },
        postalCode: { type: "string" }
      },
      required: ["street", "city", "country"]
    }
  }
};
```

### 在 tsconfig.json 中配置

确保你的 `tsconfig.json` 包含了类型定义：

```json
{
  "compilerOptions": {
    "types": ["openapi-schema-type"],
    // 或者使用 typeRoots
    "typeRoots": ["node_modules/@types", "node_modules"]
  }
}
```

## API 文档

### 主要类型

#### `IOpenAPISpec32.SchemaObject`

OpenAPI 3.2 规范中的 Schema 对象类型，基于 JSON Schema 2020-12，但排除了布尔值模式。

```typescript
namespace IOpenAPISpec32 {
  export type SchemaObject = Exclude<JSONSchemaMeta202012, boolean>;
}
```

#### `IOpenAPISpec32.ReferenceObject`

用于引用其他组件的引用对象类型。

```typescript
namespace IOpenAPISpec32 {
  export interface ReferenceObject {
    $ref: string;
    summary?: string;
    description?: string;
  }
}
```

#### `IOpenAPISpec32.SpecificationExtensionKey`

OpenAPI 扩展字段的类型定义。

```typescript
namespace IOpenAPISpec32 {
  export type SpecificationExtensionKey = `x-${string}`;
  export type SpecificationExtensions = Record<SpecificationExtensionKey, unknown>;
}
```

### 全局可用的命名空间

安装包后，以下命名空间会全局可用：

- `IOpenAPISpec32`: OpenAPI 3.2 规范的完整类型定义
- `IOpenAPISpec31`: OpenAPI 3.1 规范的类型定义（如果可用）

这些类型通过 TypeScript 的类型声明文件自动加载，无需显式导入。

### 基础类型

- `SpecificationExtensions`: OpenAPI 扩展字段的类型
- `ReferenceObject`: 引用对象类型
- `SchemaObject`: Schema 对象类型
- `MapOfString`: 字符串映射类型
- `Discriminator`: 多态类型的鉴别器类型

## 版本支持

本项目支持以下 OpenAPI 规范版本：

- ✅ **OpenAPI 3.2** (基于 2025-09-17 的 schema)
- ✅ **OpenAPI 3.1** (基于 2025-09-15 的 schema)

## 兼容性

- TypeScript 4.5+
- Node.js 14+

## 相关资源

- [OpenAPI 官方网站](https://www.openapis.org/)
- [OpenAPI 3.2 规范](https://spec.openapis.org/oas/v3.2.0)
- [OpenAPI 3.1 规范](https://spec.openapis.org/oas/v3.1.0)
- [JSON Schema 官方网站](https://json-schema.org/)
- [JSON Schema 2020-12 规范](https://json-schema.org/draft/2020-12/)

## 许可证

ISC

## 贡献

欢迎提交 Issue 和 Pull Request！

## 仓库

[https://github.com/ww-k/openapi-schema-type](https://github.com/ww-k/openapi-schema-type)