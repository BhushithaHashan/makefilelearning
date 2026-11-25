## What actually happens when you run `make` from scratch

Let's trace it step by step. You're in a folder with `hello.c`, `world.c`, and this Makefile:

```makefile
CC = gcc

hello: build/hello.o build/world.o
	$(CC) $^ -o hello

build/%.o: %.c | build
	$(CC) -c $< -o $@

build:
	mkdir -p build

clean:
	rm -rf build hello

.PHONY: clean
```

You type `make`. Here's the exact sequence:

---

### Step 1: Make reads the Makefile

It sees the default target is `hello` (first target). It says: "I need to make `hello`."

### Step 2: What does `hello` need?

```
hello: build/hello.o build/world.o
```

"I need `build/hello.o` and `build/world.o`."

### Step 3: How do I make `build/hello.o`?

Make looks for a rule. It finds the pattern rule:

```
build/%.o: %.c | build
```

So `build/hello.o` needs `hello.c` **and** `build` (the directory).

### Step 4: Does `build/` exist?

No. So make looks for a rule to make `build`:

```
build:
	mkdir -p build
```

It runs `mkdir -p build`. Now the folder exists.

### Step 5: Now compile

```
gcc -c hello.c -o build/hello.o
```

`$<` = `hello.c` (first dep), `$@` = `build/hello.o` (target).

### Step 6: Repeat for `build/world.o`

`build/` already exists (step 4 made it), so it skips the `mkdir`. Just compiles:

```
gcc -c world.c -o build/world.o
```

### Step 7: Link

Both `.o` files exist now. Make runs the `hello` recipe:

```
gcc build/hello.o build/world.o -o hello
```

`$^` = `build/hello.o build/world.o`.

---

## Why `| build` and not just `build`

If you wrote it without the `|`:

```
build/%.o: %.c build
```

Now `build` is a **normal** prerequisite. That means: if the `build/` directory is **newer** than `build/hello.o`, make will **recompile** `hello.o` even though `hello.c` didn't change.

Why would that happen? Because every time you run `mkdir -p build` or anything touches the directory, its timestamp updates. So you'd get constant unnecessary rebuilds.

With `| build` (order-only), make says: "Just make sure `build/` exists. Don't care about its timestamp."

---

## Why `clean` is `.PHONY` but `build` is not

**`.PHONY`** means "this is not a real file, always run it."

- `clean` — there's no file called `clean` in your folder. If you accidentally created one, make would say "it's up to date, nothing to do." `.PHONY` prevents that.
- `build` — there IS a real directory called `build`. Make can check its timestamp. If it exists, skip. If not, run `mkdir`. That's exactly what you want.

If you marked `build` as `.PHONY`, make would run `mkdir -p build` **every single time**, even if it already exists. Harmless but pointless.

---

## What if you just type `make build`?

It works. It just runs `mkdir -p build`. But you never *need* to do that. It's there as a dependency, not as a command for you.

Same with `make clean` — that one you DO run on purpose. `make build` you don't.



