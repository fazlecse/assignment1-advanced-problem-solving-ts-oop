# Assignment 1: Advanced Problem Solving with TypeScript & OOP

## Solution Summary

### Problem 1: Filter even numbers

- `filterEvenNumbers(numbers: number[]): number[]`
- Returns only even values from an array.

### Problem 2: Reverse a string

- `reverseString(text: string): string`
- Reverses the characters of a string using `split`, `reverse`, and `join`.

### Problem 3: Union type checking

- `checkType(stringOrNumber: string | number): string`
- Uses `typeof` to distinguish between `string` and `number`.

### Problem 4: Generic object property accessor

- `getProperty<T, K extends keyof T>(obj: T, key: K): T[K]`
- Reads a property value with full type safety.

### Problem 5: Immutable object update

- `toggleReadStatus(book: Book)`
- Returns a copy of the book object with an added `isRead` flag.

### Problem 6: Class inheritance

- Defines a `Person` base class and a `Student` subclass.
- `Student` adds a `grade` property and a `getDetails()` method.

### Problem 7: Array intersection

- `getIntersection<T>(array1: T[], array2: T[]): T[]`
- Returns the common items shared by two arrays.

## How to Run

If you have TypeScript installed globally:

```bash
npm install -g typescript ts-node
```

Compile and run the solution file:

```bash
tsc solutions.ts
node solutions.js
```

Or run directly with `ts-node`:

```bash
npx ts-node solutions.ts
```

## Notes

- `blog-1.md` is great for understanding how TypeScript handles unknown values and why explicit checking matters.
- `blog-2.md` helps you see how to reuse interfaces safely using built-in utility types.
- `solutions.ts` demonstrates core TypeScript features through practical examples.
