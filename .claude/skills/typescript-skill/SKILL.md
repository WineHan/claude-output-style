---
name: typescript-skill
description:
  TypeScript 的最佳實踐和常見問題，前端專案中 TypeScript 的最佳實踐和常見問題
---


# TypeScript 最佳實踐和常見問題

## 限制 any 型態的使用頻率

- 使用 `any` 型態沒有任何型態安全可言，它讓你完全跳過型別檢查！
- 非必要請盡量不要使用 `any`
- 當型別未知時，優先使用 `unknown` 取代 `any`，它會強制你先做型別收窄才能操作
```ts
function handle(value: unknown) {
  if (typeof value === 'string') {
    console.log(value.toUpperCase()); // 收窄後才能使用
  }
}
```

## 謹慎使用型態斷言（as）與非空斷言（!）

- 兩者都是繞過型別系統的手段，應盡量避免
- 優先使用 optional chaining `?.` 取代非空斷言 `!`
```ts
// 避免
const len = user!.name.length;

// 優先
const len = user?.name.length;
```

## 優先使用「型態註記」，而非「型態斷言」
```ts
interface Person {
  name: string;
}

const people1: Person = { name: 'Henry' };          // 優先「型態註記」（Type Annotation）
const people2 = { name: 'Henry' } as Person;        // 非必要才使用「型態斷言」（Type Assertion）
```

## 優先使用 Interface，除非需要聯集型態或定義函式「型別」才選用 Type

## 避免使用物件包裝型態

- TS 型別分為基本型態與包裝物件：`string` 是基本型態，`String` 是包裝物件
- 宣告型態時請一律使用 `string`，不要使用 `String`
```ts
const name: string = 'Henry';  // ✅
const name2: String = 'Henry'; // ❌ 非必要不要使用 String
```

## 使用 readonly 來避免就地修改造成的錯誤
```ts
interface Member {
  readonly name: string;
}

const member1: Member = { name: 'aa' };
member1.name = 'bb'; // TS 錯誤！Cannot assign to 'name' because it is a read-only property.
```

## 避免可推斷的型態使程式碼更複雜

從 JavaScript 轉換到 TypeScript 時，開發者容易習慣性地為所有變數都加上型別。然而，過度標註型別不僅沒有幫助，反而會造成反效果，也被視為不良的程式風格。

應避免這樣寫：
```ts
let x: number = 12; // ❌ 多餘的型別標註
```

而是直接寫成：
```ts
let x = 12; // ✅ TypeScript 自動推斷為 number
```

TypeScript 推斷出的型別有時甚至比手動標註的更加精確：
```ts
const axis1: string = 'x'; // 型別為寬泛的 string
const axis2 = 'y';          // 型別被推斷為字面量型別 'y'，更精確
```

> 仍需明確標註型別的情況：函式參數、回傳值、定義 object literal 時

## 善用內建 Utility Types

TypeScript 提供多種內建工具型別，可以減少重複的型別定義：

| Utility Type     | 說明                                  |
| ---------------- | ------------------------------------- |
| `Partial<T>`     | 將 T 的所有屬性變為可選               |
| `Required<T>`    | 將 T 的所有屬性變為必填               |
| `Readonly<T>`    | 將 T 的所有屬性變為唯讀               |
| `Pick<T, K>`     | 從 T 中挑選指定屬性 K                 |
| `Omit<T, K>`     | 從 T 中排除指定屬性 K                 |
| `Record<K, V>`   | 建立 key 為 K、value 為 V 的物件型別  |
| `ReturnType<T>`  | 取得函式 T 的回傳型別                 |
| `Parameters<T>`  | 取得函式 T 的參數型別（以 tuple 表示）|
```ts
interface User {
  id: number;
  name: string;
  email: string;
}

type UserPreview = Pick<User, 'id' | 'name'>;
type UserUpdate = Partial<Omit<User, 'id'>>;
```