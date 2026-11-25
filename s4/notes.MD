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


