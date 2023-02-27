[hkt-toolbelt](../README.md) / [Conditional](../modules/Conditional.md) / If

# Interface: If

[Conditional](../modules/Conditional.md).If

## Hierarchy

- [`Kind`](../classes/Kind.Kind.md)

  ↳ **`If`**

## Table of contents

### Properties

- [[\_]](Conditional.If.md#[_])

### Methods

- [f](Conditional.If.md#f)

## Properties

### [\_]

• `Readonly` `Abstract` **[\_]**: `unknown`

#### Inherited from

[Kind](../classes/Kind.Kind.md).[[_]](../classes/Kind.Kind.md#[_])

#### Defined in

[kind/kind.ts:10](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/kind/kind.ts#L10)

## Methods

### f

▸ **f**(`x`): [`If_T1`](Conditional.If_T1.md)<[`Kind`](../classes/Kind.Kind.md)<(`x`: `never`) => `boolean`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | [`Kind`](../classes/Kind.Kind.md)<(`x`: `never`) => `boolean`\> |

#### Returns

[`If_T1`](Conditional.If_T1.md)<[`Kind`](../classes/Kind.Kind.md)<(`x`: `never`) => `boolean`\>\>

#### Overrides

Kind.Kind.f

#### Defined in

[conditional/if.ts:35](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/conditional/if.ts#L35)
