[hkt-toolbelt](../README.md) / [Type](../modules/Type.md) / Infer

# Interface: Infer

[Type](../modules/Type.md).Infer

## Hierarchy

- [`Kind`](../classes/Kind.Kind.md)

  ↳ **`Infer`**

## Table of contents

### Properties

- [[\_]](Type.Infer.md#[_])

### Methods

- [f](Type.Infer.md#f)

## Properties

### [\_]

• `Readonly` `Abstract` **[\_]**: `unknown`

#### Inherited from

[Kind](../classes/Kind.Kind.md).[[_]](../classes/Kind.Kind.md#[_])

#### Defined in

[kind/kind.ts:10](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/kind/kind.ts#L10)

## Methods

### f

▸ **f**(`x`): `undefined` \| ``null`` \| `string` \| `number` \| `boolean` \| [`Function`](../modules/Function.md#function) \| [`Kind`](../classes/Kind.Kind.md)<[`Function`](../modules/Function.md#function)\> \| readonly `_$inferred`[] \| { `[key: string]`: `_$inferred`;  } \| {}

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | `unknown` |

#### Returns

`undefined` \| ``null`` \| `string` \| `number` \| `boolean` \| [`Function`](../modules/Function.md#function) \| [`Kind`](../classes/Kind.Kind.md)<[`Function`](../modules/Function.md#function)\> \| readonly `_$inferred`[] \| { `[key: string]`: `_$inferred`;  } \| {}

#### Overrides

Kind.Kind.f

#### Defined in

[type/infer.ts:24](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/type/infer.ts#L24)
