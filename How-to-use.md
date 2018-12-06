## Установка
https://www.digitalocean.com/community/tutorials/java-ubuntu-apt-get-ru

https://kotlinlang.org/docs/tutorials/command-line.html

***

## Запуск
### Запуск bash скрипта:
Для запуска через командную строку введите (находясь в Code_generate):
> ./run.sh

Сгенерированная программа выводится в терминал, так же сохраняется в директории Code_generate (func.c), затем запускается, в терминале выводятся результаты работы программы.

Входные данные можно менять в run.sh в 3 строке (java -jar generate.jar '_<параметры программы>_')

### Запуск kotlin приложения:
Для запуска через командную строку введите (находясь в Code_generate):
```
kotlinc src/generate.kt -include-runtime -d generate.jar
java -jar generate.jar '_<параметры программы>_'
```
Сгенерированная программа выводится в терминал, так же сохраняется в директории Code_generate (func.c).

***

### Входные параметры: 
* порядковый номер задания (пока что 1);

Для первого задания:
* количество переменных;
* количество строк-выражений;
* количество аргументов в строке-выражении (от 2 до введённого значения);
* количество инструкций вывода;
* включить переопределение переменных (1 - да, 0 - нет);
* операторы, используемые в строке (например: + - *);

***

## Примеры генерируемых программ:

![](https://pp.userapi.com/c849336/v849336568/cc713/MG1Tp9KRX64.jpg)

![](https://pp.userapi.com/c844417/v844417038/14c9fb/vteKyNWknbQ.jpg)

Запуск программы: 
```
java -jar generate.jar '1 4 10 5 4 1 << >> | & * - +'
```

Сгенерированная программа:
```
#include <stdio.h>

int main() {
    unsigned int a = 18;
    unsigned int b = 4;
    unsigned int c = 11;
    unsigned int d;
    c = b * (b - c + 15) - c;
    d = 12 & (2 << c * b) >> a;
    a = 8 << b;
    printf("%i\n", a);
    d = 2 >> 5;
    b = 19 * (d - (d << c)) << 2;
    c = a + 1 & 15;
    printf("%i\n", a);
    a = a * 2;
    d = 2 - (3 - a * 3) - b;
    a = c | (8 >> (11 & c) - c) | d;
    printf("%i\n", d);
    a = c - d;
    printf("%i\n", d);
    return 0;
}
```

Запуск программы: 
```
java -jar generate.jar '1 4 7 6 1 0 << >> | & * - +'
```

Сгенерированная программа:
```
#include <stdio.h>

int main() {
    unsigned int a = 14;
    unsigned int b = 7;
    unsigned int c, d;
    c = b << 19;
    d = 8 & 10;
    d = d + 10;
    b = b + (c * (6 + a) + 12) + c;
    c = c + (4 << b);
    c = c | (5 << (c + (c + b)));
    c = c - (2 - d);
    printf("%i\n", a);
    return 0;
}
```


Запуск программы:
```
java -jar generate.jar '1 1 10 5 4 1 << >> | & * - +'
```

Сгенерированная программа:
```
#include <stdio.h>

int main() {
    unsigned int a = 13;
    a = 2 + 8;
    a = 18 >> (9 & (a & 5)) - 2;
    a = a & a * a;
    printf("%i\n", a);
    a = a & 4;
    a = a >> 11;
    a = a << 8 | a;
    printf("%i\n", a);
    a = 2 | 5 | 13;
    a = 8 * 10;
    a = a - a;
    printf("%i\n", a);
    a = a + (a | (5 + 4) * 9) | a;
    printf("%i\n", a);
    return 0;
}
```