[hkt-toolbelt](../README.md) / Digit

# Namespace: Digit

## Table of contents

### Interfaces

- [Add](../interfaces/Digit.Add.md)
- [AddTens](../interfaces/Digit.AddTens.md)
- [AddTens\_T](../interfaces/Digit.AddTens_T.md)
- [Compare](../interfaces/Digit.Compare.md)
- [Decrement](../interfaces/Digit.Decrement.md)
- [DecrementTens](../interfaces/Digit.DecrementTens.md)
- [Increment](../interfaces/Digit.Increment.md)
- [IncrementTens](../interfaces/Digit.IncrementTens.md)
- [Multiply](../interfaces/Digit.Multiply.md)
- [MultiplyTens](../interfaces/Digit.MultiplyTens.md)
- [Subtract](../interfaces/Digit.Subtract.md)
- [SubtractTens](../interfaces/Digit.SubtractTens.md)

### Type Aliases

- [Digit](Digit.md#digit)
- [Zero](Digit.md#zero)
- [\_$add](Digit.md#_$add)
- [\_$addTens](Digit.md#_$addtens)
- [\_$compare](Digit.md#_$compare)
- [\_$decrement](Digit.md#_$decrement)
- [\_$decrementTens](Digit.md#_$decrementtens)
- [\_$increment](Digit.md#_$increment)
- [\_$incrementTens](Digit.md#_$incrementtens)
- [\_$multiply](Digit.md#_$multiply)
- [\_$multiplyTens](Digit.md#_$multiplytens)
- [\_$subtract](Digit.md#_$subtract)
- [\_$subtractTens](Digit.md#_$subtracttens)

## Type Aliases

### Digit

Ƭ **Digit**: ``"0"`` \| ``"1"`` \| ``"2"`` \| ``"3"`` \| ``"4"`` \| ``"5"`` \| ``"6"`` \| ``"7"`` \| ``"8"`` \| ``"9"``

#### Defined in

[digit/digit.ts:1](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit/digit.ts#L1)

___

### Zero

Ƭ **Zero**: ``"0"``

#### Defined in

[digit/zero.ts:1](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit/zero.ts#L1)

___

### \_$add

Ƭ **\_$add**<`A`, `B`\>: `_$add_LUT`[`A`][`B`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`Digit`](Digit.md#digit) |
| `B` | extends [`Digit`](Digit.md#digit) |

#### Defined in

[digit/add.ts:16](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit/add.ts#L16)

___

### \_$addTens

Ƭ **\_$addTens**<`A`, `B`\>: `_$addTens_LUT`[`A`][`B`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`Digit`](Digit.md#digit) |
| `B` | extends [`Digit`](Digit.md#digit) |

#### Defined in

[digit/add-tens.ts:16](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit/add-tens.ts#L16)

___

### \_$compare

Ƭ **\_$compare**<`A`, `B`\>: `_$compare_LUT`[`A`][`B`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`Digit`](Digit.md#digit) |
| `B` | extends [`Digit`](Digit.md#digit) |

#### Defined in

[digit/compare.ts:16](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit/compare.ts#L16)

___

### \_$decrement

Ƭ **\_$decrement**<`A`\>: `_$decrement_LUT`[`A`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`Digit`](Digit.md#digit) |

#### Defined in

[digit/decrement.ts:5](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit/decrement.ts#L5)

___

### \_$decrementTens

Ƭ **\_$decrementTens**<`A`\>: `_$decrementTens_LUT`[`A`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`Digit`](Digit.md#digit) |

#### Defined in

[digit/decrement-tens.ts:5](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit/decrement-tens.ts#L5)

___

### \_$increment

Ƭ **\_$increment**<`A`\>: `_$increment_LUT`[`A`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`Digit`](Digit.md#digit) |

#### Defined in

[digit/increment.ts:5](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit/increment.ts#L5)

___

### \_$incrementTens

Ƭ **\_$incrementTens**<`A`\>: `_$incrementTens_LUT`[`A`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`Digit`](Digit.md#digit) |

#### Defined in

[digit/increment-tens.ts:5](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit/increment-tens.ts#L5)

___

### \_$multiply

Ƭ **\_$multiply**<`A`, `B`\>: `_$multiply_LUT`[`A`][`B`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`Digit`](Digit.md#digit) |
| `B` | extends [`Digit`](Digit.md#digit) |

#### Defined in

[digit/multiply.ts:16](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit/multiply.ts#L16)

___

### \_$multiplyTens

Ƭ **\_$multiplyTens**<`A`, `B`\>: `_$multiplyTens_LUT`[`A`][`B`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`Digit`](Digit.md#digit) |
| `B` | extends [`Digit`](Digit.md#digit) |

#### Defined in

[digit/multiply-tens.ts:16](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit/multiply-tens.ts#L16)

___

### \_$subtract

Ƭ **\_$subtract**<`A`, `B`\>: `_$subtract_LUT`[`A`][`B`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`Digit`](Digit.md#digit) |
| `B` | extends [`Digit`](Digit.md#digit) |

#### Defined in

[digit/subtract.ts:16](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit/subtract.ts#L16)

___

### \_$subtractTens

Ƭ **\_$subtractTens**<`A`, `B`\>: `_$subtractTens_LUT`[`A`][`B`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | extends [`Digit`](Digit.md#digit) |
| `B` | extends [`Digit`](Digit.md#digit) |

#### Defined in

[digit/subtract-tens.ts:16](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/digit/subtract-tens.ts#L16)
