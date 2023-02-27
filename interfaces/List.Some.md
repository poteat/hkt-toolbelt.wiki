[hkt-toolbelt](../README.md) / [List](../modules/List.md) / Some

# Interface: Some

[List](../modules/List.md).Some

## Hierarchy

- [`Kind`](../classes/Kind.Kind.md)

  ↳ **`Some`**

## Table of contents

### Properties

- [[\_]](List.Some.md#[_])

### Methods

- [f](List.Some.md#f)

## Properties

### [\_]

• `Readonly` `Abstract` **[\_]**: `unknown`

#### Inherited from

[Kind](../classes/Kind.Kind.md).[[_]](../classes/Kind.Kind.md#[_])

#### Defined in

[kind/kind.ts:10](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/kind/kind.ts#L10)

## Methods

### f

▸ **f**(`x`): `Some_T`<[`Kind`](../classes/Kind.Kind.md)<(`x`: `never`) => `boolean`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | [`Kind`](../classes/Kind.Kind.md)<(`x`: `never`) => `boolean`\> |

#### Returns

`Some_T`<[`Kind`](../classes/Kind.Kind.md)<(`x`: `never`) => `boolean`\>\>

#### Overrides

Kind.Kind.f

#### Defined in

[list/some.ts:18](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/some.ts#L18)
