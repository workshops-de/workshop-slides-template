- **Basic implementation**

```typescript
process(input: string): string {
  return input.toUpperCase();
}
```

---

- **Error handling**

```typescript
if (!input) {
  throw new Error('Input is required');
}
```

---

- **Complete solution**

```typescript
export class ExampleService {
  process(input: string): string {
    if (!input) {
      throw new Error('Input is required');
    }
    return input.toUpperCase();
  }
}
```
