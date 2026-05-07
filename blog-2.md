# `Pick` and `Omit` in TypeScript

`Pick` and `Omit` help create smaller, specialized versions of a large interface without rewriting properties manually. This prevents code duplication and keeps code DRY (Don't Repeat Yourself).

## `Pick`

`Pick` selects specific properties from an existing interface.

```ts
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
}

type PublicUser = Pick<User, "id" | "name">;
```

Here, `PublicUser` only contains `id` and `name`.

---

## `Omit`

`Omit` removes specific properties from an interface.

```ts
type SafeUser = Omit<User, "password">;
```

`SafeUser` contains everything except `password`.

---

## Why This Keeps Code DRY

Without `Pick` or `Omit`, you would need to create new interfaces manually:

```ts
interface PublicUser {
  id: number;
  name: string;
}
```

This duplicates code and becomes hard to maintain.

If the original `User` interface changes, all copied interfaces must also be updated manually.

Using `Pick` and `Omit` creates reusable "slices" of the master interface, so changes in the main interface automatically propagate everywhere.