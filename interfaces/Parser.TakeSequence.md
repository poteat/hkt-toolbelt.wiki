[hkt-toolbelt](../README.md) / [Parser](../modules/Parser.md) / TakeSequence

# Interface: TakeSequence

[Parser](../modules/Parser.md).TakeSequence

## Hierarchy

- [`Kind`](../classes/Kind.Kind.md)

  ↳ **`TakeSequence`**

## Table of contents

### Properties

- [[\_]](Parser.TakeSequence.md#[_])

### Methods

- [f](Parser.TakeSequence.md#f)

## Properties

### [\_]

• `Readonly` `Abstract` **[\_]**: `unknown`

#### Inherited from

[Kind](../classes/Kind.Kind.md).[[_]](../classes/Kind.Kind.md#[_])

#### Defined in

[kind/kind.ts:10](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/kind/kind.ts#L10)

## Methods

### f

▸ **f**(`x`): `TakeSequence_T`<([`Parser`](Parser.Parser.md) \| [[`Parser`](Parser.Parser.md)])[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | ([`Parser`](Parser.Parser.md) \| [[`Parser`](Parser.Parser.md)])[] |

#### Returns

`TakeSequence_T`<([`Parser`](Parser.Parser.md) \| [[`Parser`](Parser.Parser.md)])[]\>

#### Overrides

Kind.Kind.f

#### Defined in

[parser/take-sequence.ts:41](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/parser/take-sequence.ts#L41)
