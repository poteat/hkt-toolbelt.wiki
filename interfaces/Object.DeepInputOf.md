[hkt-toolbelt](../README.md) / [Object](../modules/Object.md) / DeepInputOf

# Interface: DeepInputOf

[Object](../modules/Object.md).DeepInputOf

Given a higher-kinded type `K`, returns a union of either the input of `K`,
or a recursive object whose values are exclusively the input of `K`.

**`Example`**

```ts
$<Object.DeepInputOf, Number.IsInteger>>
// number | { [key: string]: number | { [key: string]: number | { ... } } }
```

## Hierarchy

- [`Kind`](../classes/Kind.Kind.md)

  ↳ **`DeepInputOf`**

## Table of contents

### Properties

- [[\_]](Object.DeepInputOf.md#[_])

### Methods

- [f](Object.DeepInputOf.md#f)

## Properties

### [\_]

• `Readonly` `Abstract` **[\_]**: `unknown`

#### Inherited from

[Kind](../classes/Kind.Kind.md).[[_]](../classes/Kind.Kind.md#[_])

#### Defined in

[kind/kind.ts:10](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/kind/kind.ts#L10)

## Methods

### f

▸ **f**(`x`): `DeepInputOf_T`<[`Kind`](../classes/Kind.Kind.md)<[`Function`](../modules/Function.md#function)\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | [`Kind`](../classes/Kind.Kind.md)<[`Function`](../modules/Function.md#function)\> |

#### Returns

`DeepInputOf_T`<[`Kind`](../classes/Kind.Kind.md)<[`Function`](../modules/Function.md#function)\>\>

#### Overrides

Kind.Kind.f

#### Defined in

[object/deep-input-of.ts:20](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/object/deep-input-of.ts#L20)
