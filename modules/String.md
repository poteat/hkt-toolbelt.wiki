[hkt-toolbelt](../README.md) / String

# Namespace: String

## Table of contents

### Interfaces

- [Append](../interfaces/String.Append.md)
- [EndsWith](../interfaces/String.EndsWith.md)
- [First](../interfaces/String.First.md)
- [FromList](../interfaces/String.FromList.md)
- [Includes](../interfaces/String.Includes.md)
- [Init](../interfaces/String.Init.md)
- [IsString](../interfaces/String.IsString.md)
- [IsTemplate](../interfaces/String.IsTemplate.md)
- [Join](../interfaces/String.Join.md)
- [Last](../interfaces/String.Last.md)
- [Length](../interfaces/String.Length.md)
- [Prepend](../interfaces/String.Prepend.md)
- [Replace](../interfaces/String.Replace.md)
- [Reverse](../interfaces/String.Reverse.md)
- [Slice](../interfaces/String.Slice.md)
- [Split](../interfaces/String.Split.md)
- [StartsWith](../interfaces/String.StartsWith.md)
- [Tail](../interfaces/String.Tail.md)
- [ToList](../interfaces/String.ToList.md)
- [ToLower](../interfaces/String.ToLower.md)
- [ToUpper](../interfaces/String.ToUpper.md)

### Type Aliases

