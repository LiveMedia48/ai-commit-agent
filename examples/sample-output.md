# Sample Outputs

## Example 1: New feature

**Diff:**
```diff
+ def login(username, password):
+     return authenticate(username, password)
```

**Agent output:**
```text
feat(auth): add login function
```

## Example 2: Bug fix

**Diff:**
```diff
- return users[0]
+ return users[0] if users else None
```

**Agent output:**
```text
fix(api): handle empty user list
```

## Example 3: Refactor

**Diff:**
```diff
- def a(x): return x+1
- def b(x): return x+2
+ def add(x, n): return x + n
```

**Agent output:**
```text
refactor(utils): merge add functions into one
```
