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
