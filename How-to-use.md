## Установка

Для использования данного инструмента потребуется установка Java, Kotlin, а так же clang-format.

Установка Java по ссылке: 
https://www.digitalocean.com/community/tutorials/java-ubuntu-apt-get-ru

Установка Kotlin по ссылке:
https://kotlinlang.org/docs/tutorials/command-line.html

Установка clang-format через терминал:
> sudo apt install clang-format

***

## Запуск
### 

### Запуск генератора посредством терминала
Скомпилируйте и запустите kotlin приложение через терминал:
```
kotlinc src/terminal_alphabet.kt src/ProgramParameters.kt src/Program.kt src/RandList.kt src/Generator.kt src/main.kt -include-runtime -d generator.jar
java -jar generator.jar '<параметры программы>'
```
Сгенерированная программа сохранится в директории Code_generate (func.c).

***

### Входные параметры: 

Настройка генерации производится посредством входных параметров.

* **порядковый номер задания (1, 2, 4, 5, 6);**

**Для задания 1:**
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

**Для заданий 2, 4, 5, 6:**
* rand seed;
* количество переменных;
* количество if/while/dowhile/for = инструкций вывода;
* уровень вложенности if/while/dowhile/for;

***

## Примеры генерируемых программ:

https://github.com/AigulKh/MD-Code_generator/wiki/Examples-of-generated-programs