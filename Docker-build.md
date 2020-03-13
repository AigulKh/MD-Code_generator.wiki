> /ktor_server$ sudo docker build --no-cache -t c_syntax_teacher_image .

...

![](https://sun9-30.userapi.com/r_hZc1mOu4LK_wACUoHjjdTz1sX-dGdrQFHUFQ/rhNGfDSXEhA.jpg)

![](https://sun9-43.userapi.com/lVj8kYiRS3bPUu0BYFldsBDdrY5w0sFOXpd6Qw/tXlSebxt4nQ.jpg)

**Соображения о причинах такого поведения**

У меня есть смутное ощущение, что ошибка возникает из-за неправильной настройки, какой файл должен запускаться первым. Когда я создавала проект, автоматически создавался главный (первый запускаемый) файл Application.kt, я его убрала, но в файлах настройки запуска ничего не меняла (не знаю, как это правильно делается), просто поставила запуск нужного мне файла (main) через IDE. Мне кажется поэтому через IDE запускается, а через терминал нет.