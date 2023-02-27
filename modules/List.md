[hkt-toolbelt](../README.md) / List

# Namespace: List

## Table of contents

### Interfaces

- [Every](../interfaces/List.Every.md)
- [Filter](../interfaces/List.Filter.md)
- [Find](../interfaces/List.Find.md)
- [First](../interfaces/List.First.md)
- [Includes](../interfaces/List.Includes.md)
- [IsVariadic](../interfaces/List.IsVariadic.md)
- [Last](../interfaces/List.Last.md)
- [Length](../interfaces/List.Length.md)
- [Map](../interfaces/List.Map.md)
- [Pair](../interfaces/List.Pair.md)
- [Pop](../interfaces/List.Pop.md)
- [Push](../interfaces/List.Push.md)
- [Reduce](../interfaces/List.Reduce.md)
- [Reverse](../interfaces/List.Reverse.md)
- [Shift](../interfaces/List.Shift.md)
- [Slice](../interfaces/List.Slice.md)
- [Some](../interfaces/List.Some.md)
- [Times](../interfaces/List.Times.md)
- [Unshift](../interfaces/List.Unshift.md)

### Type Aliases

- [List](List.md#list)
- [\_$every](List.md#_$every)
- [\_$filter](List.md#_$filter)
- [\_$find](List.md#_$find)
- [\_$first](List.md#_$first)
- [\_$includes](List.md#_$includes)
- [\_$isVariadic](List.md#_$isvariadic)
- [\_$last](List.md#_$last)
- [\_$length](List.md#_$length)
- [\_$map](List.md#_$map)
- [\_$pair](List.md#_$pair)
- [\_$pop](List.md#_$pop)
- [\_$push](List.md#_$push)
- [\_$reduce](List.md#_$reduce)
- [\_$reverse](List.md#_$reverse)
- [\_$shift](List.md#_$shift)
- [\_$slice](List.md#_$slice)
- [\_$some](List.md#_$some)
- [\_$times](List.md#_$times)
- [\_$unshift](List.md#_$unshift)

## Type Aliases

### List

Ƭ **List**: `unknown`[]

#### Defined in

[list/list.ts:1](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/list.ts#L1)

___

### \_$every

Ƭ **\_$every**<`F`, `T`, `O`\>: `T` extends [infer Head, ...(infer Rest)] ? [`_$every`](List.md#_$every)<`F`, `Rest`, [`_$and`](Boolean.md#_$and)<`O`, [`$`](../README.md#$)<`F`, [`_$cast`](Type.md#_$cast)<`Head`, [`_$inputOf`](Kind.md#_$inputof)<`F`\>\>\>\>\> : `O`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `F` | extends [`Kind`](../classes/Kind.Kind.md)<(`x`: `never`) => `boolean`\> |
| `T` | extends `unknown`[] |
| `O` | extends `boolean` = ``true`` |

#### Defined in

[list/every.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/every.ts#L3)

___

### \_$filter

Ƭ **\_$filter**<`F`, `X`, `O`\>: `X` extends [infer Head, ...(infer Tail)] ? [`$`](../README.md#$)<`F`, [`_$cast`](Type.md#_$cast)<`Head`, [`_$inputOf`](Kind.md#_$inputof)<`F`\>\>\> extends ``true`` ? [`_$filter`](List.md#_$filter)<`F`, `Tail`, [...O, `Head`]\> : [`_$filter`](List.md#_$filter)<`F`, `Tail`, `O`\> : `O`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `F` | extends [`Kind`](../classes/Kind.Kind.md) |
| `X` | extends `unknown`[] |
| `O` | extends `unknown`[] = [] |

#### Defined in

[list/filter.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/filter.ts#L3)

___

### \_$find

Ƭ **\_$find**<`F`, `X`\>: `X` extends [infer Head, ...(infer Tail)] ? [`$`](../README.md#$)<`F`, [`_$cast`](Type.md#_$cast)<`Head`, [`_$inputOf`](Kind.md#_$inputof)<`F`\>\>\> extends ``true`` ? `Head` : [`_$find`](List.md#_$find)<`F`, `Tail`\> : `never`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `F` | extends [`Kind`](../classes/Kind.Kind.md) |
| `X` | extends `unknown`[] |

#### Defined in

[list/find.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/find.ts#L3)

___

### \_$first

Ƭ **\_$first**<`T`\>: `T` extends [] ? `never` : `T`[``0``]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `unknown`[] |

#### Defined in

[list/first.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/first.ts#L3)

___

### \_$includes

Ƭ **\_$includes**<`F`, `X`\>: `X` extends [infer Head, ...(infer Tail)] ? [`$`](../README.md#$)<`F`, [`_$cast`](Type.md#_$cast)<`Head`, [`_$inputOf`](Kind.md#_$inputof)<`F`\>\>\> extends ``true`` ? ``true`` : [`_$includes`](List.md#_$includes)<`F`, `Tail`\> : ``false``

#### Type parameters

| Name | Type |
| :------ | :------ |
| `F` | extends [`Kind`](../classes/Kind.Kind.md) |
| `X` | extends `unknown`[] |

#### Defined in

[list/includes.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/includes.ts#L3)

___

### \_$isVariadic

Ƭ **\_$isVariadic**<`T`\>: `number` extends `T`[``"length"``] ? ``true`` : ``false``

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `unknown`[] |

#### Defined in

[list/is-variadic.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/is-variadic.ts#L3)

___

### \_$last

Ƭ **\_$last**<`T`\>: `T` extends [infer X] ? `X` : `T` extends [`unknown`, ...(infer Tail)] ? [`_$last`](List.md#_$last)<`Tail`\> : `T` extends [...unknown[], infer X] ? `X` : `T`[`number`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends readonly `unknown`[] |

#### Defined in

[list/last.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/last.ts#L3)

___

### \_$length

Ƭ **\_$length**<`T`\>: `T`[``"length"``]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `unknown`[] |

#### Defined in

[list/length.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/length.ts#L3)

___

### \_$map

Ƭ **\_$map**<`T`, `X`\>: { [key in keyof X]: $<T, \_$cast<X[key], \_$inputOf<T\>\>\> }

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`Kind`](../classes/Kind.Kind.md) |
| `X` | extends `unknown`[] |

#### Defined in

[list/map.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/map.ts#L3)

___

### \_$pair

Ƭ **\_$pair**<`T`, `O`\>: `T` extends [infer X1, infer X2, ...(infer Rest)] ? [`_$pair`](List.md#_$pair)<[`X2`, ...Rest], [...O, [`X1`, `X2`]]\> : `number` extends `T`[``"length"``] ? [`T`[`number`], `T`[`number`]][] : `O`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `unknown`[] |
| `O` | extends `unknown`[][] = [] |

#### Defined in

[list/pair.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/pair.ts#L3)

___

### \_$pop

Ƭ **\_$pop**<`T`\>: `T` extends [...(infer Head), `unknown`] ? `Head` : `never`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends readonly `unknown`[] |

#### Defined in

[list/pop.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/pop.ts#L3)

___

### \_$push

Ƭ **\_$push**<`X`, `T`\>: [...T, `X`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `X` | `X` |
| `T` | extends `unknown`[] |

#### Defined in

[list/push.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/push.ts#L3)

___

### \_$reduce

Ƭ **\_$reduce**<`F`, `X`, `O`\>: ``1`` extends ``0`` ? `never` : `X` extends [infer H, ...(infer T)] ? [`$`](../README.md#$)<[`$`](../README.md#$)<`F`, [`_$cast`](Type.md#_$cast)<`O`, [`_$inputOf`](Kind.md#_$inputof)<`F`\>\>\>, [`_$cast`](Type.md#_$cast)<`H`, [`_$inputOf`](Kind.md#_$inputof)<[`_$returnType`](Function.md#_$returntype)<`F` & { `[_]`: [`_$cast`](Type.md#_$cast)<`O`, [`_$inputOf`](Kind.md#_$inputof)<`F`\>\>  }[``"f"``]\>\>\>\> extends infer R ? [`_$reduce`](List.md#_$reduce)<`F`, `T`, `R`\> : `never` : `O`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `F` | extends [`Kind`](../classes/Kind.Kind.md)<(`x`: `never`) => [`Kind`](../classes/Kind.Kind.md)\> |
| `X` | extends `unknown`[] |
| `O` | `O` |

#### Defined in

[list/reduce.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/reduce.ts#L3)

___

### \_$reverse

Ƭ **\_$reverse**<`T`, `O`\>: `T` extends [infer Head, ...(infer Tail)] ? [`_$reverse`](List.md#_$reverse)<`Tail`, [`Head`, ...O]\> : `T` extends [] ? `O` : [...\_$reverse2<T\>, ...O]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `unknown`[] |
| `O` | extends `unknown`[] = [] |

#### Defined in

[list/reverse.ts:14](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/reverse.ts#L14)

___

### \_$shift

Ƭ **\_$shift**<`T`\>: `T` extends [`unknown`, ...(infer Tail)] ? `Tail` : `never`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `unknown`[] |

#### Defined in

[list/shift.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/shift.ts#L3)

___

### \_$slice

Ƭ **\_$slice**<`T`, `N`\>: [`_$isNatural`](Number.md#_$isnatural)<`N`\> extends ``true`` ? `_$slice2`<`T`, [`_$toList`](NaturalNumber.md#_$tolist)<`N`\>\> : `never`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `unknown`[] |
| `N` | extends [`Number`](Number.md#number) |

#### Defined in

[list/slice.ts:11](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/slice.ts#L11)

___

### \_$some

Ƭ **\_$some**<`F`, `T`, `O`\>: ``0`` extends ``1`` ? `never` : `T` extends [infer Head, ...(infer Rest)] ? [`_$some`](List.md#_$some)<`F`, `Rest`, [`_$or`](Boolean.md#_$or)<`O`, [`$`](../README.md#$)<`F`, [`_$cast`](Type.md#_$cast)<`Head`, [`_$inputOf`](Kind.md#_$inputof)<`F`\>\>\>\>\> : `O`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `F` | extends [`Kind`](../classes/Kind.Kind.md)<(`x`: `never`) => `boolean`\> |
| `T` | extends `unknown`[] |
| `O` | extends `boolean` = ``false`` |

#### Defined in

[list/some.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/some.ts#L3)

___

### \_$times

Ƭ **\_$times**<`N`\>: `_$times2`<[`_$toList`](NaturalNumber.md#_$tolist)<`N`\>\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `N` | extends [`Number`](Number.md#number) |

#### Defined in

[list/times.ts:15](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/times.ts#L15)

___

### \_$unshift

Ƭ **\_$unshift**<`X`, `T`\>: [`X`, ...T]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `X` | `X` |
| `T` | extends `unknown`[] |

#### Defined in

[list/unshift.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/list/unshift.ts#L3)
