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

или

```
/get_source?task=1&rand_seed=19&variables_num=1&statements_num=4&arguments_num=3&printf_num=2&redefinition_var=1&operations=<<,>>,|,%26,*,%2b
```

Сгенерированная программа:

![](https://sun9-68.userapi.com/c856132/v856132499/e8769/4fe1xM-aib0.jpg)

Результат работы программы:
```
[9]
[216]
```
***

**Для заданий 2, 4, 5, 6:**
* порядковый номер задания (2, 4, 5, 6);
* rand seed;
* количество переменных;
* количество аргументов для инициализации переменных;
* количество if/while/dowhile/for = инструкций вывода printf;
* уровень вложенности if/while/dowhile/for;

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

![](https://sun9-22.userapi.com/c857432/v857432499/6bfea/WagKBMumdBs.jpg)

Результат работы программы:

```
[if - 1]
[else - 1]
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

`java -jar generator.jar '6 0 10 3 2 3' #for`

или

```
/get_source?task=6&rand_seed=0&variables_num=10&arguments_num=3&for_num=2&nesting_level=3
```

Сгенерированная программа:

![](https://sun9-19.userapi.com/c854220/v854220960/e9d4a/M2oLEgTnC8E.jpg)

Результат выполнения программы:
```
[for - 1, 2]
[for - 2, 4]
[for - 1, 3]
[for - 2, 4]
[for - 1, 4]
[for - 2, 4]
[for - 1, 5]
[for - 2, 4]
```

Запуск программы: 

`java -jar generator.jar '6 1 10 3 5 3' #for`

или

```
/get_source?task=6&rand_seed=1&variables_num=10&arguments_num=3&for_num=5&nesting_level=3
```

Сгенерированная программа:

![](https://sun9-24.userapi.com/c853520/v853520960/ee571/JyVwRHA_DFM.jpg)

Результат выполнения программы:
```
[for - 1, 5]
[for - 2, -1]
```

Запуск программы: 

`java -jar generator.jar '6 2 10 3 7 6' #for`

или

```
/get_source?task=6&rand_seed=2&variables_num=10&arguments_num=3&for_num=7&nesting_level=6
```

Сгенерированная программа:

```
#include <stdbool.h>
#include <stdio.h>

int main() {
  int a = 5.1;
  bool b = false && false && true;
  for (int s_ = 5; s_ >= 1; s_ -= 3) {
    printf("[for - 1, %i]\n", s_ * 2);
    break;
    float c = 3.2 - 4.1;
    for (int g_ = 4; g_ > 1; --g_) {
      printf("[for - 2, %i]\n", g_ / 4);
      continue;
      int d = 1.4;
      for (a; a >= 1; --a) {
        printf("[for - 3, %i]\n", a);
        bool e = b && true || !b;
        bool f = true && false || false;
        for (d; d <= 5; d += 3) {
          printf("[for - 4, %i]\n", d - a);
        }
      }
    }
  }
  bool g = true;
  for (int a_ = 3; a_ >= 2; a_ -= 4) {
    printf("[for - 5, %i]\n", a_);
  }
  bool h = false && true || !b;
  for (a; a < 6; a += 4) {
    printf("[for - 6, %i]\n", a);
    int i = 5 % 5;
    for (int v_ = 1; v_ <= 5; v_ += 6) {
      printf("[for - 7, %i]\n", v_);
    }
  }
  return 0;
}
```

Результат выполнения программы:
```
[for - 1, 10]
[for - 5, 3]
[for - 6, 5]
[for - 7, 1]
```
***
**Для задания 3:**
* rand seed;
* количество переменных;
* количество аргументов для инициализации переменных;
* количество switch;
* количество case в каждом switch (от 2 до введённого значения (switch * case = кол-во инструкций вывода printf));
* уровень вложенности switch;
***
**Оператор множественного выбора**

**switch (**_<выражение>_**) {** 

**case** _<константное выражение 1>_**:** _<операторы 1>_

...

**case** _<константное выражение N>_**:** _<операторы N>_

[**default:** _<операторы>_]

**}** 
***
Запуск программы:

```
java -jar generator.jar '3 0 7 2 3 5 5' #switch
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
  int a = 1.5;
  int b = 2.6 * a;
  switch (b) {
  case 2: {
    printf("[switch - 1]\n");
    break;
  }
  case 1: {
    int c = 1 / 6.6;
    switch (c) {
    case 1: {
      int d = c;
      int e = 5;
      switch (e) {
      case 1: {
        printf("[switch - 2]\n");
        break;
      }
      default: {
        printf("[switch - 3]\n");
        break;
      }
      }
      printf("[switch - 4]\n");
      break;
    }
    default: {
      printf("[switch - 5]\n");
      break;
    }
    }
    printf("[switch - 6]\n");
    break;
  }
  default: {
    printf("[switch - 7]\n");
    break;
  }
  }
  return 0;
}
```

Результат выполнения программы:

```
[switch - 1]
```

Запуск программы:

```
java -jar generator.jar '3 7 8 7 1 7 6' #switch
```

или

```
/get_source?task=3&rand_seed=7&variables_num=8&arguments_num=7&switch_num=1&case_num=7&nesting_level=6
```

Сгенерированная программа:

![](https://sun9-36.userapi.com/c855036/v855036960/ed955/GOC744xX_O0.jpg)

Результат выполнения программы:

```
[switch - 2]
```
***
**Для задания 7:**
* rand seed;
* количество переменных;
* количество аргументов для инициализации переменных;
* количество if;
* количество switch;
* количество case в каждом switch (от 2 до введённого значения);
* количество while;
* количество do while;
* количество for (if + switch * case + while + do while + for = кол-во инструкций вывода printf);
* уровень вложенности if/switch/while/do while/for;
***
Объединение заданий 2-6;
***
Запуск программы:

```
java -jar generator.jar '7 10 10 5 2 3 3 2 1 2 3' #if switch case while dowhile for
```

или

```
/get_source?task=7&rand_seed=10&variables_num=10&arguments_num=5&if_num=2&switch_num=3&case_num=3&while_num=2&do_while=1&for_num=2&nesting_level=3
```

Сгенерированная программа:

```
#include <stdbool.h>
#include <stdio.h>

int main() {
  bool a = false;
  if (!a) {
    printf("[if - 1]\n");
    bool b = true;
    if (a || b) {
      printf("[if - 2]\n");
      bool c = !a;
      int d = 4 * 1 - 4 % 1;
      switch (d) {
      case 0: {
        printf("[switch - 3]\n");
        break;
      }
      default: {
        printf("[switch - 4]\n");
        break;
      }
      }
      int e = 4.1;
      int f = e % 5 + 5 % 2;
      do {
        printf("[do while - 1, %i]\n", e++);
      } while (e >= f);
    }
    bool g = false;
    while (!a || g) {
      g = !g;
      printf("[while - 1]\n");
      int h = 4.1 - 5.5 - 2.5 - 4.5 + 2.6;
      float i = 4.1;
      switch (h) {
      case -5: {
        printf("[switch - 7]\n");
        break;
      }
      case 4: {
        printf("[switch - 8]\n");
        break;
      }
      default: {
        printf("[switch - 9]\n");
        break;
      }
      }
    }
    bool j = a;
    for (int p_ = 5; p_ >= 4; p_ -= 5) {
      printf("[for - 1, %i]\n", p_ * 2);
      while (a && j) {
        a = !a;
        printf("[while - 2]\n");
      }
    }
  }
  int k = 4.1;
  switch (k) {
  case -5: {
    for (k; k <= 6; k += 1) {
      printf("[for - 2, %i]\n", k);
    }
    printf("[switch - 13]\n");
    break;
  }
  default: {
    printf("[switch - 14]\n");
    break;
  }
  }
  return 0;
}
```

Результат выполнения программы:

```
[if - 1]
[if - 2]
[switch - 4]
[do while - 1, 4]
[do while - 1, 5]
[do while - 1, 6]
{do while зациклен}
```

***
Задание на указатели - 8
***
**Для задания 8:**
* порядковый номер задания (8);
* rand seed;
* количество переменных (не меньше 2);
* количество строк-выражений;
* количество аргументов в строке-выражении (от 2 до введённого значения);
* количество инструкций вывода;

Пример:

![](https://sun9-25.userapi.com/c855436/v855436972/15b3e9/U_CczdFYtr4.jpg)

Запуск программы: 
```
java -jar generator.jar '8 variant_0 6 7 5 7'
```

Сгенерированная программа:

```
#include <stdbool.h>
#include <stdio.h>

int main() {
  int a = 1 % 6 - 1.6 * 2;
  int *b = &a;
  printf("[*b = %i]\n", *b);
  int c = a % 3 * a;
  int d = 2.3;
  int *e = &c;
  printf("[*e = %i]\n", *e);
  int *f = &d;
  printf("[*f = %i]\n", *f);
  a = (2 * 1 * 2);
  printf("[*e = %i]\n", *e);
  a = 2 - a;
  printf("[*f = %i]\n", *f);
  d = (a + a * (a / 5));
  printf("[*f = %i]\n", *f);
  c = (1 / 6);
  a = c / 3;
  c = d - c / 4;
  d = (a - a);
  printf("[*e = %i]\n", *e);
  return 0;
}
```

Результат выполнения программы:

```
[*b = -2]
[*e = 4]
[*f = 2]
[*e = 4]
[*f = 2]
[*f = -2]
[*e = -2]
```


***
Задание на указатели - 9
***
Пример:

![](https://sun9-21.userapi.com/c857720/v857720316/cd0c2/2vctO8UIJUw.jpg)

![](https://sun9-2.userapi.com/c205716/v205716184/14eb/EPVUNLx7sB4.jpg)

***
Задание на указатели - 10
***

/get_source?task=10&rand_seed=variant_1&variables_num=6&arguments_num=3&printf_num=3

![](https://sun9-68.userapi.com/c857524/v857524184/1138c4/oEDtTcKFSm4.jpg)

/get_source?task=10&rand_seed=variant_2&variables_num=6&arguments_num=3&printf_num=3

![](https://sun9-11.userapi.com/c204824/v204824184/14d6/zRSSBrACGMQ.jpg)