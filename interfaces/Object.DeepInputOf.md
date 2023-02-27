[hkt-toolbelt](../Home.md) / [Object](../modules/Object.md) / DeepInputOf

# Interface: DeepInputOf

[Object](../modules/Object.md).DeepInputOf

Given a higher-kinded type `K`, returns a union of either the input of `K`,
or a recursive object whose values are exclusively the input of `K`.

**`Example`**

```ts
$<Object.DeepInputOf, Number.IsInteger>>
// number | { [key: string]: number | { [key: string]: number | { ... } } }
```

## Hierarchy

- `Kind`

  ↳ **`DeepInputOf`**
