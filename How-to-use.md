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
В результате работы генератора будут созданы файлы program.c, содержащий сгенерированную программу, и файл program_result.txt, содержащий результат выполнения программы. 

### Запуск генератора посредством терминала (без сервера)
В main файле закомментируйте 1 и 11 строки и раскомментируйте строки 4-8, 13-27 и 30.

Затем скомпилируйте и запустите kotlin приложение через терминал:
```
kotlinc src/terminal_alphabet.kt src/ProgramParameters.kt src/Program.kt src/RandList.kt src/Generator.kt src/main.kt -include-runtime -d generator.jar
java -jar generator.jar 'параметры программы'
``` 

### Запуск генератора с сервером
Для запуска генератора с сервером используйте IntelliJ IDEA;