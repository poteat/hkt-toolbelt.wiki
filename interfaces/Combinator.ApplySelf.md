[hkt-toolbelt](../README.md) / [Combinator](../modules/Combinator.md) / ApplySelf

# Interface: ApplySelf

[Combinator](../modules/Combinator.md).ApplySelf

## Hierarchy

- [`Kind`](../classes/Kind.Kind.md)

  ↳ **`ApplySelf`**

## Table of contents

### Properties

- [[\_]](Combinator.ApplySelf.md#[_])

### Methods

- [f](Combinator.ApplySelf.md#f)

## Properties

### [\_]

• `Readonly` `Abstract` **[\_]**: `unknown`

#### Inherited from

[Kind](../classes/Kind.Kind.md).[[_]](../classes/Kind.Kind.md#[_])

#### Defined in

[kind/kind.ts:10](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/kind/kind.ts#L10)

## Methods

### f

▸ **f**(`x`): `unknown`

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | [`RecursiveKind`](Combinator.RecursiveKind.md) |

#### Returns

`unknown`

#### Overrides

Kind.Kind.f

#### Defined in

[combinator/apply-self.ts:4](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/combinator/apply-self.ts#L4)
