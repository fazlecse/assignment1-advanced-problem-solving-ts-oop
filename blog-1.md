# `any` vs `unknown` in TypeScript

`any` is called a **type safety hole** because it disables TypeScript’s type checking.  
You can perform any operation without compile-time errors, even unsafe ones.

```ts
let value: any = "hello";
const result = value.toFixed; // no getting error
console.log(result);
```

`unknown` is safer because TypeScript forces you to check the type before using it.

```ts
let value: unknown = "hello";

if (typeof value === "string") {
  console.log(value.toUpperCase());
}
```

This checking process is called **type narrowing**.

Type narrowing means converting a broad or uncertain type into a more specific type after validation.

In the example above:

- Before checking → `value` is `unknown`
- After `typeof value === "string"` → `value` becomes `string`
