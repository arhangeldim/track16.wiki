# Настройка среды разработки



В курсе будет использоваться следующее ПО (версии как указано, или выше. Стараемся использовать последние версии ПО)


* JDK (version 1.8.101) - Java Development Kit - Набор инструментов для разработки на Java. Версия Java SE Development Kit 8u101. Чтобы загрузить себе JDK, нужно принять лицензию (кнопка Accept License Agreement) http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html. Выберите версию в соответствие со своей операционной системой.
* Intellij IDEA (version 2016.2.2) - среда для разработки на Java. https://www.jetbrains.com/idea/download/ Community Edition распространяется бесплатно
* Git (версия зависит от ОС) - система контроля версий https://git-scm.com/download/win 
* Maven (version 3.3.9) -  https://maven.apache.org/download.cgi

Совет: не используйте кириллицу в путях установки! (Путь к программе не должен содержать русских букв)


Как установить JDK 
http://www.youtube.com/watch?v=XYCU0-sTvTk
http://barancev.github.io/how-to-install-java-on-windows/

Как установить IDEA 
http://www.youtube.com/watch?v=WAaU6ug3VaI

Как установить JDK+IDEA+GIT
http://www.youtube.com/watch?v=stYj2RhjvQ8

Как установить Maven
https://maven.apache.org/install.html
http://www.youtube.com/watch?v=Jtj-0yhox5s
http://barancev.github.io/how-to-install-maven-on-windows/

Запуск Java из maven
http://www.vineetmanohar.com/2009/11/3-ways-to-run-java-main-from-maven/

Maven - основы
http://habrahabr.ru/post/77382/

Как проверить, что вы готовы к занятию
В консоли (терминале) введите команды и проверьте, что у вас такой же вывод

* проверяем среду исполнения
> C:\mail\tehnotrack-mail>java -version
> java version "1.8.0_101"

* проверяем компилятор
> C:\mail\tehnotrack-mail>javac -version
> javac 1.8.0_101

* проверяем GIT (в винде git устанавливает собственную консоль, проверяйте в ней)
>$ git --version
>git version 2.7.2 (может отличаться)

* система сборки Maven
> C:\mail\tehnotrack-mail>mvn -version
> Apache Maven 3.3.9...

* Установлена последняя версия IntellijIdea



