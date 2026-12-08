# Primitive Recursive Functions

Implementation of basic **primitive recursive functions** in C, built only from the successor function, composition and recursion — the way they are defined in Theory of Computation.

## Functions

| Function | Definition |
|---|---|
| `sucessora(n)` | successor: *n + 1* |
| `ant(x)` | predecessor (0 stays 0) |
| `soma(x, y)` | addition by repeated successor |
| `subt(x, y)` | truncated subtraction by repeated predecessor |
| `mult(x, y)` | multiplication by repeated addition |
| `elevado(x, y)` | exponentiation by repeated multiplication |
| `fatorial(x)` | factorial |
| `sg(x)` / `cosg(x)` | sign and co-sign |
| `par(x)` / `impar(x)` | even / odd test |
| `difAbs(x, y)` | absolute difference |
| `maiorQue(x, y)` | 1 if *x > y*, otherwise 0 |

## Running

```bash
gcc primitive_recursive_functions.c -o prf
./prf
```

Edit `main()` to call the functions you want to test.

---
Theory of Computation coursework, Computer Science (IFSULDEMINAS).
