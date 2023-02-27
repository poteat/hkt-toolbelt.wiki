[hkt-toolbelt](../README.md) / [Parser](../modules/Parser.md) / Choice

# Interface: Choice

[Parser](../modules/Parser.md).Choice

## Hierarchy

- [`Kind`](../classes/Kind.Kind.md)

  ↳ **`Choice`**

## Table of contents

### Properties

- [[\_]](Parser.Choice.md#[_])

### Methods

- [f](Parser.Choice.md#f)

## Properties

### [\_]

• `Readonly` `Abstract` **[\_]**: `unknown`

#### Inherited from

[Kind](../classes/Kind.Kind.md).[[_]](../classes/Kind.Kind.md#[_])

#### Defined in

[kind/kind.ts:10](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/kind/kind.ts#L10)

## Methods

### f

▸ **f**(`x`): `Choice_T`<[`Parser`](Parser.Parser.md)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | [`Parser`](Parser.Parser.md)[] |

#### Returns

`Choice_T`<[`Parser`](Parser.Parser.md)[]\>

#### Overrides

Kind.Kind.f

#### Defined in

[parser/choice.ts:33](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/parser/choice.ts#L33)
