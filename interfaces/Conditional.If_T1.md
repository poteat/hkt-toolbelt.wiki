[hkt-toolbelt](../README.md) / [Conditional](../modules/Conditional.md) / If\_T1

# Interface: If\_T1<Predicate\>

[Conditional](../modules/Conditional.md).If_T1

## Type parameters

| Name | Type |
| :------ | :------ |
| `Predicate` | extends [`Kind`](../classes/Kind.Kind.md)<(`x`: `never`) => `boolean`\> |

## Hierarchy

- [`Kind`](../classes/Kind.Kind.md)

  ↳ **`If_T1`**

## Table of contents

### Properties

- [[\_]](Conditional.If_T1.md#[_])

### Methods

- [f](Conditional.If_T1.md#f)

## Properties

### [\_]

• `Readonly` `Abstract` **[\_]**: `unknown`

#### Inherited from

[Kind](../classes/Kind.Kind.md).[[_]](../classes/Kind.Kind.md#[_])

#### Defined in

[kind/kind.ts:10](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/kind/kind.ts#L10)

## Methods

### f

▸ **f**(`x`): [`If_T2`](Conditional.If_T2.md)<`Predicate`, [`Kind`](../classes/Kind.Kind.md)<[`Function`](../modules/Function.md#function)\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | [`Kind`](../classes/Kind.Kind.md)<[`Function`](../modules/Function.md#function)\> |

#### Returns

[`If_T2`](Conditional.If_T2.md)<`Predicate`, [`Kind`](../classes/Kind.Kind.md)<[`Function`](../modules/Function.md#function)\>\>

#### Overrides

Kind.Kind.f

#### Defined in

[conditional/if.ts:31](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/conditional/if.ts#L31)
