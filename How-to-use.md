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
java -jar generate.jar '<параметры программы>'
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

![](https://pp.userapi.com/c845123/v845123773/17230e/vvhpV6UkJ4E.jpg)

![](https://pp.userapi.com/c845417/v845417773/176fb2/QL-bMILQGD4.jpg)

Запуск программы: 
```
java -jar generate.jar '1 4 10 5 4 1 << >> | & * - +'
```

Сгенерированная программа:
```
#include <stdio.h>

int main() {
    unsigned int a = 18;
    unsigned int b, c, d;
    d = a << 17;
    d = a >> 8;
    b = d << 2;
    printf("%i\n", b);
    c = 11 * (19 - a);
    d = 9 + a >> 1;
    a = d >> 15;
    printf("%i\n", a);
    a = 12 << 12;
    c = a & (10 & (4 - d) - b);
    d = 11 + (b | (c & b) | a);
    printf("%i\n", d);
    a = 4 | (2 >> 3) >> 16;
    printf("%i\n", b);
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
    unsigned int a = 4;
    unsigned int b, c, d;
    b = a >> 13;
    d = 2 >> 9;
    b = b + (b << 4);
    a = a + a;
    a = a * b << 1;
    d = d & 14 << 2;
    a = a - a & (2 | d) - 3;
    printf("%i\n", b);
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
    a = 7 + a;
    a = 13 * (a >> 3) << 9;
    a = 4 << 6;
    printf("%i\n", a);
    a = a + 11;
    a = a & (16 * (a - a)) - a;
    a = a - 8;
    printf("%i\n", a);
    a = a + (19 + (a << 4) + a);
    a = a - 1 & 7;
    a = 8 << 19;
    printf("%i\n", a);
    a = a | a;
    printf("%i\n", a);
    return 0;
}
```