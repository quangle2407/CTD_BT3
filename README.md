# B3: Parser – Tuần 3

## Nội dung

Xây dựng **parser** cho ngôn ngữ **KPL**, sử dụng scanner và Makefile có sẵn.

## Cấu trúc chính

```
B3/
├── parser.c/h, scanner.c/h
├── token.c/h, error.c/h
├── reader.c/h, main.c
├── test/
├── Makefile
└── run_tests.ps1
```

## Build

```powershell
cd .\B3
make
```

Nếu không có `make`:

```powershell
gcc -c reader.c -o reader.o
gcc -c token.c -o token.o
gcc -c scanner.c -o scanner.o
gcc -c parser.c -o parser.o
gcc -c error.c -o error.o
gcc -c main.c -o main.o
gcc reader.o token.o scanner.o parser.o error.o main.o -o parser.exe
```

## Run

```powershell
.\parser.exe .\test\example1.kpl
```

Chạy test:

```powershell
.\run_tests.ps1
```

## Ghi chú

* `make clean` trước khi build lại khi cần.
* Có thể thêm test mới trong thư mục `test/`.
