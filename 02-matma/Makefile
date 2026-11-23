CC = clang
CFLAGS = -Wall -Wextra -std=c11 -g
TARGET = my-program

all: $(TARGET)

# Tutaj zmieniliśmy main.c na program.c
$(TARGET): program.c
	$(CC) $(CFLAGS) program.c -o $(TARGET)

clean:
	rm -f $(TARGET) compile_commands.json

