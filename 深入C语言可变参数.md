深入C语言可变参`va_arg`,`va_list`,`va_start`,`va_end`。

## 一、什么是可变参数
在C语言编程中有时会遇到一些参数个数可变的函数，例如`printf()`,`scanf()`函数，其函数原型为：
```c
int printf(const char* format,…)
int scanf(const char *format,…)
```
它除了有一个参数`format`固定以外，后面跟着的参数的个数和类型是可变的(用三个点“…”做参数占位符)

## 二、简单的可变参数例子

```c
#include <stdio.h>
#include <stdarg.h>
void print_args(int count, ...);

int main(int argc, char* argv[]) {
    print_args(5,1,2,3,4,5);
    return 0; 
}

void print_args(int count, ...) {
    int i, value;
    va_list arg_ptr;
    va_start(arg_ptr, count);
    for(i=0; i<count; i++) {
        value = va_arg(arg_ptr,int);
        printf("position %d = %d\n", i+1, value);
    }
    va_end(arg_ptr);
}
```
## 三、对va_arg,va_list,va_start,va_end剖析

<img width="798" alt="CE4297D9-87DA-42A0-82EE-3D2A2328F36E" src="https://user-images.githubusercontent.com/9129983/199187342-ddb7e74c-5321-464e-8ffa-44875a9e5816.png">

