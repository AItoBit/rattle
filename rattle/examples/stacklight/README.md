# Stacklight

This example pairs a stack compiler proved correct in AnTT with a Rattle frontend that reads a single line of infix arithmetic. It gives a smaller target machine than [exprc](../exprc/README.md). Every value is a natural number. The variable `x` gets its value at run time.

## Run the compiler

From the repository root with the [Rattle toolchain](../../README.md) built, run

```sh
(cd rattle && bazel build //examples/stacklight:stacklightc)
cd rattle/examples/stacklight
export STACKLIGHTC="$PWD/../../bazel-bin/examples/stacklight/stacklightc"
"$STACKLIGHTC" < examples/polynomial.sl
```

The example is `(x + 2) * (x - 3)`. The emitted instructions compute the two factors, then multiply them.

```text
LOAD
PUSH 2
ADD
LOAD
PUSH 3
SUB
MUL
```

The frontend accepts nonnegative decimal integers, `x`, parentheses and the three binary operators `+`, `-` and `*`. Multiplication takes priority and the operators associate left. Subtraction stops at zero. The expression evaluates to 36 at `x = 7` and 0 at `x = 2`.

## Check the theorem

From the repository root, build AnTT with the Rust toolchain pinned in `antt`. The theorem can be checked independently of the frontend.

```sh
(cd antt && cargo build --locked -p antt --jobs 2)
export ANTT="$PWD/antt/target/debug/antt"
cd rattle/examples/stacklight
(cd formal && "$ANTT" check --no-cache src)
```

The executable definitions and proofs are in [Lib.antt](formal/src/Lib.antt). For any expression `e`, initial stack `s`, input `x` and remaining code `k`, the compiler satisfies

```text
run (emit e k) x s ≡ run k x (eval e x ∷ s)
```

In a binary expression the left subtree executes before the right subtree. Its result stays below the right operand until the binary instruction runs. Quantifying over the stack and remaining code makes the induction hypotheses apply to both subtrees. Setting the stack and continuation to empty proves that the program leaves exactly the source value and never underflows.

## Check the emitted instructions

With Node.js 24 and the two variables set above, run these commands from this example's directory.

```sh
"$STACKLIGHTC" < examples/polynomial.sl | node stacklight.mjs verify "$(cat examples/polynomial.sl)" -
node stacklight.mjs exec examples/polynomial.slb 7
node --test test/*.test.mjs
```

The optional driver independently parses the source and decodes the Rattle output. It submits both terms to AnTT. The proof `certified source program refl` checks only if the instruction list agrees by computation with the verified compiler. Each accepted certificate covers all inputs. One test changes a single opcode and requires rejection.

The theorem starts at the expression tree. The Rattle parser, the JavaScript reader and execution engine, and the conversion from text to AnTT terms are outside the theorem. The project enables AnTT's native natural numbers and adds no axioms.
