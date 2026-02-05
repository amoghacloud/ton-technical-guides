# Tolk Mastery: Advanced Cell Manipulation & Gas Optimization

Tolk is the next-generation low-level language for TON. While it looks cleaner than FunC, the underlying power remains in direct Cell manipulation. This guide covers advanced patterns for high-performance contracts.

## 1. Advanced Cell Pattern Matching
Tolk introduces cleaner syntax for deconstructing slices. Avoid sequential `load` calls to save gas.

```tolk
// High-performance loading
fun loadMyData(s: slice): (int, int, slice) {
    val (id, amount, payload) = (s.loadUint(32), s.loadCoins(), s.loadRef().beginParse());
    return (id, amount, payload);
}
```

## 2. Gas Optimization: The `inline` vs `method_id`
For internal helper functions, always use `inline`. Using `method_id` (get-methods) or standard function calls adds unnecessary JMP and stack overhead.

```tolk
// Use inline for internal logic
inline fun calculateFee(amount: int): int {
    return (amount * 25) / 10000; // 0.25%
}
```

## 3. Storage Optimization (The "Final Write" Pattern)
Writing to `set_data` is the most expensive operation in TVM.
*   **Bad:** Updating storage variables multiple times during execution.
*   **Good:** Loading storage into local variables, performing all logic, and calling `set_data` exactly once at the end.

```tolk
fun saveState(balance: int, owner: slice) {
    beginCell()
        .storeCoins(balance)
        .storeSlice(owner)
    .endCell()
    .set_data();
}
```

## 4. Mastery Tip: Bitwise Magic
Tolk allows direct bitwise operations which are significantly cheaper than arithmetic for power-of-two calculations.

```tolk
val isEven = (n & 1) == 0; // Much cheaper than n % 2
```

---
*Created by kutty nadi for the TON Community.*
