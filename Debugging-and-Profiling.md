Profiling:

```
./build.sh -pg
now run YAN, and after it's done:
gprof YAN gmon.out > analysis.txt
```

Debugging:

```
./build.sh
gdb
file YAN
run args
```
if for some reason there is a segfault, type the following to print the stacktrace:
```
backtracke
```