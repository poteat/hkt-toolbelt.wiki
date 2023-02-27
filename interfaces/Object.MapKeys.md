[hkt-toolbelt](../README.md) / [Object](../modules/Object.md) / MapKeys

# Interface: MapKeys

[Object](../modules/Object.md).MapKeys

## Hierarchy

- [`Kind`](../classes/Kind.Kind.md)

  ↳ **`MapKeys`**

## Table of contents

### Properties

- [[\_]](Object.MapKeys.md#[_])

### Methods

- [f](Object.MapKeys.md#f)

## Properties

### [\_]

• `Readonly` `Abstract` **[\_]**: `unknown`

#### Inherited from

[Kind](../classes/Kind.Kind.md).[[_]](../classes/Kind.Kind.md#[_])

#### Defined in

[kind/kind.ts:10](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/kind/kind.ts#L10)

## Methods

### f

▸ **f**(`x`): `MapKeys_T`<[`Kind`](../classes/Kind.Kind.md)<(`x`: `string`) => `string` \| `number` \| `symbol`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | [`Kind`](../classes/Kind.Kind.md)<(`x`: `string`) => `string` \| `number` \| `symbol`\> |

#### Returns

`MapKeys_T`<[`Kind`](../classes/Kind.Kind.md)<(`x`: `string`) => `string` \| `number` \| `symbol`\>\>

#### Overrides

Kind.Kind.f

#### Defined in

[object/map-keys.ts:19](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/object/map-keys.ts#L19)
