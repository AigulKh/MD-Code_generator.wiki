### Установка:
https://www.digitalocean.com/community/tutorials/java-ubuntu-apt-get-ru
https://kotlinlang.org/docs/tutorials/command-line.html

### Запуск:
Для запуска через командную строку введите (находясь в src):
```
kotlinc generate.kt -include-runtime -d generate.jar
java -jar generate.jar
```
Сгенерированная программа выводится в терминал, так же сохраняется в директории src (например func_2018-11-01_02:57:48.c).


### Входные параметры: 
* порядковый номер задания (пока что 1);

Для первого задания:
* количество переменных;
* количество строк-выражений;
* количество аргументов в строке-выражении (от 2 до введённого значения);
* операторы, используемые в строке;
* для завершения ввода данных введите точку;



### Примеры генерируемых программ:

![](https://pp.userapi.com/c830508/v830508683/1ccac7/eEFu7iQPlxY.jpg)

![](https://pp.userapi.com/c850628/v850628179/36540/lG2RNp9jPvs.jpg)

Входные данные: 
```
task number: 1
number of arguments: 4
number of lines: 5
number of operations: 4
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
    unsigned int a = 3;
    unsigned int b = 18;
    unsigned int c, d;
    d = b & (a * a);
    d = b & 12 - 11;
    b = a * (b << 16);
    d = b + d;
    b = b >> a & d;
    return 0;
}
```

Входные данные: 
```
task number: 1
number of arguments: 4
number of lines: 7
number of operations: 6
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
    unsigned int a = 1;
    unsigned int b, c, d;
    a = a | 14;
    c = 7 & (a * a);
    a = c + 9 * 16 | 10;
    b = 4 - (a - 12 & (c * c));
    a = b + c << 3;
    b = a * b;
    d = 14 >> (b & (9 | 5) | a);
    return 0;
}
```