### Установка:
https://www.digitalocean.com/community/tutorials/java-ubuntu-apt-get-ru

https://kotlinlang.org/docs/tutorials/command-line.html

***

### Запуск:
Для запуска через командную строку введите (находясь в src):
```
kotlinc generate.kt -include-runtime -d generate.jar
java -jar generate.jar
```
Сгенерированная программа выводится в терминал, так же сохраняется в директории src (например func_2018-11-01_02:57:48.c).

***

### Входные параметры: 
* порядковый номер задания (пока что 1);

Для первого задания:
* количество переменных;
* количество строк-выражений;
* количество аргументов в строке-выражении (от 2 до введённого значения);
* количество инструкций вывода;
* включить переопределение переменных (1 - да, 0 - нет);
* операторы, используемые в строке;
* для завершения ввода данных введите точку;

***

### Примеры генерируемых программ:

![](https://pp.userapi.com/c850132/v850132782/6f29d/VRJ49qTEUHY.jpg)

Входные данные: 
```
task number: 1
number of variable: 4
number of lines: 10
number of operations: 5
number of output instructions: 4
enable variable override: 1
math operation: <<
math operation: >>
math operation: *
math operation: -
math operation: +
math operation: &
math operation: |
math operation: .
```

Сгенерированная программа:
```
#include <stdio.h>

int main() {
    unsigned int a = 5;
    unsigned int b, c, d;
    d = 5 * (a - (a - a)) - a;
    c = a >> 18 >> d;
    d = a << (10 * 4 | 2);
    printf("%i\n", d);
    b = 6 * 10;
    d = c << 13 >> b;
    b = a + (d << (d << 3) << 14) * a;
    printf("%i\n", a);
    b = 19 & (8 * (3 & c) | 15) & c;
    a = a * (18 << (a & 14));
    c = b & (a + (12 * b) | 13) + 18;
    printf("%i\n", c);
    b = d | 18;
    printf("%i\n", d);
    return 0;
}
```

Входные данные: 
```
task number: 1
number of variable: 4
number of lines: 7
number of operations: 6
number of output instructions: 1
enable variable override: 0
math operation: <<
math operation: >>
math operation: *
math operation: -
math operation: +
math operation: &
math operation: |
math operation: .
```

Сгенерированная программа:
```
int main() {
    unsigned int a = 2;
    unsigned int b = 17;
    unsigned int c = 5;
    unsigned int d;
    c = c * a;
    c = c >> (17 * (b << (8 - a)) & 5);
    c = c & (6 | (3 * b) - c);
    d = 5 - (a * (2 | 9) | 13);
    b = b | 15;
    a = a | c & (d & 15);
    d = d + 16;
    printf("%i\n", b);
    return 0;
}
```


Входные данные:
```
task number: 1
number of variable: 1
number of lines: 10
number of operations: 5
number of output instructions: 4
enable variable override: 1
math operation: <<
math operation: >>
math operation: *
math operation: -
math operation: +
math operation: &
math operation: |
math operation: .
```

Сгенерированная программа:
```
#include <stdio.h>

int main() {
    unsigned int a = 7;
    a = 14 << (a >> (15 * a) - 5);
    a = 2 >> a;
    a = 9 | (11 & (17 >> a) + a) & 13;
    printf("%i\n", a);
    a = a + a + a;
    a = 18 - 10;
    a = 8 * (a & 14 + a) + a;
    printf("%i\n", a);
    a = 17 << (12 << (a << a) * a);
    a = a | (14 + (a + 12) - 12) & a;
    a = a >> 15 >> 2;
    printf("%i\n", a);
    a = a >> (9 >> (a * a) | a) | 15;
    printf("%i\n", a);
    return 0;
}
```