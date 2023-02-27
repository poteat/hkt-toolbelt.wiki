[hkt-toolbelt](../README.md) / [Combinator](../modules/Combinator.md) / FixSequence\_T

# Interface: FixSequence\_T<KIND\>

[Combinator](../modules/Combinator.md).FixSequence_T

## Type parameters

| Name | Type |
| :------ | :------ |
| `KIND` | extends [`Kind`](../classes/Kind.Kind.md) |

## Hierarchy

- [`Kind`](../classes/Kind.Kind.md)

  ↳ **`FixSequence_T`**

## Table of contents

### Properties

- [[\_]](Combinator.FixSequence_T.md#[_])

### Methods

- [f](Combinator.FixSequence_T.md#f)

## Properties

### [\_]

• `Readonly` `Abstract` **[\_]**: `unknown`

#### Inherited from

[Kind](../classes/Kind.Kind.md).[[_]](../classes/Kind.Kind.md#[_])

#### Defined in

[kind/kind.ts:10](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/kind/kind.ts#L10)

## Methods

### f

▸ **f**(`x`): [`_$fixSequence`](../modules/Combinator.md#_$fixsequence)<`KIND`, [`_$cast`](../modules/Type.md#_$cast)<`unknown`, [`_$inputOf`](../modules/Kind.md#_$inputof)<`KIND`\>\>, [[`_$cast`](../modules/Type.md#_$cast)<`unknown`, [`_$inputOf`](../modules/Kind.md#_$inputof)<`KIND`\>\>], [`_$returnType`](../modules/Function.md#_$returntype)<`KIND` & { `[_]`: [`_$cast`](../modules/Type.md#_$cast)<`unknown`, [`_$inputOf`](../modules/Kind.md#_$inputof)<`KIND`\>\>  }[``"f"``]\>, [[`_$cast`](../modules/Type.md#_$cast)<`unknown`, [`_$inputOf`](../modules/Kind.md#_$inputof)<`KIND`\>\>, [`_$returnType`](../modules/Function.md#_$returntype)<`KIND` & { `[_]`: [`_$cast`](../modules/Type.md#_$cast)<`unknown`, [`_$inputOf`](../modules/Kind.md#_$inputof)<`KIND`\>\>  }[``"f"``]\>], [`_$returnType`](../modules/Function.md#_$returntype)<`KIND` & { `[_]`: [`_$cast`](../modules/Type.md#_$cast)<`unknown`, [`_$inputOf`](../modules/Kind.md#_$inputof)<`KIND`\>\>  }[``"f"``]\> extends [`_$cast`](../modules/Type.md#_$cast)<`unknown`, [`_$inputOf`](../modules/Kind.md#_$inputof)<`KIND`\>\> ? ``true`` : ``false``\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | [`_$cast`](../modules/Type.md#_$cast)<`unknown`, [`_$inputOf`](../modules/Kind.md#_$inputof)<`KIND`\>\> |

#### Returns

[`_$fixSequence`](../modules/Combinator.md#_$fixsequence)<`KIND`, [`_$cast`](../modules/Type.md#_$cast)<`unknown`, [`_$inputOf`](../modules/Kind.md#_$inputof)<`KIND`\>\>, [[`_$cast`](../modules/Type.md#_$cast)<`unknown`, [`_$inputOf`](../modules/Kind.md#_$inputof)<`KIND`\>\>], [`_$returnType`](../modules/Function.md#_$returntype)<`KIND` & { `[_]`: [`_$cast`](../modules/Type.md#_$cast)<`unknown`, [`_$inputOf`](../modules/Kind.md#_$inputof)<`KIND`\>\>  }[``"f"``]\>, [[`_$cast`](../modules/Type.md#_$cast)<`unknown`, [`_$inputOf`](../modules/Kind.md#_$inputof)<`KIND`\>\>, [`_$returnType`](../modules/Function.md#_$returntype)<`KIND` & { `[_]`: [`_$cast`](../modules/Type.md#_$cast)<`unknown`, [`_$inputOf`](../modules/Kind.md#_$inputof)<`KIND`\>\>  }[``"f"``]\>], [`_$returnType`](../modules/Function.md#_$returntype)<`KIND` & { `[_]`: [`_$cast`](../modules/Type.md#_$cast)<`unknown`, [`_$inputOf`](../modules/Kind.md#_$inputof)<`KIND`\>\>  }[``"f"``]\> extends [`_$cast`](../modules/Type.md#_$cast)<`unknown`, [`_$inputOf`](../modules/Kind.md#_$inputof)<`KIND`\>\> ? ``true`` : ``false``\>

#### Overrides

Kind.Kind.f

#### Defined in

[combinator/fix-sequence.ts:19](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/combinator/fix-sequence.ts#L19)
