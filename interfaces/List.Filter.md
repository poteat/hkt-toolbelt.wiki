[hkt-toolbelt](../README.md) / [List](../modules/List.md) / Filter

# Interface: Filter

[List](../modules/List.md).Filter

## Hierarchy

- [`Kind`](../classes/Kind.Kind.md)

  ↳ **`Filter`**

## Table of contents

### Properties

- [[\_]](List.Filter.md#[_])

### Methods

- [f](List.Filter.md#f)

## Properties

### [\_]

• `Readonly` `Abstract` **[\_]**: `unknown`

#### Inherited from

[Kind](../classes/Kind.Kind.md).[[_]](../classes/Kind.Kind.md#[_])

#### Defined in

[kind/kind.ts:10](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/kind/kind.ts#L10)

## Methods

### f

▸ **f**(`x`): `Filter_T`<[`Kind`](../classes/Kind.Kind.md)<(`x`: `never`) => `boolean`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | [`Kind`](../classes/Kind.Kind.md)<(`x`: `never`) => `boolean`\> |

#### Returns

`Filter_T`<[`Kind`](../classes/Kind.Kind.md)<(`x`: `never`) => `boolean`\>\>

#### Overrides

Kind.Kind.f

#### Defined in

[list/filter.ts:19](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/filter.ts#L19)
