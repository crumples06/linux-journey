# DSA: Bit Manipulation

Source: week 23.

- Decimal to binary: divide by 2 repeatedly, read remainders bottom to top.
- `a >> 1`: shift right, like floor division by 2 (sign is preserved for negatives in Python).
- `a << 1`: shift left, like multiplying by 2.
- XOR: `x ^ x = 0`, `x ^ 0 = x`, order doesn't matter.

| Problem | Trick |
|---|---|
| Single element among pairs | XOR everything |
| Missing number in `[0, n]` | XOR all indices `0..n` with all values |
| Count 1 bits for every `i` | `ans[i] = ans[i >> 1] + (i & 1)` |
| Power of two | `n > 0 and n & (n - 1) == 0` |

Signal for XOR: two collections that are identical except for one missing or extra item.
