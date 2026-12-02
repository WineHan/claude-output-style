---
name: core-naming
description: 前端專案中常見的命名問題與最佳實踐，涵蓋變數、函式、型別等命名規範，以及如何避免不清晰或誤導性的命名。
---

## 變數命名規範

### 1. Avoid `var` Keyword: A Relic of the Past

Before ES6, the `var` keyword was the primary way to declare variables. However, it had some quirks and limitations that often led to unexpected results and made debugging more challenging.

In modern JavaScript, we generally avoid using `var` and instead opt for `let` and `const`, which offer more predictable and block-scoped behavior, making your code easier to understand and maintain.

### 2. `let`: Variables That Can Change

Use the `let` keyword to declare variables whose values you might need to change later in your code.

### 3. `const`: Constants for Unchanging Values

If you have a value that shouldn't change throughout your program, use the `const` keyword.

> A good rule of thumb is to use `const` by default and only switch to `let` if you know you'll need to reassign the variable's value later.

### 4. Clarity and Descriptiveness

The primary goal of variable naming is to convey the purpose and content of the variable clearly. Choose names that are self-explanatory and accurately reflect the data they store.

- ✅ Good: `firstName`, `totalPrice`, `productDescription`
- 🔴 Bad: `x`, `a`, `temp`

### 5. Use Meaningful Words

Avoid abbreviations or overly technical jargon that might confuse other developers.

- ✅ Good: `customerName`, `orderStatus`, `employeeRecord`
- 🔴 Bad: `custNm`, `ordSt`, `empRec`

### 6. Camel Case Convention

The most widely adopted naming convention for variables in JavaScript is the camel case.

- ✅ Good: `fullName`, `dateOfBirth`, `shippingAddress`
- 🔴 Bad: `full_name`, `dateofbirth`, `shipping_address`

### 7. Constants in Uppercase

If you have variables that hold constant values and shouldn't be modified, declare them in uppercase with underscores separating words.

- ✅ Good: `TAX_RATE`, `API_KEY`, `MAX_ATTEMPTS`
- 🔴 Bad: `taxRate`, `apiKey`, `maxAttempts`

### 8. Avoid Single-Letter Variables

While single-letter variables might be tempting for quick iterations, they generally make code less readable.

- ✅ Good: `counter`, `index`, `sum`
- 🔴 Bad (except for specific cases): `i`, `j`, `k`

### 9. Use Plurals for Arrays

If your variable represents an array, use a plural name to signify that it contains multiple elements.

- ✅ Good: `productNames`, `orderItems`, `employeeList`
- 🔴 Bad: `productName`, `orderItem`, `employee`

### 10. Prefix Boolean Variables

For boolean variables, consider using prefixes like `is`, `has`, or `can` to make their purpose clear.

- ✅ Good: `isActive`, `hasDiscount`, `canEdit`, `isLoggedIn`
- 🔴 Bad: `active`, `discountApplied`, `editEnabled`, `loggedIn`

### 11. Scope-Aware Naming

If you're working with variables within specific scopes, consider incorporating prefixes or suffixes that indicate their scope.

- ✅ Good: `globalCounter`, `localIndex`, `moduleSpecificConfig`
- 🔴 Bad: `counter`, `index`, `config`

### 12. Declare Separately

It's good practice to declare each variable on its own line for better readability.

- ✅ Good:
  ```js
  let isActive = false
  let canEdit = true
  ```
- 🔴 Bad:
  ```js
  let isActive = false; let canEdit = true
  ```

### 13. Class Name Conventions for JS and CSS
When an HTML class name is used in JavaScript, it's common to have separate class names for CSS and JavaScript purposes. For example, you might have `class="model-group-block js-model-group-block"`, where `model-group-block` is used for styling in CSS, and `js-model-group-block` is used for selecting the element in JavaScript. It's important to follow this naming convention consistently to maintain clarity and separation of concerns between styling and scripting.

### 14. CSS 的命名是否都是小寫字母，並且使用連字號（kebab-case）分隔？（例如：`model-group-block`）

### 15. cookie 的命名的新增或變更
- 如果變更或是有操作到 Cookie 部分，確認命名是否為
    - _gbt_ow-[Cookie名稱]_[國家代碼]）
    - 例如：`_gbt_ow-user_id_tw`）