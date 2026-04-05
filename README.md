# F# SRTP Cheatsheet

## What Are SRTPs

**Statically Resolved Type Parameters.** Resolved at compile time during `inline` expansion. They disappear from the output IL — the CLR never sees them.

- Normal generics `'a` → resolved at JIT time, visible via reflection
- SRTPs `^a` → resolved at compile time, erased from output  
- Since F# 7, `'a` syntax works for both (no need for `^a`)
- **Require `inline`** on the function

---

## Basic: Generic Math

Without `inline`, locked to `int`:

```fsharp
let add x y z = x + y + z       // val add: int -> int -> int -> int
add 1.0 2.0 3.0                 // ERROR
```

With `inline`, works on any type with `(+)`:

```fsharp
let inline add x y z = x + y + z
add 1 2 3         // 6 (int)
add 1.0 2.0 3.0   // 6.0 (float)
add 1m 2m 3m      // 6m (decimal)
```

---

## Explicit Member Constraints

Require a specific static member on the type:

```fsharp
let inline (|TryParse|_|)<'a when 'a: (static member TryParse: string * 'a byref -> bool)> s =
    let mutable result = Unchecked.defaultof<'a>
    if 'a.TryParse(s, &result) then Some result
    else None

match "42" with
| TryParse (i: int)   -> $"integer {i}"    // works
| TryParse (f: float) -> $"float {f}"      // works
| _                    -> "not a number"
```

Works with any .NET type that has `TryParse` — no interface needed.

---

## The Witness Pattern: `(^a or Witness)`

**Problem:** You want a generic function that works on types you don't own (int, string, list).  
**Solution:** Put overloads in a separate "witness" type. The compiler searches both the type AND the witness.

```fsharp
type JsonWitness =
    static member ToJson(x: int) = string x
    static member ToJson(x: float) = string x
    static member ToJson(x: string) = $"\"{x}\""

let inline toJson<'a when (^a or JsonWitness): (static member ToJson: 'a -> string)> (x: 'a) =
    ((^a or JsonWitness): (static member ToJson: 'a -> string) x)

toJson 42        // "42"       → resolved from JsonWitness
toJson "hello"   // "\"hello\""  → resolved from JsonWitness
```

Your own types opt in by defining the same static member directly:

```fsharp
type Order = { Symbol: string; Qty: int }
    with static member ToJson(o: Order) = $"""{{ "symbol": {toJson o.Symbol} }}"""

toJson { Symbol = "AAPL"; Qty = 100 }  // resolved from Order itself
```

### How Resolution Works

1. Compiler sees `toJson 42`, knows `^a` is `int`
2. Looks for `ToJson: int -> string` on `int` → not found
3. Looks for `ToJson: int -> string` on `JsonWitness` → found
4. Inlines the body. Output IL is just the concrete call. Zero overhead.

For `toJson myOrder`:
1. Looks on `Order` → found. Uses it directly. Never checks `JsonWitness`.

---

## Two Invocation Syntaxes

**Short form** — only when constraint is on a single type:

```fsharp
'a.MethodName(x)
```

**Verbose form** — required when using `or`:

```fsharp
((^a or Witness): (static member MethodName: 'a -> 'b) x)
```

---

## Constraint Grouping (F# 7+)

**Problem:** When multiple functions share the same SRTP constraints, you copy-paste the same `when` clause everywhere:

```fsharp
let inline empty<'a when (^a or Monoid): (static member Empty: 'a -> 'a) 
                     and (^a or Monoid): (static member Append: 'a * 'a -> 'a)> = ...

let inline append<'a when (^a or Monoid): (static member Empty: 'a -> 'a) 
                      and (^a or Monoid): (static member Append: 'a * 'a -> 'a)> x y = ...

let inline concat<'a when (^a or Monoid): (static member Empty: 'a -> 'a) 
                      and (^a or Monoid): (static member Append: 'a * 'a -> 'a)> 
    (xs: 'a seq) = Seq.fold append empty xs

// Same two constraints repeated three times. Ten functions = a mess.
```

**Solution:** Name the constraint bundle as a type alias:

```fsharp
type Monoid<'a when (^a or Monoid): (static member Empty: 'a -> 'a) 
                and (^a or Monoid): (static member Append: 'a * 'a -> 'a)> = 'a

// Now every function just references the alias:
let inline empty<'a when Monoid<'a>> = ...
let inline append<'a when Monoid<'a>> x y = ...
let inline concat<'a when Monoid<'a>> (xs: 'a seq) = Seq.fold append empty xs
```

The `= 'a` on the right side means this alias resolves to the type itself — it's not wrapping anything, just naming the constraints. Especially useful in signature files (.fsi) where you must write constraints explicitly.

---

## Multi-Parameter Constraints

The witness can relate two type parameters — input and output types:

