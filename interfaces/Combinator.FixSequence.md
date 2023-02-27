[hkt-toolbelt](../README.md) / [Combinator](../modules/Combinator.md) / FixSequence

# Interface: FixSequence

[Combinator](../modules/Combinator.md).FixSequence

## Hierarchy

- [`Kind`](../classes/Kind.Kind.md)

  ↳ **`FixSequence`**

## Table of contents

### Properties

- [[\_]](Combinator.FixSequence.md#[_])

### Methods

- [f](Combinator.FixSequence.md#f)

## Properties

### [\_]

• `Readonly` `Abstract` **[\_]**: `unknown`

#### Inherited from

[Kind](../classes/Kind.Kind.md).[[_]](../classes/Kind.Kind.md#[_])

#### Defined in

[kind/kind.ts:10](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/kind/kind.ts#L10)

## Methods

### f

▸ **f**(`x`): [`FixSequence_T`](Combinator.FixSequence_T.md)<[`Kind`](../classes/Kind.Kind.md)<[`Function`](../modules/Function.md#function)\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | [`Kind`](../classes/Kind.Kind.md)<[`Function`](../modules/Function.md#function)\> |

#### Returns

[`FixSequence_T`](Combinator.FixSequence_T.md)<[`Kind`](../classes/Kind.Kind.md)<[`Function`](../modules/Function.md#function)\>\>

#### Overrides

Kind.Kind.f

#### Defined in

[combinator/fix-sequence.ts:25](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/combinator/fix-sequence.ts#L25)
