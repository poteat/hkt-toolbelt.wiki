[hkt-toolbelt](../README.md) / Parser

# Namespace: Parser

## Table of contents

### Interfaces

- [Choice](../interfaces/Parser.Choice.md)
- [Letter](../interfaces/Parser.Letter.md)
- [Letters](../interfaces/Parser.Letters.md)
- [Many1](../interfaces/Parser.Many1.md)
- [Map](../interfaces/Parser.Map.md)
- [ObjectSequence](../interfaces/Parser.ObjectSequence.md)
- [Optional](../interfaces/Parser.Optional.md)
- [Parser](../interfaces/Parser.Parser.md)
- [Run](../interfaces/Parser.Run.md)
- [Sequence](../interfaces/Parser.Sequence.md)
- [String](../interfaces/Parser.String.md)
- [TakeSequence](../interfaces/Parser.TakeSequence.md)

### Type Aliases

- [\_$choice](Parser.md#_$choice)
- [\_$letter](Parser.md#_$letter)
- [\_$letters](Parser.md#_$letters)
- [\_$letters2](Parser.md#_$letters2)
- [\_$many1](Parser.md#_$many1)
- [\_$map](Parser.md#_$map)
- [\_$objectSequence](Parser.md#_$objectsequence)
- [\_$optional](Parser.md#_$optional)
- [\_$run](Parser.md#_$run)
- [\_$sequence](Parser.md#_$sequence)
- [\_$state](Parser.md#_$state)
- [\_$string](Parser.md#_$string)
- [\_\_$letter](Parser.md#__$letter)

## Type Aliases

### \_$choice

Ƭ **\_$choice**<`PX`, `STATE`, `MATCH_RESULT`, `NEW_STATE`\>: `NEW_STATE`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `PX` | extends [`Parser`](../interfaces/Parser.Parser.md)[] |
| `STATE` | extends [`_$state`](Parser.md#_$state) |
| `MATCH_RESULT` | extends [`_$state`](Parser.md#_$state) = [`_$cast`](Type.md#_$cast)<[`$`](../README.md#$)<[`$`](../README.md#$)<[`Pipe`](../interfaces/Kind.Pipe.md), [[`$`](../README.md#$)<[`Map`](../interfaces/List.Map.md), [`$`](../README.md#$)<[`Apply`](../interfaces/Kind.Apply.md), `STATE`\>\>, [`$`](../README.md#$)<[`Find`](../interfaces/List.Find.md), [`$`](../README.md#$)<[`NotEquals`](../interfaces/Conditional.NotEquals.md), `never`\>\>]\>, `PX`\>, [`_$state`](Parser.md#_$state)\> |
| `NEW_STATE` | extends [`_$state`](Parser.md#_$state) = `MATCH_RESULT` extends `never` ? `never` : { `index`: `MATCH_RESULT`[``"index"``] ; `input`: `STATE`[``"input"``] ; `result`: `MATCH_RESULT`[``"result"``]  } |

#### Defined in

[parser/choice.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/parser/choice.ts#L3)

___

### \_$letter

Ƭ **\_$letter**<`STATE`, `SLICED_INPUT`, `MATCH_RESULT`\>: `MATCH_RESULT` extends `never` ? `never` : { `index`: [`_$increment`](NaturalNumber.md#_$increment)<`STATE`[``"index"``]\> ; `input`: `STATE`[``"input"``] ; `result`: `MATCH_RESULT`  }

#### Type parameters

| Name | Type |
| :------ | :------ |
| `STATE` | extends [`_$state`](Parser.md#_$state) |
| `SLICED_INPUT` | extends `string` = [`_$slice`](String.md#_$slice)<`STATE`[``"input"``], `STATE`[``"index"``]\> |
| `MATCH_RESULT` | extends `string` = `SLICED_INPUT` extends \`${infer L}${string}\` ? `L` extends [`__$letter`](Parser.md#__$letter) ? `L` : `never` : `never` |

#### Defined in

[parser/letter.ts:57](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/parser/letter.ts#L57)

___

### \_$letters

Ƭ **\_$letters**<`STATE`, `SLICED_INPUT`, `MATCH`, `NEW_INDEX`, `NEW_STATE`\>: `NEW_STATE`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `STATE` | extends [`_$state`](Parser.md#_$state) |
| `SLICED_INPUT` | extends `string` = [`_$slice`](String.md#_$slice)<`STATE`[``"input"``], `STATE`[``"index"``]\> |
| `MATCH` | extends `string` = [`_$letters2`](Parser.md#_$letters2)<`SLICED_INPUT`\> |
| `NEW_INDEX` | extends [`Number`](Number.md#number) = [`_$add`](NaturalNumber.md#_$add)<`STATE`[``"index"``], [`_$length`](String.md#_$length)<`MATCH`\>\> |
| `NEW_STATE` | extends [`_$state`](Parser.md#_$state) = `MATCH` extends ``""`` ? `never` : { `index`: `NEW_INDEX` ; `input`: `STATE`[``"input"``] ; `result`: `MATCH`  } |

#### Defined in

[parser/letters.ts:14](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/parser/letters.ts#L14)

___

### \_$letters2

Ƭ **\_$letters2**<`S`, `MATCH`\>: ``0`` extends ``1`` ? `never` : `S` extends \`${infer Head}${infer Tail}\` ? `Head` extends [`__$letter`](Parser.md#__$letter) ? [`_$letters2`](Parser.md#_$letters2)<`Tail`, \`${MATCH}${Head}\`\> : `MATCH` : `MATCH`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends `string` |
| `MATCH` | extends `string` = ``""`` |

#### Defined in

[parser/letters.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/parser/letters.ts#L3)

___

### \_$many1

Ƭ **\_$many1**<`STATE`, `P`, `RESULTS`, `NEXT_STATE`, `NEXT_RESULTS`\>: ``0`` extends ``1`` ? `never` : [`_$equals`](Conditional.md#_$equals)<`NEXT_STATE`, `never`\> extends ``true`` ? `RESULTS` extends [] ? `never` : { `index`: `STATE`[``"index"``] ; `input`: `STATE`[``"input"``] ; `result`: `RESULTS`  } : [`_$many1`](Parser.md#_$many1)<`NEXT_STATE`, `P`, `NEXT_RESULTS`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `STATE` | extends [`_$state`](Parser.md#_$state) |
| `P` | extends [`Parser`](../interfaces/Parser.Parser.md) |
| `RESULTS` | extends `unknown`[] = [] |
| `NEXT_STATE` | extends [`_$state`](Parser.md#_$state) = [`$`](../README.md#$)<`P`, [`_$cast`](Type.md#_$cast)<`STATE`, [`_$inputOf`](Kind.md#_$inputof)<`P`\>\>\> |
| `NEXT_RESULTS` | extends `unknown`[] = [...RESULTS, `NEXT_STATE`[``"result"``]] |

#### Defined in

[parser/many1.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/parser/many1.ts#L3)

___

### \_$map

Ƭ **\_$map**<`STATE`, `P`, `K`, `NEW_STATE`\>: `NEW_STATE` extends `never` ? `never` : { `index`: `NEW_STATE`[``"index"``] ; `input`: `NEW_STATE`[``"input"``] ; `result`: [`$`](../README.md#$)<`K`, [`_$cast`](Type.md#_$cast)<`NEW_STATE`[``"result"``], [`_$inputOf`](Kind.md#_$inputof)<`K`\>\>\>  }

#### Type parameters

| Name | Type |
| :------ | :------ |
| `STATE` | extends [`_$state`](Parser.md#_$state) |
| `P` | extends [`Parser`](../interfaces/Parser.Parser.md) |
| `K` | extends [`Kind`](../classes/Kind.Kind.md) |
| `NEW_STATE` | extends [`_$state`](Parser.md#_$state) = [`$`](../README.md#$)<`P`, [`_$cast`](Type.md#_$cast)<`STATE`, [`_$inputOf`](Kind.md#_$inputof)<`P`\>\>\> |

#### Defined in

[parser/map.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/parser/map.ts#L3)

___

### \_$objectSequence

Ƭ **\_$objectSequence**<`STATE`, `PX`, `RESULTS`, `ACTIVE_PX`, `NEXT_PX`, `NEXT_STATE`, `NEXT_RESULTS`, `IS_DONE`\>: `IS_DONE` extends ``true`` ? `NEXT_STATE` extends `never` ? `never` : { `index`: `NEXT_STATE`[``"index"``] ; `input`: `STATE`[``"input"``] ; `result`: `NEXT_RESULTS`  } : [`_$objectSequence`](Parser.md#_$objectsequence)<`NEXT_STATE`, `NEXT_PX`, `NEXT_RESULTS`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `STATE` | extends [`_$state`](Parser.md#_$state) |
| `PX` | extends ([`string`, [`Parser`](../interfaces/Parser.Parser.md)] \| [`Parser`](../interfaces/Parser.Parser.md))[] |
| `RESULTS` | extends `Record`<`string`, `unknown`\> = {} |
| `ACTIVE_PX` | extends [`string`, [`Parser`](../interfaces/Parser.Parser.md)] \| [`Parser`](../interfaces/Parser.Parser.md) = [`_$first`](List.md#_$first)<`PX`\> |
| `NEXT_PX` | extends ([`string`, [`Parser`](../interfaces/Parser.Parser.md)] \| [`Parser`](../interfaces/Parser.Parser.md))[] = [`_$cast`](Type.md#_$cast)<[`_$shift`](List.md#_$shift)<`PX`\>, ([`string`, [`Parser`](../interfaces/Parser.Parser.md)] \| [`Parser`](../interfaces/Parser.Parser.md))[]\> |
| `NEXT_STATE` | extends [`_$state`](Parser.md#_$state) = `ACTIVE_PX` extends [`string`, [`Parser`](../interfaces/Parser.Parser.md)] ? [`$`](../README.md#$)<`ACTIVE_PX`[``1``], [`_$cast`](Type.md#_$cast)<`STATE`, [`_$inputOf`](Kind.md#_$inputof)<`ACTIVE_PX`[``1``]\>\>\> : `ACTIVE_PX` extends [`Parser`](../interfaces/Parser.Parser.md) ? [`$`](../README.md#$)<`ACTIVE_PX`, [`_$cast`](Type.md#_$cast)<`STATE`, [`_$inputOf`](Kind.md#_$inputof)<`ACTIVE_PX`\>\>\> : `never` |
| `NEXT_RESULTS` | extends `Record`<`string`, `unknown`\> = `ACTIVE_PX` extends [`string`, [`Parser`](../interfaces/Parser.Parser.md)] ? [`_$merge`](Object.md#_$merge)<`RESULTS`, { [K in ACTIVE\_PX[0]]: NEXT\_STATE["result"] }\> : `RESULTS` |
| `IS_DONE` | extends `boolean` = `NEXT_PX` extends [] ? ``true`` : `NEXT_STATE` extends `never` ? ``false`` : ``false`` |

#### Defined in

[parser/object-sequence.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/parser/object-sequence.ts#L3)

___

### \_$optional

Ƭ **\_$optional**<`STATE`, `P`, `RESULT`, `NEXT_STATE`\>: [`_$equals`](Conditional.md#_$equals)<`NEXT_STATE`, `never`\> extends ``true`` ? { `index`: `STATE`[``"index"``] ; `input`: `STATE`[``"input"``] ; `result`: `RESULT`  } : { `index`: `NEXT_STATE`[``"index"``] ; `input`: `STATE`[``"input"``] ; `result`: `NEXT_STATE`[``"result"``]  }

#### Type parameters

| Name | Type |
| :------ | :------ |
| `STATE` | extends [`_$state`](Parser.md#_$state) |
| `P` | extends [`Parser`](../interfaces/Parser.Parser.md) |
| `RESULT` | `never` |
| `NEXT_STATE` | extends [`_$state`](Parser.md#_$state) = [`$`](../README.md#$)<`P`, [`_$cast`](Type.md#_$cast)<`STATE`, [`_$inputOf`](Kind.md#_$inputof)<`P`\>\>\> |

#### Defined in

[parser/optional.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/parser/optional.ts#L3)

___

### \_$run

Ƭ **\_$run**<`P`, `X`\>: [`$`](../README.md#$)<`P`, [`_$cast`](Type.md#_$cast)<{ `index`: ``0`` ; `input`: `X` ; `result`: `never`  }, [`_$inputOf`](Kind.md#_$inputof)<`P`\>\>\>[``"result"``]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `P` | extends [`Parser`](../interfaces/Parser.Parser.md) |
| `X` | extends `string` |

#### Defined in

[parser/run.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/parser/run.ts#L3)

___

### \_$sequence

Ƭ **\_$sequence**<`STATE`, `PX`, `RESULTS`, `ACTIVE_PX`, `NEXT_PX`, `NEXT_STATE`, `NEXT_RESULTS`, `IS_DONE`\>: `IS_DONE` extends ``true`` ? `NEXT_STATE` extends `never` ? `never` : { `index`: `NEXT_STATE`[``"index"``] ; `input`: `STATE`[``"input"``] ; `result`: `NEXT_RESULTS`  } : [`_$sequence`](Parser.md#_$sequence)<`NEXT_STATE`, `NEXT_PX`, `NEXT_RESULTS`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `STATE` | extends [`_$state`](Parser.md#_$state) |
| `PX` | extends [`Parser`](../interfaces/Parser.Parser.md)[] |
| `RESULTS` | extends `unknown`[] = [] |
| `ACTIVE_PX` | extends [`Parser`](../interfaces/Parser.Parser.md) = [`_$first`](List.md#_$first)<`PX`\> |
| `NEXT_PX` | extends [`Parser`](../interfaces/Parser.Parser.md)[] = [`_$cast`](Type.md#_$cast)<[`_$shift`](List.md#_$shift)<`PX`\>, [`Parser`](../interfaces/Parser.Parser.md)[]\> |
| `NEXT_STATE` | extends [`_$state`](Parser.md#_$state) = [`$`](../README.md#$)<`ACTIVE_PX`, [`_$cast`](Type.md#_$cast)<`STATE`, [`_$inputOf`](Kind.md#_$inputof)<`ACTIVE_PX`\>\>\> |
| `NEXT_RESULTS` | extends `unknown`[] = [...RESULTS, `NEXT_STATE`[``"result"``]] |
| `IS_DONE` | extends `boolean` = `NEXT_PX` extends [] ? ``true`` : `NEXT_STATE` extends `never` ? ``false`` : ``false`` |

#### Defined in

[parser/sequence.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/parser/sequence.ts#L3)

___

### \_$state

Ƭ **\_$state**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `index` | [`Number`](Number.md#number) | The current index in the input string to begin matching. |
| `input` | `string` | The string to match on. |
| `result` | `unknown` | The result of the match. |

#### Defined in

[parser/state.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/parser/state.ts#L3)

___

### \_$string

Ƭ **\_$string**<`STATE`, `TARGET`, `SLICED_INPUT`, `MATCH_RESULT`, `NEW_INDEX`, `NEW_STATE`\>: `NEW_STATE`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `STATE` | extends [`_$state`](Parser.md#_$state) |
| `TARGET` | extends `string` |
| `SLICED_INPUT` | extends `string` = [`_$slice`](String.md#_$slice)<`STATE`[``"input"``], `STATE`[``"index"``]\> |
| `MATCH_RESULT` | extends `string` = `SLICED_INPUT` extends \`${TARGET}${string}\` ? `TARGET` : `never` |
| `NEW_INDEX` | extends `number` = [`_$add`](NaturalNumber.md#_$add)<`STATE`[``"index"``], [`_$length`](String.md#_$length)<`MATCH_RESULT`\>\> |
| `NEW_STATE` | extends [`_$state`](Parser.md#_$state) = `MATCH_RESULT` extends `never` ? `never` : { `index`: `NEW_INDEX` ; `input`: `STATE`[``"input"``] ; `result`: `MATCH_RESULT`  } |

#### Defined in

[parser/string.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/parser/string.ts#L3)

___

### \_\_$letter

Ƭ **\_\_$letter**: ``"a"`` \| ``"b"`` \| ``"c"`` \| ``"d"`` \| ``"e"`` \| ``"f"`` \| ``"g"`` \| ``"h"`` \| ``"i"`` \| ``"j"`` \| ``"k"`` \| ``"l"`` \| ``"m"`` \| ``"n"`` \| ``"o"`` \| ``"p"`` \| ``"q"`` \| ``"r"`` \| ``"s"`` \| ``"t"`` \| ``"u"`` \| ``"v"`` \| ``"w"`` \| ``"x"`` \| ``"y"`` \| ``"z"`` \| ``"A"`` \| ``"B"`` \| ``"C"`` \| ``"D"`` \| ``"E"`` \| ``"F"`` \| ``"G"`` \| ``"H"`` \| ``"I"`` \| ``"J"`` \| ``"K"`` \| ``"L"`` \| ``"M"`` \| ``"N"`` \| ``"O"`` \| ``"P"`` \| ``"Q"`` \| ``"R"`` \| ``"S"`` \| ``"T"`` \| ``"U"`` \| ``"V"`` \| ``"W"`` \| ``"X"`` \| ``"Y"`` \| ``"Z"``

#### Defined in

[parser/letter.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/parser/letter.ts#L3)
