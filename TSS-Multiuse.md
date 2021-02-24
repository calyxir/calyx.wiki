### Multiple Uses

Hardware components distinguish between *instantiation* and *invocation*.
A hardware instance can be invoked multiple times.
How do we typecheck multiple, chained invocations of the same hardware component?

We use the following interface for `mult`:
```
component mult<G, @latency(L)>(@exact(G, G+L) go,
                               @within(G, G+1) left,
                               @within(G, G+1) right) -> (
                               @exact(G+L, G+L+1) done,
                               @exact(G+L, G+L+2) out)
```
Note that the `out` signal is live for **two** cycles after the execution of
the component.

Example (`mult` is a multiplier and `r` is a register):
```C
// Psuedosyntax for FSMs
f:
  true ? 0 -> 1
  mult.done ? 1 -> 2
  mult.done ? 2 -> 3;

// Invoked in state 1 & 2
mult.go = f.out == 1 ^ f.out == 2;

mult.left = f.out == 1 ^ f.out == 2 ? 10;

// First invocation uses value from register.
mult.right = f.out == 1 ? r.out;
// Second invocation uses value from *previous* invocation.
mult.right = f.out == 2 ? mult.out;
```

**Key Idea**: A read can be driven by *any* write. Check each read using
every drive available.

### Abstract Lifetimes

We do not know how long expressions like these stay true:
```
f.out == 1
```

In general, we'd like to abstract away the number of cycles for which this
expression is true and reason about it separately.

For each expression like this, we can define an *abstract lifetime* `f1 =
[f1.s, f1.e]` such that the expression becomes true at `f1.s` and false at
`f1.e`.

### Checking the Example

#### `mult.go = f.out == 1 ^ f.out == 2`

We define two instantiation constraints:
```
m0 = mult[G = f1.s]
m1 = mult[G = f2.s]
```
where `f1` and `f2` are the abstract lifetimes of `f.out == 1` and `f.out == 2`
respectively.

Next, we generate a constraint for the lifetime of the `go` signal:
```
[m0.G, m0.G + 1] ∪ [m1.G, m1.G + 1] = f1 ∪ f2
```
This states that the lifetime of the `go` signal derived from the two
invocations should be equal to the lifetime of the signals generated from the
two expressions.

#### `mult.left = f.out == 1 ^ f.out == 2 ? 10`

The challenge with generating the constraint for this expression is calculating
the lifetime of the RHS.
The reason for this complication is because the guarded expression (`10`) might
(and often does) have different lifetime from the guard expression (`f.out == 1
^ f.out == 2`).

Given the lifetimes of the guard and the expression:
```C
10 // {0, ∞}
f.out == 1 ^ f.out == 2 // f1 ∪ f2
```
the lifetime of the RHS is:
```
(f1 ∪ f2) ∩ {0, ∞}
```

In general, the lifetime of a guarded expression `g ? e` is `lifetime(g)
∩ lifetime(e)`.

Using the RHS constraint, we can calculate the constraint for the left port,
which needs to be driven for one cycle after the go signal is driven:
```
[m0.G, m0.G + 1] ∪ [m1.G, m1.G + 1] \subset f2 ∪ f3
```

#### `mult.right = ...`

For simplicity, we assume that there is a single assignment to each port.
This requirement can be eliminated by a pass that generates a ternary
expression from all the writes to a port.

```
mult.right = f.out == 1 ? r.out :
             f.out == 2 ? mult.out;
```

The challenging part of verifying this statement is the read from `mult.out`.
Given an arbitrary statement, it is not clear *which* `mult` invocation is
being used for the write.
Of course, the FSM assignment makes this fact clear but again, there is no
way to convey an ordering between the first invocation of the `mult` (`m0`)
and the second one (`m1`).

**Solution**: Generate constraints from *every* available invocation of
`mult.out`.

`mult.out` is available during:
```
L = [m0.G + m0.L, m0.G + m0.L + 1] ∪
    [m1.G + m1.L, m1.G + m1.L + 1]
```

Using the invocation constraints on `m0` and `m1`, we can derive:
```
L = [f1.e, f1.e + 1] ∪ [f2.e, f2.e + 1]
```

For the expression `f.out == 2 ? mult.out`, we get the lifetime:
`L ∩ f2`.

Finally, the lifetime for the complete RHS for `mult.right` is:
```
({0, ∞} ∩ f1) ∪ (L ∩ f2)
```

#### FSM Constraints

The final set of constraints are generated from the FSM definition itself:
```
f:
  true ? 0 -> 1
  mult.done ? 1 -> 2
  mult.done ? 2 -> 3;
```

To analyze these, we can rewrite them as guarded assignments:
```
f.in = f.out == 0 ? 1;
f.in = f.out == 1 & mult.done ? 2;
f.in = f.out == 2 & mult.done ? 3;
```

The analysis for most of these expressions is the same. We'll focus on this
one:
```
f.in = f.out == 1 & mult.done ? 2;
```

To calculate the lifetime of the guard, we use the fact that the guard is
true only when all the conjuncts are also true.
Therefore, the lifetime of the guard is:
```
G = f1 ∩ ([m0.G + m0.L, m0.G + m0.L + 1] ∪ [m1.G + m1.L, m1.G + m1.L + 1])
  = [f1.s, f1.e] ∩ ([f1.e, f1.e + 1] ∪ [f2.e, f2.e + 1])
  = [f1.e, f1.e]
```

We seem to have caught a subtle bug in the go/done protocol.
When using the latency-insensitive interface, if the go signal has to
necessarily be kept alive for one signal—there is no way for a parent to switch
off the `go` signal in the same cycle when the `done` signal becomes high.
More information in [this issue][go-done-issue].

For now, we can fix this by updating the interface to be:
```
component mult<G, @latency(L)>(@exact(G, G+L+1) go,
                               @within(G, G+1) left,
                               @within(G, G+1) right) -> (
                               @exact(G+L, G+L+1) done,
                               @exact(G+L, G+L+2) out)
```

Given this new interface, we have a new equalities: `f1.e = m0.G + m0.L + 1`
and `f2.e = m1.G + m1.L + 1`.
We can simplify the lifetime `G` to be:
```
G = f1 ∩ ([m0.G + m0.L, m0.G + m0.L + 1] ∪ [m1.G + m1.L, m1.G + m1.L + 1])
  = [f1.s, f1.e] ∩ ([f1.e - 1, f1.e] ∪ [f2.e - 1, f2.e])
  = [f1.e - 1, f1.e]
```

[go-done-issue]: https://github.com/cucapra/calyx/issues/405