---
---
CC=gcc
SRC=$(wildcard src/*.c)
OBJ=$(wildcard obj/*.o)
hello:$(OBJ)
        $(CC) $^ -o $@
$(OBJ):$(SRC) | obj
        $(CC) -c $< -o $@
obj:
        mkdir -p obj
clean:
        rm -rf obj hello
.PHONY:clean
~                                                              
~
---



---

## Bug 1: `OBJ` is empty on a clean build

```
OBJ = $(wildcard obj/*.o)
```

`$(wildcard)` runs **when make reads the file**. If `obj/` doesn't exist yet, it finds zero `.o` files. So `OBJ` = nothing. Then `hello:` has no dependencies and make does nothing.

---

## Bug 2: `$(OBJ):$(SRC)` is a multi-target rule

```
$(OBJ): $(SRC)
```

This means: "to make **any** file in `$(OBJ)`, you need **all** files in `$(SRC)`."

So `obj/a.o` depends on `a.c` AND `b.c` AND `c.c`. And `$<` is only the **first** `.c` file. So every `.o` gets compiled from the same file.

---

## The fix: use `%`

```makefile
CC = gcc
SRC = $(wildcard src/*.c)
OBJ = $(patsubst src/%.c, obj/%.o, $(SRC))

hello: $(OBJ)
	$(CC) $^ -o $@

obj/%.o: src/%.c | obj
	$(CC) -c $< -o $@

obj:
	mkdir -p obj

clean:
	rm -rf obj hello

.PHONY: clean
```

**What changed:**

| Before (broken) | After (works) | Why |
|---|---|---|
| `OBJ = $(wildcard obj/*.o)` | `OBJ = $(patsubst src/%.c, obj/%.o, $(SRC))` | Derive `.o` names from `.c` names. Doesn't need `obj/` to exist. |
| `$(OBJ): $(SRC)` (multi-target) | `obj/%.o: src/%.c` (pattern rule) | Each `.o` depends on **its own** `.c`, not all of them. |

**`$(patsubst src/%.c, obj/%.o, $(SRC))`** reads as: "take every `src/THING.c` in `SRC`, replace `src/` with `obj/` and `.c` with `.o`." So `src/a.c src/b.c` → `obj/a.o obj/b.o`.

---

## Why `%` solves both bugs at once

- The pattern rule `obj/%.o: src/%.c` means each `.o` depends on **exactly one** `.c` (the matching one). No multi-target mess.
- Make only instantiates the rule when it **needs** that specific `.o`. So `obj/` doesn't need to pre-exist for the rule to be valid. The `| obj` handles creating the directory.

Your instinct was right — you just needed `%` instead of `$(wildcard)` for the object files.


---
## What `%` is

It's a **placeholder** in a pattern rule. It means "some text that matches on both sides."

```
build/%.o: %.c
```

Read it: "for any file where you can fill in `%` with the **same** text on both sides, the left depends on the right."

| `%` fills in with | Target | Dependency |
|---|---|---|
| `hello` | `build/hello.o` | `hello.c` |
| `world` | `build/world.o` | `world.c` |
| `network` | `build/network.o` | `network.c` |

One rule. Infinite file pairs.

---

## The rules

**1. The text before and after `%` must be the same on both sides.**

```
build/%.o: src/%.c
```

This works: `build/foo.o` → `src/foo.c`. The `build/` and `src/` parts are fixed, only the `%` part changes.

This does **not** work:

```
build/%.o: %.c
```

Wait, actually it does — the `%` just matches different text on each side. `build/hello.o` → `hello.c`. The fixed parts are `build/` + `.o` vs nothing + `.c`.

**2. There can only be one `%` per side.**

```
build/%.o: %.c    ✓
build/%.o: %.c %.c   ✗ (two % on the right)
```

**3. The text matched by `%` is available as `$*`.**

```
build/%.o: %.c
	@echo "making $*"
```

If make is building `build/hello.o`, `$*` = `hello`.

---

## What `%` is NOT

- It's not a glob (not like `*` in bash). It doesn't "find all files."
- It doesn't generate a list of files. Make uses it *on demand* — when it needs to make `build/hello.o`, it checks "does any pattern rule match?" and finds this one.
- It's not a variable. You can't write `$(%)`.

---

## The mental model

`%` is a **template**. You write one rule as a template, and make instantiates it for each specific file it needs to build.

```
build/%.o: %.c          ← template
```

When make needs `build/foo.o`:

```
build/foo.o: foo.c      ← instantiated
```

That's all it is.
---
---
Because `$(patsubst)` doesn't look at the filesystem. It just does **string replacement** on a list.

```makefile
SRC = $(wildcard src/*.c)
# SRC = src/a.c src/b.c        ← these files DO exist

OBJ = $(patsubst src/%.c, obj/%.o, $(SRC))
# OBJ = obj/a.o obj/b.o        ← these files DON'T exist yet, and that's fine
```

`$(patsubst)` just takes the text `src/a.c` and mechanically rewrites it to `obj/a.o`. It's like a find-and-replace. It never checks if `obj/a.o` exists on disk.

**`OBJ` is not "here are the `.o` files I found."** It's "here are the `.o` file **names** I want make to produce."

---

## Why `$(wildcard obj/*.o)` fails

`$(wildcard)` **does** look at the filesystem. It's like running `ls obj/*.o`. If `obj/` doesn't exist, `ls` finds nothing, so the result is empty.

| Function | Looks at filesystem? | If `obj/` doesn't exist |
|---|---|---|
| `$(wildcard obj/*.o)` | Yes | Returns empty (no files found) |
| `$(patsubst src/%.c, obj/%.o, $(SRC))` | No | Returns `obj/a.o obj/b.o` (just text) |

---

## So what does make do with `OBJ = obj/a.o obj/b.o` when those files don't exist?

It sees:

```
hello: obj/a.o obj/b.o
```

"I need `obj/a.o`. Does it exist? No. Can I make it? Check rules. Found `obj/%.o: src/%.c`. Yes. Do it."

The fact that `OBJ` lists names of files that don't exist yet is **the whole point**. You're telling make *what to make*, not *what already exists*.

---
Make never looks inside `obj/`. It doesn't scan the folder.

It works **backward from the target list**:

```
hello: obj/a.o obj/b.o
```

Make says: "I need `obj/a.o`." Then it checks its rules: "Can I make `obj/a.o`?" It tries to match `obj/a.o` against every rule's left side. It hits:

```
obj/%.o: src/%.c
```

"Does `obj/a.o` match `obj/%.o`?" Yes, with `%` = `a`. So the dependency is `src/a.c`. Does that exist? Yes. Run the recipe.

**`obj/` being empty is irrelevant.** Make isn't asking "what's in `obj/`?" It's asking "can I **make** `obj/a.o`?" The pattern rule tells it how. The folder being empty just means the file doesn't exist yet, so make *has* to build it.


