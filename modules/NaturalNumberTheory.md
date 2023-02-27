[hkt-toolbelt](../README.md) / NaturalNumberTheory

# Namespace: NaturalNumberTheory

## Table of contents

### Type Aliases

- [Collatz](NaturalNumberTheory.md#collatz)
- [CollatzSequence](NaturalNumberTheory.md#collatzsequence)

## Type Aliases

### Collatz

Ƭ **Collatz**: [`$`](../README.md#$)<[`$`](../README.md#$)<[`$`](../README.md#$)<[`If`](../interfaces/Conditional.If.md), [`IsEven`](../interfaces/NaturalNumber.IsEven.md)\>, [`$`](../README.md#$)<[`DivideBy`](../interfaces/NaturalNumber.DivideBy.md), ``2``\>\>, [`$`](../README.md#$)<[`Pipe`](../interfaces/Kind.Pipe.md), [[`$`](../README.md#$)<[`Multiply`](../interfaces/NaturalNumber.Multiply.md), ``3``\>, [`Increment`](../interfaces/NaturalNumber.Increment.md)]\>\>

#### Defined in

[natural-number-theory/collatz.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/natural-number-theory/collatz.ts#L3)

___

### CollatzSequence

Ƭ **CollatzSequence**: [`$`](../README.md#$)<[`FixSequence`](../interfaces/Combinator.FixSequence.md), [`$`](../README.md#$)<[`$`](../README.md#$)<[`$`](../README.md#$)<[`If`](../interfaces/Conditional.If.md), [`$`](../README.md#$)<[`Equals`](../interfaces/Conditional.Equals.md), ``1``\>\>, [`$`](../README.md#$)<[`Constant`](../interfaces/Function.Constant.md), ``1``\>\>, [`Collatz`](NaturalNumberTheory.md#collatz)\>\>

#### Defined in

[natural-number-theory/collatz.ts:8](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/natural-number-theory/collatz.ts#L8)
