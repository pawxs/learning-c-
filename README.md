# C

Learning C on OpenBSD, one exercise per directory.

- Build: `make hello` in the exercise's directory (or `make` where there is a
  Makefile), run: `./hello`.
- nvim shows errors and warnings as you type: clangd reads `compile_flags.txt`
  (C99, `-Wall -Wextra -pedantic`).
- Built programs are not committed (`.gitignore`).