- [\_$append](String.md#_$append)
- [\_$endsWith](String.md#_$endswith)
- [\_$first](String.md#_$first)
- [\_$fromList](String.md#_$fromlist)
- [\_$includes](String.md#_$includes)
- [\_$init](String.md#_$init)
- [\_$isString](String.md#_$isstring)
- [\_$isTemplate](String.md#_$istemplate)
- [\_$join](String.md#_$join)
- [\_$last](String.md#_$last)
- [\_$length](String.md#_$length)
- [\_$prepend](String.md#_$prepend)
- [\_$replace](String.md#_$replace)
- [\_$reverse](String.md#_$reverse)
- [\_$slice](String.md#_$slice)
- [\_$split](String.md#_$split)
- [\_$startsWith](String.md#_$startswith)
- [\_$tail](String.md#_$tail)
- [\_$toList](String.md#_$tolist)
- [\_$toLower](String.md#_$tolower)
- [\_$toUpper](String.md#_$toupper)

## Type Aliases

### \_$append

Ƭ **\_$append**<`Suffix`, `S`\>: \`${S}${Suffix}\`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Suffix` | extends `string` |
| `S` | extends `string` |

#### Defined in

[string/append.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/string/append.ts#L3)

___

### \_$endsWith

Ƭ **\_$endsWith**<`Suffix`, `S`\>: `S` extends \`${string}${Suffix}\` ? ``true`` : ``false``

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Suffix` | extends `string` |
| `S` | extends `string` |

#### Defined in

[string/ends-with.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/string/ends-with.ts#L3)

___

### \_$first

Ƭ **\_$first**<`S`\>: `S` extends \`${infer Head}${string}\` ? `Head` : `string` extends `S` ? `S` : ``""``

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends `string` |

#### Defined in

[string/first.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/string/first.ts#L3)

___

### \_$fromList

Ƭ **\_$fromList**<`T`, `O`\>: ``0`` extends ``1`` ? `never` : `T` extends [infer Head, ...(infer Tail)] ? [`_$fromList`](String.md#_$fromlist)<`Tail`, \`${O}${\_$cast<Head, string\>}\`\> : `O`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `O` | extends `string` = ``""`` |

#### Defined in

[string/from-list.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/string/from-list.ts#L3)

___

### \_$includes

Ƭ **\_$includes**<`Infix`, `S`\>: `S` extends \`${string}${Infix}${string}\` ? ``true`` : ``false``

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Infix` | extends `string` |
| `S` | extends `string` |

#### Defined in

[string/includes.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/string/includes.ts#L3)

___

### \_$init

Ƭ **\_$init**<`S`\>: `string` extends `S` ? `string` : `_$init2`<`S`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends `string` |

#### Defined in

[string/init.ts:12](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/string/init.ts#L12)

___

### \_$isString

Ƭ **\_$isString**<`S`\>: `S` extends `string` ? ``true`` : ``false``

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends `unknown` |

#### Defined in

[string/is-string.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/string/is-string.ts#L3)

___

### \_$isTemplate

Ƭ **\_$isTemplate**<`S`\>: `string` extends `S` ? ``false`` : [`_$some`](List.md#_$some)<[`$`](../README.md#$)<[`Equals`](../interfaces/Conditional.Equals.md), `string`\>, [`_$toList`](String.md#_$tolist)<`S`\>\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends `string` |

#### Defined in

[string/is-template.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/string/is-template.ts#L3)

___

### \_$join

Ƭ **\_$join**<`T`, `D`, `O`\>: [`_$isVariadic`](List.md#_$isvariadic)<`T`\> extends ``true`` ? `string` : `T` extends [infer Head, ...(infer Tail)] ? `Tail` extends [] ? \`${O}${O extends "" ? "" : D}${\_$cast<Head, string\>}\` : [`_$join`](String.md#_$join)<[`_$cast`](Type.md#_$cast)<`Tail`, `string`[]\>, `D`, \`${O}${O extends "" ? "" : D}${\_$cast<Head, string\>}\`\> : `string`[] extends `T` ? \`${O}${string}\` : `O`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string`[] |
| `D` | extends `string` = ``""`` |
| `O` | extends `string` = ``""`` |

#### Defined in

[string/join.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/string/join.ts#L3)

___

### \_$last

Ƭ **\_$last**<`S`\>: `S` extends \`${string}${infer Tail}\` ? `Tail` extends ``""`` ? `S` : [`_$last`](String.md#_$last)<`Tail`\> : `string` extends `S` ? `S` : ``""``

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends `string` |

#### Defined in

[string/last.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/string/last.ts#L3)

___

### \_$length

Ƭ **\_$length**<`S`\>: [`_$isTemplate`](String.md#_$istemplate)<`S`\> extends ``true`` ? `number` : `string` extends `S` ? `number` : [`_$toList`](String.md#_$tolist)<`S`\>[``"length"``]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends `string` |

#### Defined in

[string/length.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/string/length.ts#L3)

___

### \_$prepend

Ƭ **\_$prepend**<`Prefix`, `S`\>: \`${Prefix}${S}\`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Prefix` | extends `string` |
| `S` | extends `string` |

#### Defined in

[string/prepend.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/string/prepend.ts#L3)

___

### \_$replace

Ƭ **\_$replace**<`S`, `From`, `To`\>: [`_$isTemplate`](String.md#_$istemplate)<`From`\> extends ``true`` ? `string` : `string` extends `From` ? `string` : `From` extends ``""`` ? \`${To}${\_$replace2<S, From, To\>}\` : `_$replace2`<`S`, `From`, `To`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends `string` |
| `From` | extends `string` |
| `To` | extends `string` |

#### Defined in

[string/replace.ts:12](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/string/replace.ts#L12)

___

### \_$reverse

Ƭ **\_$reverse**<`S`, `O`\>: `S` extends \`${infer Head}${infer Tail}\` ? [`_$reverse`](String.md#_$reverse)<`Tail`, \`${Head}${O}\`\> : \`${string extends S ? string : ""}${O}\`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends `string` |
| `O` | extends `string` = ``""`` |

#### Defined in

[string/reverse.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/string/reverse.ts#L3)

___

### \_$slice

Ƭ **\_$slice**<`S`, `N`\>: [`_$fromList`](String.md#_$fromlist)<[`_$slice`](List.md#_$slice)<[`_$toList`](String.md#_$tolist)<`S`\>, `N`\>\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends `string` |
| `N` | extends [`Number`](Number.md#number) |

#### Defined in

[string/slice.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/string/slice.ts#L3)

___

### \_$split

Ƭ **\_$split**<`S`, `Delimiter`, `O`\>: [`_$isTemplate`](String.md#_$istemplate)<`Delimiter`\> extends ``true`` ? `string`[] : `string` extends `Delimiter` ? `string`[] : `S` extends \`${infer Head}${Delimiter}${infer Tail}\` ? [`_$split`](String.md#_$split)<`Tail`, `Delimiter`, [...O, `Head`]\> : `S` extends `Delimiter` ? `O` : [...O, `S`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends `string` |
| `Delimiter` | extends `string` = ``""`` |
| `O` | extends `unknown`[] = [] |

#### Defined in

[string/split.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/string/split.ts#L3)

___

### \_$startsWith

Ƭ **\_$startsWith**<`Prefix`, `S`\>: `S` extends \`${Prefix}${string}\` ? ``true`` : ``false``

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Prefix` | extends `string` |
| `S` | extends `string` |

#### Defined in

[string/starts-with.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/string/starts-with.ts#L3)

___

### \_$tail

Ƭ **\_$tail**<`S`\>: `S` extends \`${string}${infer Tail}\` ? `Tail` extends ``""`` ? `S` : `Tail` : `string` extends `S` ? `S` : ``""``

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends `string` |

#### Defined in

[string/tail.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/string/tail.ts#L3)

___

### \_$toList

Ƭ **\_$toList**<`S`, `O`\>: ``0`` extends ``1`` ? `never` : `string` extends `S` ? [`string`] : `S` extends \`${infer Head}${infer Tail}\` ? [`_$toList`](String.md#_$tolist)<`Tail`, [...O, `Head`]\> : `O`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends `string` |
| `O` | extends `string`[] = [] |

#### Defined in

[string/to-list.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/string/to-list.ts#L3)

___

### \_$toLower

Ƭ **\_$toLower**<`S`\>: `Lowercase`<`S`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends `string` |

#### Defined in

[string/to-lower.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/string/to-lower.ts#L3)

___

### \_$toUpper

Ƭ **\_$toUpper**<`S`\>: `Uppercase`<`S`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends `string` |

#### Defined in

[string/to-upper.ts:3](https://github.com/poteat/hkt-toolbelt/blob/61f5028/src/string/to-upper.ts#L3)
