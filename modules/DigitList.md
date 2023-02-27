[hkt-toolbelt](../README.md) / DigitList

# Namespace: DigitList

## Table of contents

### Interfaces

- [Add](../interfaces/DigitList.Add.md)
- [Compare](../interfaces/DigitList.Compare.md)
- [Decrement](../interfaces/DigitList.Decrement.md)
- [Divide](../interfaces/DigitList.Divide.md)
- [DivideBySubtraction](../interfaces/DigitList.DivideBySubtraction.md)
- [First](../interfaces/DigitList.First.md)
- [Increment](../interfaces/DigitList.Increment.md)
- [IsEven](../interfaces/DigitList.IsEven.md)
- [IsOdd](../interfaces/DigitList.IsOdd.md)
- [Last](../interfaces/DigitList.Last.md)
- [Modulo](../interfaces/DigitList.Modulo.md)
- [Multiply](../interfaces/DigitList.Multiply.md)
- [MultiplyDigit](../interfaces/DigitList.MultiplyDigit.md)
- [MultiplyDigit\_T](../interfaces/DigitList.MultiplyDigit_T.md)
- [Multiply\_T](../interfaces/DigitList.Multiply_T.md)
- [Pop](../interfaces/DigitList.Pop.md)
- [Shift](../interfaces/DigitList.Shift.md)
- [Subtract](../interfaces/DigitList.Subtract.md)
- [ToString](../interfaces/DigitList.ToString.md)
- [Trim](../interfaces/DigitList.Trim.md)

### Type Aliases

