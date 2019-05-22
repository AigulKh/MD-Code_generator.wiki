Pattern:

![](https://pp.userapi.com/c850224/v850224478/14fc4f/p9I5mfvm3n0.jpg)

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
java -jar generate.jar '1 0 3 5 3 1 0 + * | & << >>'
```

Сгенерированная программа:
```
#include <stdio.h>

int main() {
    unsigned int a = 5;
    unsigned int b = 2;
    unsigned int c;
    a = a + b;
    b = b << 1;
    c = a * 5;
    a = a >> 2;
    c = c >> 6;
    printf("%i\n", c);
    return 0;
}
0
```


Запуск программы:
```
java -jar generate.jar '1 19 1 10 5 4 1 << >> | & * +'
```

Сгенерированная программа:
```
#include <stdio.h>

int main() {
    unsigned int a = 5;
    a = a + 6 | a;
    a = a | a << 3;
    a = a * (3 + (1 | a) & 5) | 6;
    printf("%i\n", a);
    a = 3 * (a * 4 << 3) & 5;
    a = a * (a * a) << 5;
    a = 1 * 4 & 5;
    printf("%i\n", a);
    a = a * a | a;
    a = 5 & (1 << 5);
    a = a * a | 4;
    printf("%i\n", a);
    a = a * (a >> 5) >> 3;
    printf("%i\n", a);
    return 0;
}
6
4
4
0
```

Pattern:

![](https://pp.userapi.com/c850224/v850224478/14fc5d/mZhJ3_IlsCo.jpg)

Pattern:

![](https://pp.userapi.com/c850224/v850224478/14fc56/Pv5kpdsAzd4.jpg)