[hkt-toolbelt](../README.md) / [List](../modules/List.md) / Reduce

# Interface: Reduce

[List](../modules/List.md).Reduce

## Hierarchy

- [`Kind`](../classes/Kind.Kind.md)

  ↳ **`Reduce`**

## Table of contents

### Properties

- [[\_]](List.Reduce.md#[_])

### Methods

- [f](List.Reduce.md#f)

## Properties

### [\_]

• `Readonly` `Abstract` **[\_]**: `unknown`

#### Inherited from

[Kind](../classes/Kind.Kind.md).[[_]](../classes/Kind.Kind.md#[_])

#### Defined in

[kind/kind.ts:10](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/kind/kind.ts#L10)

## Methods

### f

▸ **f**(`x`): `Reduce_T`<[`Kind`](../classes/Kind.Kind.md)<(`x`: `never`) => [`Kind`](../classes/Kind.Kind.md)<[`Function`](../modules/Function.md#function)\>\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | [`Kind`](../classes/Kind.Kind.md)<(`x`: `never`) => [`Kind`](../classes/Kind.Kind.md)<[`Function`](../modules/Function.md#function)\>\> |

#### Returns

`Reduce_T`<[`Kind`](../classes/Kind.Kind.md)<(`x`: `never`) => [`Kind`](../classes/Kind.Kind.md)<[`Function`](../modules/Function.md#function)\>\>\>

#### Overrides

Kind.Kind.f

#### Defined in

[list/reduce.ts:36](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/reduce.ts#L36)