```fsharp
type OfList =
    static member OfList(xs: 'a list, _: Set<'a>) = Set xs
    static member OfList(xs: 'a list, _: 'a seq) = seq xs
    static member OfList(xs: char list, _: string) = System.String.Join("", xs)

type OfList<'a, 'b when ('b or OfList): (static member OfList: 'a list * 'b -> 'b)> = 'b

let inline ofList<'a, 'b when OfList<'a, 'b>> xs =
    ((^b or OfList): (static member OfList: 'a list * 'b -> 'b) (xs, Unchecked.defaultof<_>))

let s: Set<int> = ofList [1; 2; 3]     // Set
let q: int seq  = ofList [1; 2; 3]     // seq
let t: string   = ofList ['h';'i']     // "hi"
```

The type annotation at the call site determines which overload is selected.

---

## The Nothing Hack (Compiler Quirk)

When the witness has both a non-generic overload and a generic one, the compiler may pick only the non-generic one and ignore the rest.

**Problem:**

```fsharp
type Monoid =
    static member Empty(_: string) : string = ""       // non-generic
    static member Empty(_: 'a list) : 'a list = []     // generic — IGNORED by compiler
```

**Fix:** Add a dummy overload for a type that's never used:

```fsharp
type Nothing = class end

type Monoid =
    static member Empty(_: Nothing) : Nothing = Unchecked.defaultof<_>  // forces compiler to consider all overloads
    static member Empty(_: string) : string = ""
    static member Empty(_: 'a list) : 'a list = []
```

---

## `or` Only Supports Two Types

You **cannot** chain: `(^a or ^b or ^c)` does not work.

You **don't need to.** Put all overloads in one witness type:

```fsharp
type Witness =
    static member Op(x: int) = ...
    static member Op(x: float) = ...
    static member Op(x: string) = ...
    // as many as needed
```

Constraint is always just `(^a or Witness)`.

---

## Passing Generic Functions as Values

**Core limitation:** You cannot pass an inline/SRTP function as a first-class value. The moment it's passed as a parameter, F# locks it to one concrete type.

```fsharp
let y f =
    let a = f 1      // f is now locked to int -> 'a
    let b = f 2L     // ERROR: expected int, got int64
    (a, b)
```

### Three workarounds:

### 1. Interface (runtime dispatch)

```fsharp
type Wrapper =
    abstract member f<'a> : 'a -> 'a

let y (w: Wrapper) =
    let a = w.f 1
    let b = w.f 2L
    (a, b)

// Usage:
y { new Wrapper with member __.f x = x }
```

Works across assemblies, C# compatible, but runtime indirection.

### 2. Invokable Pattern (compile-time, zero overhead)

Encode the "function" as a DU case with a static operator. Make the consuming function `inline`:

```fsharp
let inline y f =
    let a = f $ 1
    let b = f $ 2L
    (a, b)

type Double = Double with static member inline ($) (Double, x) = x + x
type Triple = Triple with static member inline ($) (Triple, x) = x + x + x
type ToList = ToList with static member        ($) (ToList, x) = [x]

let res1 = y Double   // (2, 4L)
let res2 = y Triple   // (3, 6L)
let res3 = y ToList   // ([1], [2L])
```

Each "invokable" is a type with a static operator. SRTP resolves the right overload at each call site. **No runtime cost.**

### With parameters:

```fsharp
type Print<'a> = Print of 'a with
    static member inline ($) (Print printer, x) = printer (string x)

let stdout (x: string) = System.Console.WriteLine x
let stderr (x: string) = System.Console.Error.WriteLine x

let res4 = y (Print stdout)
let res5 = y (Print stderr)
```

### 3. Interface on a class (simple OO approach)

```fsharp
type Function() =
    member x.DoF<'a> (v: 'a) = v

let y (f: Function) =
    let a = f.DoF 1
    let b = f.DoF 2L
    (a, b)
```

Works but you can't swap implementations — defeats the purpose of passing it as an argument.

### Key rule

You **cannot** wrap an inline function back into a first-class value:

```fsharp
let mkWrapper f =
    // FAILS: f is locked to one type here
    { new Wrapper with member __.f x = f x }
```

Interfaces must go all the way down. You can't bridge between the SRTP world and the first-class function world.

---

## Pitfalls

### No C# Interop

SRTP functions emit a stub that throws `NotSupportedException` at runtime:

```csharp
// From C#:
MyModule.toJson(42);  // throws NotSupportedException
```

Only the F# compiler knows how to resolve the constraints. The IL method is a dead stub.

### Code Bloat

Every call site with different types generates its own specialised code — like C++ templates. Heavy SRTP use inflates binary size.

### Error Messages

SRTP constraint errors are notoriously unreadable. The more constraints you stack, the worse the messages get.

### Can't Pass Inline Functions as Values

An inline function stops being generic the moment you pass it as a parameter to a non-inline function. See "Passing Generic Functions as Values" above for workarounds.

---

## When to Use

| Scenario | Use SRTP? |
|----------|-----------|
| Generic math across numeric types | Yes (or use .NET 7+ `INumber<T>`) |
| Duck typing on existing .NET types (TryParse, ToString, etc.) | Yes |
| Library code needing maximum genericity | Yes |
| Passing generic "strategy" functions | Use Invokable pattern or interface |
| Application business logic | Probably not — interfaces are clearer |
| Code that C# must call | No — use interfaces |
