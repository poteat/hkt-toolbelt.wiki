[hkt-toolbelt](../README.md) / [Parser](../modules/Parser.md) / Sequence

# Interface: Sequence

[Parser](../modules/Parser.md).Sequence

## Hierarchy

- [`Kind`](../classes/Kind.Kind.md)

  ↳ **`Sequence`**

## Table of contents

### Properties

- [[\_]](Parser.Sequence.md#[_])

### Methods

- [f](Parser.Sequence.md#f)

## Properties

### [\_]

• `Readonly` `Abstract` **[\_]**: `unknown`

#### Inherited from

[Kind](../classes/Kind.Kind.md).[[_]](../classes/Kind.Kind.md#[_])

#### Defined in

[kind/kind.ts:10](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/kind/kind.ts#L10)

## Methods

### f

▸ **f**(`x`): `Sequence_T`<[`Parser`](Parser.Parser.md)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | [`Parser`](Parser.Parser.md)[] |

#### Returns

`Sequence_T`<[`Parser`](Parser.Parser.md)[]\>

#### Overrides

Kind.Kind.f

#### Defined in

[parser/sequence.ts:37](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/parser/sequence.ts#L37)
