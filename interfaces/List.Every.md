[hkt-toolbelt](../README.md) / [List](../modules/List.md) / Every

# Interface: Every

[List](../modules/List.md).Every

## Hierarchy

- [`Kind`](../classes/Kind.Kind.md)

  ↳ **`Every`**

## Table of contents

### Properties

- [[\_]](List.Every.md#[_])

### Methods

- [f](List.Every.md#f)

## Properties

### [\_]

• `Readonly` `Abstract` **[\_]**: `unknown`

#### Inherited from

[Kind](../classes/Kind.Kind.md).[[_]](../classes/Kind.Kind.md#[_])

#### Defined in

[kind/kind.ts:10](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/kind/kind.ts#L10)

## Methods

### f

▸ **f**(`x`): `Every_T`<[`Kind`](../classes/Kind.Kind.md)<(`x`: `never`) => `boolean`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | [`Kind`](../classes/Kind.Kind.md)<(`x`: `never`) => `boolean`\> |

#### Returns

`Every_T`<[`Kind`](../classes/Kind.Kind.md)<(`x`: `never`) => `boolean`\>\>

#### Overrides

Kind.Kind.f

#### Defined in

[list/every.ts:21](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/every.ts#L21)
