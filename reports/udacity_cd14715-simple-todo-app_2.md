# 🔍 Code Review Report

## Summary

| Metric | Value |
|--------|-------|
| **Overall Score** | 8/100 |
| **Files Reviewed** | 1 |
| **Critical Issues** | 3 |
| **High Priority Tests** | 8 |
| **Refactoring Opportunities** | 7 |

## 🎯 Top Recommendations

1. 🚨 **security**: Do not merge. searchTodos (keyword), searchTodosByStatus (completed: string), and getTodosByUser (userId) build SQL by string interpolation/concatenation. Convert all three to bound parameters ($1) and validate inputs; type the status filter as boolean.
   - Files: src/todo.ts

2. 🚨 **security**: getTodosByUser returns any user's todos for any supplied userId. Add an authorization check that the authenticated caller may read the requested user's todos before querying.
   - Files: src/todo.ts

3. ⚠️ **maintainability**: Remove the intentional 'VULNERABILITY' / 'VULNERABLE' markers from production code, which contradicts the 'Clean, secure implementation' header. If vulnerable variants are needed for training, isolate them in a non-production module excluded from the build and exports.
   - Files: src/todo.ts

4. ⚠️ **test-coverage**: Add tests before merge: SQL-injection regression tests for all three search functions (assert parameters are bound), plus boundary tests for validateTodoInput (200/201-char title, whitespace-only title, 1000+ char description) and sanitizeInput escaping. The file currently has no test coverage.
   - Files: src/todo.ts

5. ⚠️ **bug-risk**: Search correctness: createTodo HTML-encodes titles/descriptions before storage, so searches for O'Brien or A & B will not match stored entities. Also SELECT * returns created_at while the Todo interface expects createdAt; add an explicit row-to-Todo mapper. Store raw text and escape at render time.
   - Files: src/todo.ts

## 📁 File Details

### 📄 `src/todo.ts`

**Quality Score:** 8/100 | **Coverage:** ~0%

#### Issues (10)
  - Line 122: `critical` searchTodos interpolates the raw keyword into the SQL string with a template literal, so any caller can inject SQL (for example a keyword containing a quote followed by OR 1=1 or a UNION clause). The keyword is never validated or parameterized, and the same pattern is repeated in both LIKE clauses.
  - Line 133: `critical` searchTodosByStatus concatenates the parameter directly into the SQL string. The parameter is typed as string, not boolean, so SQL injection is possible through this function.
  - Line 144: `critical` getTodosByUser interpolates userId into the SQL string through a template literal, which is a SQL injection. It is also an authorization gap: the function returns any user's todos for any supplied userId, with no check that the caller owns that user ID.

  *...and 7 more*

#### Test Gaps (13)
  - `searchTodos(keyword)` (critical priority)
  - `searchTodosByStatus(completed)` (critical priority)

  *...and 11 more*

#### Refactoring Opportunities (7)
  - **rename**: The parameter is named completed and typed string, but it represents a boolean status filter. Rename the function and parameter, type it as boolean, and use the same parameterized pattern as the rest of the file. The injection risk is owned by the security review; this suggestion covers shape only.
  - **simplify**: Four functions repeat the same query-call-and-cast sequence. Extract a private helper that owns the query call and the cast, giving one place to add row mapping or validation.

  *...and 5 more*

---

*Generated at 2026-12-10T19:07:45Z • Duration: 120000ms*