- [DigitList](DigitList.md#digitlist)
- [\_$add](DigitList.md#_$add)
- [\_$compare](DigitList.md#_$compare)
- [\_$decrement](DigitList.md#_$decrement)
- [\_$divide](DigitList.md#_$divide)
- [\_$divideBySubtraction](DigitList.md#_$dividebysubtraction)
- [\_$first](DigitList.md#_$first)
- [\_$increment](DigitList.md#_$increment)
- [\_$isEven](DigitList.md#_$iseven)
- [\_$isOdd](DigitList.md#_$isodd)
- [\_$last](DigitList.md#_$last)
- [\_$modulo](DigitList.md#_$modulo)
- [\_$multiply](DigitList.md#_$multiply)
- [\_$multiply2](DigitList.md#_$multiply2)
- [\_$multiplyDigit](DigitList.md#_$multiplydigit)
- [\_$pop](DigitList.md#_$pop)
- [\_$shift](DigitList.md#_$shift)
- [\_$subtract](DigitList.md#_$subtract)
- [\_$toString](DigitList.md#_$tostring)
- [\_$trim](DigitList.md#_$trim)

## Type Aliases

### DigitList

Ƭ **DigitList**: readonly [`Digit`](Digit.md#digit)[]

#### Defined in

[digit-list/digit-list.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit-list/digit-list.ts#L3)

___

### \_$add

Ƭ **\_$add**<`A`, `B`, `SUM`, `RESULT`\>: `RESULT`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`DigitList`](DigitList.md#digitlist) |
| `B` | extends [`DigitList`](DigitList.md#digitlist) |
| `SUM` | `_$add2`<`A`, `B`\> |
| `RESULT` | `SUM` extends [] ? [[`Zero`](Digit.md#zero)] : `SUM` |

#### Defined in

[digit-list/add.ts:24](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit-list/add.ts#L24)

___

### \_$compare

Ƭ **\_$compare**<`A`, `B`, `RESULT`\>: `RESULT`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`DigitList`](DigitList.md#digitlist) |
| `B` | extends [`DigitList`](DigitList.md#digitlist) |
| `RESULT` | `_$compare2`<`A`, `B`\> |

#### Defined in

[digit-list/compare.ts:33](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit-list/compare.ts#L33)

___

### \_$decrement

Ƭ **\_$decrement**<`A`\>: [`_$trim`](DigitList.md#_$trim)<`A` extends ``"0"``[] ? [``"0"``] : `_$decrement2`<`A`\>\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`DigitList`](DigitList.md#digitlist) |

#### Defined in

[digit-list/decrement.ts:25](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit-list/decrement.ts#L25)

___

### \_$divide

Ƭ **\_$divide**<`A`, `B`, `OPERATION`\>: `B` extends [[`Zero`](Digit.md#zero)] ? [[`Zero`](Digit.md#zero)] : `B` extends [``"1"``] ? `OPERATION` extends ``"DIVIDE"`` ? `A` : [[`Zero`](Digit.md#zero)] : `_$divide2`<`A`, `B`, `OPERATION`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`DigitList`](DigitList.md#digitlist) |
| `B` | extends [`DigitList`](DigitList.md#digitlist) |
| `OPERATION` | extends ``"DIVIDE"`` \| ``"MODULO"`` = ``"DIVIDE"`` |

#### Defined in

[digit-list/divide.ts:89](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit-list/divide.ts#L89)

___

### \_$divideBySubtraction

Ƭ **\_$divideBySubtraction**<`A`, `B`, `OPERATION`\>: `B` extends [[`Zero`](Digit.md#zero)] ? [[`Zero`](Digit.md#zero)] : `B` extends [``"1"``] ? `OPERATION` extends ``"DIVIDE"`` ? `A` : [[`Zero`](Digit.md#zero)] : `_$divideBySubtraction2`<`A`, `B`, `OPERATION`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`DigitList`](DigitList.md#digitlist) |
| `B` | extends [`DigitList`](DigitList.md#digitlist) |
| `OPERATION` | extends ``"DIVIDE"`` \| ``"MODULO"`` = ``"DIVIDE"`` |

#### Defined in

[digit-list/divide-by-subtraction.ts:31](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit-list/divide-by-subtraction.ts#L31)

___

### \_$first

Ƭ **\_$first**<`T`\>: `T` extends [] ? [`Zero`](Digit.md#zero) : `T` extends [infer X, ...unknown[]] ? `X` : [`Zero`](Digit.md#zero)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`DigitList`](DigitList.md#digitlist) |

#### Defined in

[digit-list/first.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit-list/first.ts#L3)

___

### \_$increment

Ƭ **\_$increment**<`A`, `CARRY`, `OUTPUT`, `A_LAST`, `NEXT_A`, `INCREMENT`, `NEXT_CARRY`, `NEXT_OUTPUT`, `FINAL_RESULT`, `SHORT_CIRCUIT`\>: `A` extends [] ? `FINAL_RESULT` : `CARRY` extends ``"0"`` ? `SHORT_CIRCUIT` : [`_$increment`](DigitList.md#_$increment)<`NEXT_A`, `NEXT_CARRY`, `NEXT_OUTPUT`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`DigitList`](DigitList.md#digitlist) |
| `CARRY` | extends [`Digit`](Digit.md#digit) = ``"1"`` |
| `OUTPUT` | extends [`DigitList`](DigitList.md#digitlist) = [] |
| `A_LAST` | extends [`Digit`](Digit.md#digit) = [`_$last`](DigitList.md#_$last)<`A`\> |
| `NEXT_A` | extends [`DigitList`](DigitList.md#digitlist) = [`_$pop`](DigitList.md#_$pop)<`A`\> |
| `INCREMENT` | extends [`Digit`](Digit.md#digit) = `CARRY` extends ``"1"`` ? [`_$increment`](Digit.md#_$increment)<`A_LAST`\> : `A_LAST` |
| `NEXT_CARRY` | extends [`Digit`](Digit.md#digit) = `CARRY` extends ``"1"`` ? [`_$incrementTens`](Digit.md#_$incrementtens)<`A_LAST`\> : ``"0"`` |
| `NEXT_OUTPUT` | extends [`DigitList`](DigitList.md#digitlist) = [`INCREMENT`, ...OUTPUT] |
| `FINAL_RESULT` | extends [`DigitList`](DigitList.md#digitlist) = `CARRY` extends ``"1"`` ? [`CARRY`, ...OUTPUT] : `OUTPUT` |
| `SHORT_CIRCUIT` | extends [`DigitList`](DigitList.md#digitlist) = [...A, ...OUTPUT] |

#### Defined in

[digit-list/increment.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit-list/increment.ts#L3)

___

### \_$isEven

Ƭ **\_$isEven**<`T`, `LAST`\>: `LAST` extends [`Zero`](Digit.md#zero) \| ``"2"`` \| ``"4"`` \| ``"6"`` \| ``"8"`` ? ``true`` : ``false``

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`DigitList`](DigitList.md#digitlist) |
| `LAST` | extends [`Digit`](Digit.md#digit) = [`_$last`](DigitList.md#_$last)<`T`\> |

#### Defined in

[digit-list/is-even.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit-list/is-even.ts#L3)

___

### \_$isOdd

Ƭ **\_$isOdd**<`T`, `LAST`\>: `LAST` extends ``"1"`` \| ``"3"`` \| ``"5"`` \| ``"7"`` \| ``"9"`` ? ``true`` : ``false``

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`DigitList`](DigitList.md#digitlist) |
| `LAST` | extends [`Digit`](Digit.md#digit) = [`_$last`](DigitList.md#_$last)<`T`\> |

#### Defined in

[digit-list/is-odd.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit-list/is-odd.ts#L3)

___

### \_$last

Ƭ **\_$last**<`T`\>: `T` extends [] ? [`Zero`](Digit.md#zero) : `T` extends [...unknown[], infer X] ? `X` : [`Zero`](Digit.md#zero)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`DigitList`](DigitList.md#digitlist) |

#### Defined in

[digit-list/last.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit-list/last.ts#L3)

___

### \_$modulo

Ƭ **\_$modulo**<`A`, `B`\>: [`_$divide`](DigitList.md#_$divide)<`A`, `B`, ``"MODULO"``\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`DigitList`](DigitList.md#digitlist) |
| `B` | extends [`DigitList`](DigitList.md#digitlist) |

#### Defined in

[digit-list/modulo.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit-list/modulo.ts#L3)

___

### \_$multiply

Ƭ **\_$multiply**<`A`, `B`\>: [`_$trim`](DigitList.md#_$trim)<[`_$cast`](Type.md#_$cast)<[`_$multiply2`](DigitList.md#_$multiply2)<`A`, `B`\>, [`DigitList`](DigitList.md#digitlist)\>\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`DigitList`](DigitList.md#digitlist) |
| `B` | extends [`DigitList`](DigitList.md#digitlist) |

#### Defined in

[digit-list/multiply.ts:17](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit-list/multiply.ts#L17)

___

### \_$multiply2

Ƭ **\_$multiply2**<`A`, `B`, `SCALE`, `SUM`, `LAST_A`, `POP_A`, `MUL`, `MUL_SCALE`, `ADD`, `NEXT_SCALE`, `DONE`\>: `DONE` extends ``true`` ? `SUM` : [`_$multiply2`](DigitList.md#_$multiply2)<`POP_A`, `B`, `NEXT_SCALE`, `ADD`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`DigitList`](DigitList.md#digitlist) |
| `B` | extends [`DigitList`](DigitList.md#digitlist) |
| `SCALE` | extends [`DigitList`](DigitList.md#digitlist) = [] |
| `SUM` | extends [`DigitList`](DigitList.md#digitlist) = [] |
| `LAST_A` | extends [`Digit`](Digit.md#digit) = [`_$last`](DigitList.md#_$last)<`A`\> |
| `POP_A` | extends [`DigitList`](DigitList.md#digitlist) = [`_$pop`](DigitList.md#_$pop)<`A`\> |
| `MUL` | extends [`DigitList`](DigitList.md#digitlist) = [`_$multiplyDigit`](DigitList.md#_$multiplydigit)<`B`, `LAST_A`\> |
| `MUL_SCALE` | extends [`DigitList`](DigitList.md#digitlist) = [...MUL, ...SCALE] |
| `ADD` | extends [`DigitList`](DigitList.md#digitlist) = [`_$add`](DigitList.md#_$add)<`SUM`, `MUL_SCALE`\> |
| `NEXT_SCALE` | extends [`DigitList`](DigitList.md#digitlist) = [[`Zero`](Digit.md#zero), ...SCALE] |
| `DONE` | extends `boolean` = `A` extends [] ? ``true`` : ``false`` |

#### Defined in

[digit-list/multiply.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit-list/multiply.ts#L3)

___

### \_$multiplyDigit

Ƭ **\_$multiplyDigit**<`A`, `B`\>: `B` extends ``"0"`` ? [``"0"``] : `_$multiplyDigit2`<`A`, `B`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`DigitList`](DigitList.md#digitlist) |
| `B` | extends [`Digit`](Digit.md#digit) |

#### Defined in

[digit-list/multiply-digit.ts:19](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit-list/multiply-digit.ts#L19)

___

### \_$pop

Ƭ **\_$pop**<`T`\>: `T` extends [] ? [] : `T` extends [...(infer X), `unknown`] ? `X` : []

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`DigitList`](DigitList.md#digitlist) |

#### Defined in

[digit-list/pop.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit-list/pop.ts#L3)

___

### \_$shift

Ƭ **\_$shift**<`T`\>: `T` extends [] ? [] : `T` extends [`unknown`, ...(infer X)] ? `X` : []

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`DigitList`](DigitList.md#digitlist) |

#### Defined in

[digit-list/shift.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit-list/shift.ts#L3)

___

### \_$subtract

Ƭ **\_$subtract**<`A`, `B`\>: [`_$trim`](DigitList.md#_$trim)<`_$subtract2`<`A`, `B`\>\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`DigitList`](DigitList.md#digitlist) |
| `B` | extends [`DigitList`](DigitList.md#digitlist) |

#### Defined in

[digit-list/subtract.ts:24](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit-list/subtract.ts#L24)

___

### \_$toString

Ƭ **\_$toString**<`T`, `JOIN`, `RESULT`\>: `RESULT`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`DigitList`](DigitList.md#digitlist) |
| `JOIN` | `_$toString2`<`T`\> |
| `RESULT` | `JOIN` extends ``""`` ? ``"0"`` : `JOIN` |

#### Defined in

[digit-list/to-string.ts:10](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit-list/to-string.ts#L10)

___

### \_$trim

Ƭ **\_$trim**<`A`, `TRIM`, `OUTPUT`\>: `OUTPUT`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`DigitList`](DigitList.md#digitlist) |
| `TRIM` | extends [`DigitList`](DigitList.md#digitlist) = `_$trim2`<`A`\> |
| `OUTPUT` | extends [`DigitList`](DigitList.md#digitlist) = `TRIM` extends [] ? [``"0"``] : `TRIM` |

#### Defined in

[digit-list/trim.ts:10](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit-list/trim.ts#L10)
