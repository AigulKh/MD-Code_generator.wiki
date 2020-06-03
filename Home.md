Генерация программ осуществляется с помощью запросов **get_source** (генерация программы в текстовом виде) и **get_image** (генерация программы в виде изображения).

Запрос **check_answer** используется для проверки ответа пользователя.
***
#### 1. Побитовые операторы
Настройка генерации:
```
task = 1
rand_seed = variant_#
variables_num = 6 (переменных [1; 10])
statements_num = 7 (строк-выражений [1; 20])
arguments_num = 7 (аргументов [2; 10])
printf_num = 3 (инструкций вывода [1; statements_num])
redefinition_var = 1 (переопределение переменных [0; 1])
operations = <<, >>, |, & (%26), *, + (%2b)
```
где # - целое неотрицательное число;

Например: get_source?task=1&rand_seed=variant_4&variables_num=3&statements_num=4&arguments_num=3&printf_num=3&redefinition_var=1&operations=|,*
```
#include <stdio.h>

int main() {
  unsigned int a = 3;
  unsigned int b, c;
  c = a * 6 | (2);
  c = (2 * c);
  printf("[%u]\n", c);
  b = 6 | a;
  c = (6 * b);
  printf("[%u]\n", c);
  printf("[%u]\n", b);
  return 0;
}
```
***
#### 2. Ветвление: if else

Настройка генерации:
```
task = 2
rand_seed = variant_#
variables_num = 4 (переменных [1; 10])
arguments_num = 4 (аргументов [1; 10])
if_num = 3 (конструкций if [1; 20])
nesting_level = 4 (уровень вложенности [0; if_num - 1])
```
Например: get_source?task=2&rand_seed=variant_2&variables_num=4&arguments_num=4&if_num=4&nesting_level=3
```
#include <stdbool.h>
#include <stdio.h>

int main() {
  bool a = false;
  if (a) {
    printf("[if - 1]\n");
  } else {
    printf("[else - 1]\n");
    int b = 4 % 2 - 3;
    if (a) {
      printf("[if - 2]\n");
    } else {
      printf("[else - 2]\n");
    }
  }
  float c = 4 % 3;
  bool d = a || a;
  if (a && !d) {
    printf("[if - 3]\n");
  } else {
    printf("[else - 3]\n");
    if (a || !d) {
      printf("[if - 4]\n");
    }
  }
  return 0;
}
```
***
#### 3. Ветвление: switch case

Настройка генерации:
```
task = 3
rand_seed = variant_#
variables_num = 8 (переменных [1; 10])
arguments_num = 7 (аргументов [1; 10])
switch_num = 7 (конструкций switch [1; 10])
case_num = 6 (кол-во case [2; 5])
nesting_level = 3 (уровень вложенности [0; switch_num - 1])
```
Например: get_source?task=3&rand_seed=variant_17&variables_num=3&arguments_num=4&switch_num=3&case_num=3&nesting_level=2
```
#include <stdbool.h>
#include <stdio.h>

int main() {
  int a = 2 + 2.3 - 3 + 6;
  int b = a * a / 5 / 6;
  int c = 5 % 6 - 2;
  switch (c) {
  case 7: {
    printf("[switch - 1]\n");
    break;
  }
  case 3: {
    switch (b) {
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
  switch (b) {
  case 7: {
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
***
#### 4. Циклы: while

Настройка генерации:
```
task = 4
rand_seed = variant_#
variables_num = 6 (переменных [1; 10])
arguments_num = 4 (аргументов [1; 10])
while_num = 7 (конструкций while [1; 20])
nesting_level = 3 (уровень вложенности [0; while_num - 1])
```
Например: get_source?task=4&rand_seed=variant_14&variables_num=4&arguments_num=5&while_num=3&nesting_level=2
```
#include <stdbool.h>
#include <stdio.h>

int main() {
  float a = 3 + 6;
  while (a) {
    a -= a;
    printf("[while - 1]\n");
    continue;
    float b = 3.6;
    float c = a;
    while (b <= a) {
      printf("[while - 2, %f]\n", b++);
    }
  }
  int d = a + 3.1 - 2.2;
  while (d != a) {
    printf("[while - 3, %i]\n", --d);
  }
  return 0;
}
```
***
#### 5. Циклы: do while

Настройка генерации:
```
task = 5
rand_seed = variant_#
variables_num = 4 (переменных [1; 10])
arguments_num = 3 (аргументов [1; 10])
do_while_num = 4 (конструкций do while [1; 20])
nesting_level = 3 (уровень вложенности [0; do_while_num - 1])
```
Например: get_source?task=5&rand_seed=variant_10&variables_num=4&arguments_num=5&do_while_num=2&nesting_level=0
```
#include <stdbool.h>
#include <stdio.h>

int main() {
  bool a = false && false || true;
  int b = 1.2;
  do {
    a = !a;
    printf("[do while - 1]\n");
  } while (!a);
  int c = 1 % 2 + 2 % 2;
  int d = b % 6 + 3 % 4;
  do {
    d -= 2.2;
    printf("[do while - 2]\n");
  } while (d % 3);
  return 0;
}
```
***
#### 6. Циклы: for

Настройка генерации:
```
task = 6
rand_seed = variant_#
variables_num = 6 (переменных [1; 10])
arguments_num = 3 (аргументов [1; 10])
for_num = 5 (конструкций for [1; 20])
nesting_level = 3 (уровень вложенности [0; for_num - 1])
```
Например: get_source?task=6&rand_seed=variant_11&variables_num=4&arguments_num=3&for_num=3&nesting_level=0
```
#include <stdbool.h>
#include <stdio.h>

