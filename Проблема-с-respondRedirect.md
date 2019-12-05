Проверка на данных:

> /get_source?task=4&rand_seed=variant_13&variables_num=6&arguments_num=4&while_num=7&nesting_level=3


Первый запуск:

Содержание адресной строки после запуска:

> /get_source?task=4&rand_seed=variant_13&variables_num=6&arguments_num=4&while_num=7&nesting_level=3

![](https://sun9-18.userapi.com/c853520/v853520306/18cf2c/hzFER_x1Alc.jpg)

Содержание program.c:
```
#include <stdbool.h>
#include <stdio.h>

int main() {
  int a = 5 % 5;
  while (a) {
    a -= 1 % 3;
    printf("[while - 1]\n");
    continue;
  }
  int b = 3;
  while (a + b) {
    a -= a % 4 * a;
    printf("[while - 2]\n");
    break;
    float c = a;
    float d = 3 % 1;
    while (a == b) {
      printf("[while - 3, %i]\n", ++a);
      continue;
      float e = 4 % 4 - 5.5;
      while (e == a) {
        e += a % 1 * 1.3;
        printf("[while - 4]\n");
      }
    }
  }
  bool f = false;
  while (f) {
    f = !f;
    printf("[while - 5]\n");
    continue;
  }
  while (a) {
    a -= a % 3 * 3.4;
    printf("[while - 6]\n");
    while (a) {
      printf("[while - 7, %i]\n", --a);
      continue;
    }
  }
  return 0;
}
```

Содержание program_result.txt:
> [while - 2]

***

Второй запуск (на тех же данных):

Содержание адресной строки после запуска:

> /get_source?task=4&rand_seed=variant_18&variables_num=6&arguments_num=4&while_num=7&nesting_level=3

![](https://sun9-68.userapi.com/c206528/v206528306/14c4/YAn9XnpmTBs.jpg)

Содержание program.c:
```
#include <stdbool.h>
#include <stdio.h>

int main() {
  int a = 5 % 5;
  while (a) {
    a -= 1 % 3;
    printf("[while - 1]\n");
    continue;
  }
  int b = 3;
  while (a + b) {
    a -= a % 4 * a;
    printf("[while - 2]\n");
    break;
    float c = a;
    float d = 3 % 1;
    while (a == b) {
      printf("[while - 3, %i]\n", ++a);
      continue;
      float e = 4 % 4 - 5.5;
      while (e == a) {
        e += a % 1 * 1.3;
        printf("[while - 4]\n");
      }
    }
  }
  bool f = false;
  while (f) {
    f = !f;
    printf("[while - 5]\n");
    continue;
  }
  while (a) {
    a -= a % 3 * 3.4;
    printf("[while - 6]\n");
    while (a) {
      printf("[while - 7, %i]\n", --a);
      continue;
    }
  }
  return 0;
}
```

Содержание program_result.txt:
> [while - 2]