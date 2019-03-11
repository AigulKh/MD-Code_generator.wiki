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
* rand seed;
* количество переменных;
* количество строк-выражений;
* количество аргументов в строке-выражении (от 2 до введённого значения);
* количество инструкций вывода;
* включить переопределение переменных (1 - да, 0 - нет);
* операторы, используемые в строке (например: + - *);

***

## Примеры генерируемых программ:

Запуск программы: 
```
java -jar generate.jar '1 42 1 1 2 1 1 +'
```

Сгенерированная программа:
```
#include <stdio.h>

int main() {
    unsigned int a = 10;
    a = a + a;
    printf("%i\n", a);
    return 0;
}
20
```

Запуск программы: 
```
java -jar generate.jar '1 0 3 5 3 1 0 + * - / | & << >>'
```

Сгенерированная программа:
```
#include <stdio.h>

int main() {
    unsigned int a = 0;
    unsigned int b = 8;
    unsigned int c;
    a = a & b;
    b = b << 7;
    c = a * 6;
    a = a | c;
    c = c & 8;
    printf("%i\n", c);
    return 0;
}
0
```


Запуск программы:
```
java -jar generate.jar '1 73 7 5 5 4 1 >> | & * - +'
```

Сгенерированная программа:
```
#include <stdio.h>

int main() {
    unsigned int a = 5;
    unsigned int b = 10;
    unsigned int c, d, e, f, g;
    a = a | a;
    g = 9 >> 10;
    printf("%i\n", a);
    b = 6 - (g + (a | b) & b) & g;
    f = 10 >> 10;
    printf("%i\n", a);
    a = 19 & g;
    printf("%i\n", g);
    return 0;
}
5
5
0
```