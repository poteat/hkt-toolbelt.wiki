[hkt-toolbelt](../README.md) / [Parser](../modules/Parser.md) / ObjectSequence

# Interface: ObjectSequence

[Parser](../modules/Parser.md).ObjectSequence

## Hierarchy

- [`Kind`](../classes/Kind.Kind.md)

  ↳ **`ObjectSequence`**

## Table of contents

### Properties

- [[\_]](Parser.ObjectSequence.md#[_])

### Methods

- [f](Parser.ObjectSequence.md#f)

## Properties

### [\_]

• `Readonly` `Abstract` **[\_]**: `unknown`

#### Inherited from

[Kind](../classes/Kind.Kind.md).[[_]](../classes/Kind.Kind.md#[_])

#### Defined in

[kind/kind.ts:10](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/kind/kind.ts#L10)

## Methods

### f

▸ **f**(`x`): `ObjectSequence_T`<([`Parser`](Parser.Parser.md) \| [`string`, [`Parser`](Parser.Parser.md)])[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | ([`Parser`](Parser.Parser.md) \| [`string`, [`Parser`](Parser.Parser.md)])[] |

#### Returns

`ObjectSequence_T`<([`Parser`](Parser.Parser.md) \| [`string`, [`Parser`](Parser.Parser.md)])[]\>

#### Overrides

Kind.Kind.f

#### Defined in

[parser/object-sequence.ts:47](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/parser/object-sequence.ts#L47)