int main() {
  int a = 3;
  for (int m_ = 6; m_ >= 2; m_--) {
    printf("[for - 1, %i]\n", m_ + 5);
  }
  int b = 3.2;
  for (a; a >= 3; --a) {
    printf("[for - 2, %i]\n", a + 6);
  }
  int c = a % 5;
  for (int x_ = 4; x_ < 6; x_ += 6) {
    printf("[for - 3, %i]\n", x_ + 4);
  }
  return 0;
}
```
***
#### 7. Управляющие конструкции: ветвление и циклы

Настройка генерации:
```
task = 7
rand_seed = variant_#
variables_num = 10 (переменных [1; 10])
arguments_num = 5 (аргументов [1; 10])
if_num = 2 (конструкций if [0; 10])
switch_num = 3 (конструкций switch [0; 5])
case_num = 3 (case [0; 5])
while_num = 2 (конструкций while [0; 10])
do_while_num = 1 (конструкций do while [0; 10])
for_num = 2 (конструкций for [0; 10])
nesting_level = 3 (уровень вложенности [0; if_num + switch_num * case_num + while_num do_while_num + for_num - 1])
```
Например: get_source?task=7&rand_seed=variant_81&variables_num=5&arguments_num=4&if_num=2&do_while_num=1&for_num=2&nesting_level=4
```
#include <stdbool.h>
#include <stdio.h>

int main() {
  int a = 2 % 1 + 2.1;
  do {
    printf("[do while - 1, %i]\n", a--);
    bool b = true;
    if (b) {
      printf("[if - 1]\n");
      int c = 2 * a - 6 % 1;
      for (int d_ = 4; d_ <= 6; ++d_) {
        printf("[for - 1, %i]\n", d_ * 6);
        float d = 6 % 3 / 6;
        for (int c_ = 5; c_ >= 3; c_ -= 5) {
          printf("[for - 2, %i]\n", c_);
        }
        bool e = b || b;
        if (b || !e) {
          printf("[if - 2]\n");
        } else {
          printf("[else - 1]\n");
        }
      }
    }
  } while (a);
  return 0;
}
```
***
#### 8. Указатели

Настройка генерации:
```
task = 8
rand_seed = variant_#
variables_num = 5 (переменных [1; 10)
statements_num = 4 (строк_выражений [1; 20])
arguments_num = 3 (аргументов [1; 20])
printf_num = 4 (инструкций вывода [1; statements_num])
```
Например: get_source?task=8&rand_seed=variant_35&variables_num=5&statements_num=4&arguments_num=3&printf_num=4
```
#include <stdio.h>

int main() {
  int a = 5.3 + 5 / 3;
  int b = 4.2 / 3.1;
  int *c = &a;
  int **d = &c;
  printf("[**d = %i]\n", **d);
  int *e = &b;
  printf("[*e = %i]\n", *e);
  *c = 4;
  c = &b;
  printf("[*c = %i]\n", *c);
  e = &a;
  *e = 2;
  printf("[**d = %i]\n", **d);
  return 0;
}
```
***
#### 9. Массивы и указатели

Настройка генерации:
```
task = 9
rand_seed = variant_#
variables_num = array_num = 3 (переменных массивов [1; 7])
array_size = 7 (max размер массива [5; 10])
statements_num = 7 (строк_выражений [1; 20])
printf_num = 5 (инструкций вывода [array_num + 1; array_num + statements_num])
```
Например: get_source?task=9&rand_seed=variant_4&arrays_num=2&array_size=5&statements_num=4&printf_num=5
```
#include <stdio.h>

int main() {
  int a[3] = {18, 4, 36};
  int *b = &a[2];
  printf("[*b = %i]\n", *b);
  int c[4] = {12, 30, 1, 10};
  int *d = &c[2];
  printf("[*d = %i]\n", *d);
  b -= 1;
  printf("[*b = %i]\n", *b);
  d += 1;
  printf("[*d = %i]\n", *d);
  d -= 1;
  b += 1;
  printf("[*d = %i]\n", *d);
  return 0;
}
```
***
#### 10. Передача указателей в функцию

Настройка генерации:
```
task = 10
rand_seed = variant_#
variables_num = 6 (переменных массивов [1; 10])
arguments_num = 3 (аргументов [2; 10])
printf_num = 3 (инструкций вывода [1; 7])
```
Например: get_source?task=10&rand_seed=variant_1&variables_num=3&arguments_num=5&printf_num=3
```
#include <stdio.h>

void arithmeticConversion(int *a, int *b) {
  *a = 5 % 2;
  *b = 2 % 1 - 5 % 6;
}

int main() {
  int a = 1 % 1 - 5.2;
  arithmeticConversion(&a, &a);
  printf("[%i]\n", a);
  int b = 5;
  arithmeticConversion(&b, &b);
  printf("[%i]\n", b);
  int c = 3 % 1;
  arithmeticConversion(&a, &b);
  printf("[%i, %i]\n", a, b);
  return 0;
}
```
***
#### Запрос **check_answer** - проверка ответа пользователя
Например: check_answer?task=6&rand_seed=variant_18&variables_num=6&arguments_num=3&for_num=5&nesting_level=3&answer=[for - 1, 1][for - 1, 2][for - 2, 4][for - 4, 9]
```
Incorrect solution: 60% math

correct solution:
[for - 1, 1][for - 1, 2][for - 1, 3][for - 2, 4][for - 4, 6]

student solution:
[for - 1, 1][for - 1, 2][for - 2, 4][for - 4, 9]
```