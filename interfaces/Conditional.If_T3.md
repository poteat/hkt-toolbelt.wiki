[hkt-toolbelt](../README.md) / [Conditional](../modules/Conditional.md) / If\_T3

# Interface: If\_T3<Predicate, Then, Else\>

[Conditional](../modules/Conditional.md).If_T3

## Type parameters

| Name | Type |
| :------ | :------ |
| `Predicate` | extends [`Kind`](../classes/Kind.Kind.md)<(`x`: `never`) => `boolean`\> |
| `Then` | extends [`Kind`](../classes/Kind.Kind.md) |
| `Else` | extends [`Kind`](../classes/Kind.Kind.md) |

## Hierarchy

- [`Kind`](../classes/Kind.Kind.md)

  ↳ **`If_T3`**

## Table of contents

### Properties

- [[\_]](Conditional.If_T3.md#[_])

### Methods

- [f](Conditional.If_T3.md#f)

## Properties

### [\_]

• `Readonly` `Abstract` **[\_]**: `unknown`

#### Inherited from

[Kind](../classes/Kind.Kind.md).[[_]](../classes/Kind.Kind.md#[_])

#### Defined in

[kind/kind.ts:10](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/kind/kind.ts#L10)

## Methods

### f

▸ **f**(`x`): [`_$if`](../modules/Conditional.md#_$if)<`Predicate`, `Then`, `Else`, [`_$cast`](../modules/Type.md#_$cast)<`unknown`, [`_$inputOf`](../modules/Kind.md#_$inputof)<`Predicate`\>\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | [`_$cast`](../modules/Type.md#_$cast)<`unknown`, [`_$inputOf`](../modules/Kind.md#_$inputof)<`Predicate`\>\> |

#### Returns

[`_$if`](../modules/Conditional.md#_$if)<`Predicate`, `Then`, `Else`, [`_$cast`](../modules/Type.md#_$cast)<`unknown`, [`_$inputOf`](../modules/Kind.md#_$inputof)<`Predicate`\>\>\>

#### Overrides

Kind.Kind.f

#### Defined in

[conditional/if.ts:17](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/conditional/if.ts#L17)
