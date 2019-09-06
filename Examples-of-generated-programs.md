Настройка генерации производится посредством входных параметров.

**Для задания 1:**
* порядковый номер задания (1);
* rand seed;
* количество переменных;
* количество строк-выражений;
* количество аргументов в строке-выражении (от 2 до введённого значения);
* количество инструкций вывода;
* включить переопределение переменных (1 - да, 0 - нет);
* операторы, используемые в строке (<< >> | & * +); 

**Важно!**

_Использование операторов деления (/ %) может привести к ошибке деления на ноль;_

_Использование оператора минус (-) может привести к неоднозначному вычислению значений переменных;_

***

**Поразрядные (побитовые) (+ арифметические) операции**

**&**  - побитовое И

**|**  - побитовое ИЛИ

**^**  - побитовое исключающее ИЛИ

**<<** - побитовый сдвиг влево

**>>** - побитовый сдвиг вправо

**~**  - дополнение (унарная операция)

Пример:

![](https://pp.userapi.com/c850224/v850224478/14fc4f/p9I5mfvm3n0.jpg)

Запуск программы: 
```
java -jar generator.jar '1 19 1 4 3 2 1 << >> | & * +'
```

Сгенерированная программа:

![](https://pp.userapi.com/c849328/v849328851/19bc28/NimaijwK4uU.jpg)

***

**Для заданий 2, 4, 5, 6:**
* порядковый номер задания (2, 4, 5, 6);
* rand seed;
* количество переменных;
* количество аргументов при инициализации переменных (от 1 до введённого значения);
* количество if/while/dowhile/for = инструкций вывода;
* уровень вложенности if/while/dowhile/for;
* правая граница for (ДЛЯ ЗАДАНИЯ 6);

***

**Условный оператор**

**if** (_<выражение>_) _<оператор 1>_ [**else** _<оператор 2>_]

Пример:

![](https://pp.userapi.com/c850224/v850224478/14fc5d/mZhJ3_IlsCo.jpg)

Запуск программы: 
```
java -jar generator.jar '2 2 4 4 5 3' #if
```

или

```
/get_source?task=2&rand_seed=2&variables_num=4&arguments_num=4&printf_num=5&nesting_level=3
```

Сгенерированная программа:

![](https://pp.userapi.com/c850332/v850332135/1a0fbb/8i-Otc5vxg0.jpg)

Результат работы программы:

```
[else - 2]
[if - 4]
```

***

**Оператор множественного выбора**

**switch (**_<выражение>_**) {** 

**case** _<константное выражение 1>_**:** _<операторы 1>_

...

**case** _<константное выражение N>_**:** _<операторы N>_

[**default:** _<операторы>_]

**}** 

Запуск программы:

```
java -jar generator.jar '3 0 7 2 3 5 5'
```

или

```
/get_source?task=3&rand_seed=0&variables_num=7&arguments_num=2&switch_num=3&case_num=5&nesting_level=5
```

Сгенерированная программа:

```
#include <stdbool.h>
#include <stdio.h>

int main() {
  bool a = true || true;
  int b = 1.5;
  int c = 2.6;
  float d = 6.6 * 1;
  float e = b / d;
  float f = b;
  float g = 5;
  switch (b) {
  case 0:
    printf("[switch - 1]\n");
    break;
  default:
    switch (b) {
    case 1:
      printf("[switch - 2]\n");
      break;
    default:
      switch (b) {
      case 6:
        printf("[switch - 3]\n");
        break;
      default:
        printf("[switch - 4]\n");
        break;
      }
      printf("[switch - 5]\n");
      break;
    }
    printf("[switch - 6]\n");
    break;
  }
  return 0;
}
```

Результат выполнения программы:

```
[switch - 2]
[switch - 6]
```

Запуск программы:

```
java -jar generator.jar '3 7 8 7 1 7 6'
```

или

```
/get_source?task=3&rand_seed=7&variables_num=8&arguments_num=7&switch_num=1&case_num=7&nesting_level=6
```

Сгенерированная программа:

![](https://sun9-24.userapi.com/c858216/v858216624/69775/H1531K84D5M.jpg)

Результат выполнения программы:

```
[switch - 3]
```

***

**Цикл с предусловием**

**while (**_<выражение>_**)** _<оператор>_

**Цикл с постусловием**

**do** _<оператор>_ **while (**_<выражение>_**);** 

Пример:

![](https://pp.userapi.com/c850224/v850224478/14fc56/Pv5kpdsAzd4.jpg)

Запуск программы: 
```
java -jar generator.jar '4 3 5 5 5 3' #while
```

или

```
/get_source?task=4&rand_seed=3&variables_num=5&arguments_num=5&printf_num=5&nesting_level=3
```

Сгенерированная программа:

![](https://sun9-3.userapi.com/c858220/v858220624/64057/8gLzB1cY8H0.jpg)

Результат выполнения программы:
```
[while - 4]
[while - 5] (зацикливается)
```

Запуск программы: 
```
java -jar generator.jar '5 1 4 4 6 4' #dowhile
```

или

```
/get_source?task=5&rand_seed=1&variables_num=4&arguments_num=4&printf_num=6&nesting_level=4
```

Сгенерированная программа:

```
#include <stdbool.h>
#include <stdio.h>

int main() {
  bool a = false;
  int b = 4;
  do {
    a = !a;
    printf("[do while - 1]\n");
    continue;
    int c = 4.5;
    do {
      a = !a;
      printf("[do while - 2]\n");
      continue;
      float d = 5 % 2;
      do {
        printf("[do while - 3, %i]\n", --b);
        continue;
      } while (b >= d);
    } while (a);
  } while (!a);
  do {
    a = !a;
    printf("[do while - 4]\n");
    continue;
    do {
      a = !a;
      printf("[do while - 5]\n");
      do {
        a = !a;
        printf("[do while - 6]\n");
        break;
      } while (!a);
    } while (!a);
  } while (a);
  return 0;
}
```

Результат выполнения программы:
```
[do while - 1]
[do while - 4]
```

***

**Цикл со счетчиком**

**for (**[_<начальное выражение>_]**;** [_<условное выражение>_]**;** [_<выражение приращения>_]  **)**

_<оператор>_ 

Запуск программы: 

`java -jar generator.jar '6 0 10 3 2 3 10' #for`

или

```
/get_source?task=6&rand_seed=0&variables_num=1&arguments_num=3&for_num=2&size=10&nesting_level=3
```

Сгенерированная программа:

![](https://sun9-46.userapi.com/c855624/v855624977/d8d9f/x-lpxsaf89Y.jpg)

Результат выполнения программы:
```
[for - 1] 2
[for - 1] 1
[for - 1] 0
```

Запуск программы: 

`java -jar generator.jar '6 1 10 3 5 3 7' #for`

или

```
/get_source?task=6&rand_seed=1&variables_num=10&arguments_num=3&for_num=5&size=7&nesting_level=3
```

Сгенерированная программа:

![](https://sun9-21.userapi.com/c855216/v855216977/e0a99/vwKrjTVSsSk.jpg)

Результат выполнения программы:
```
[for - 1] 5
[for - 2] 0
```

Запуск программы: 

`java -jar generator.jar '6 2 10 3 7 6 3' #for`

или

```
/get_source?task=6&rand_seed=2&variables_num=10&arguments_num=3&for_num=7&size=3&nesting_level=6
```

Сгенерированная программа:

```
#include <stdbool.h>
#include <stdio.h>

int main() {
  int a = 5.1;
  bool b = false && false && true;
  for (size_t s_ = 5; s_ >= 1; s_ -= 3) {
    printf("[for - 1] %li\n", s_ * a);
    break;
    float c = 3.2 - 4.1;
    for (size_t g_ = 4; g_ > 2; --g_) {
      printf("[for - 2] %li\n", g_ / a);
      continue;
    }
  }
  int d = 1 % 4;
  for (size_t a_ = 1; a_ < 2; a_--) {
    printf("[for - 3] %li\n", a_);
  }
  bool e = !b;
  bool f = !b;
  for (a; a < 5; a++) {
    printf("[for - 4] %i\n", a);
    continue;
    bool g = true;
    for (size_t v_ = 3; v_ >= 3; v_--) {
      printf("[for - 5] %li\n", v_);
      continue;
    }
  }
  bool h = false || false || false;
  for (size_t r_ = 4; r_ > 3; r_ -= 6) {
    printf("[for - 6] %li\n", r_ + d);
    break;
    int i = a % 1;
    for (a; a < 6; a += 5) {
      printf("[for - 7] %i\n", a);
    }
  }
  return 0;
}
```

Результат выполнения программы:
```
[for - 1] 25
[for - 3] 1
[for - 3] 0
[for - 6] 5
```