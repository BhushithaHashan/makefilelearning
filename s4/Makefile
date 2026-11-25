CC=gcc
SRC=$(wildcard src/*.c)
OBJ=$(patsubst src/%.c, obj/%.o, $(SRC))
hello:$(OBJ)
	$(CC) $^ -o $@
$(obj/%.o):$(src/%.c) | obj
	$(CC) -c $< -o $@
obj:
	mkdir -p obj
clean:
	rm -rf obj hello
.PHONY:clean
