# Лабораторная работа №1

## Тема
Изучение утилит для разработки проектов

## Цель работы
Освоить базовые команды Linux для работы с файлами, архивами и поиском.

## Ход выполнения

### 1. Скачивание и распаковка Boost

Скачивание архива:
```bash
wget https://sourceforge.net/projects/boost/files/boost/1.69.0/boost_1_69_0.tar.gz
Распаковка:

bash
tar -xf boost_1_69_0.tar.gz -C ~/
2. Подсчёт количества файлов
Всего файлов (включая вложенные папки):

bash
find ~/boost_1_69_0 -type f | wc -l
Результат: 61191

Файлов без учёта вложенных папок:

bash
find ~/boost_1_69_0 -maxdepth 1 -type f | wc -l
Результат: 12

3. Подсчёт файлов по типам
.cpp файлы:

bash
find ~/boost_1_69_0 -type f -name "*.cpp" | wc -l
Результат: 13774

.hpp файлы:

bash
find ~/boost_1_69_0 -type f -name "*.hpp" | wc -l
Результат: 14912

Остальные файлы:

bash
total=61191
cpp=13774
hpp=14912
other=$((total - cpp - hpp))
echo $other
Результат: 32505

4. Поиск конкретных файлов
Поиск файла any.hpp:

bash
find ~/boost_1_69_0 -type f -name "any.hpp"
Результат: /home/user/boost_1_69_0/boost/any.hpp

Поиск упоминаний boost::asio:

bash
grep -r "boost::asio" ~/boost_1_69_0 2>/dev/null | head -10
5. Компиляция Boost
bash
cd ~/boost_1_69_0
./bootstrap.sh
./b2
6. Копирование библиотек и анализ размера
bash
mkdir ~/boost-libs
cp ~/boost_1_69_0/stage/lib/* ~/boost-libs/
du -h ~/boost-libs/* | sort -hr | head -10
Результат (топ-10 самых тяжёлых):

text
4.5M    libboost_wave.a
4.2M    libboost_log.a
2.7M    libboost_regex.a
2.7M    libboost_math_tr1l.a
2.7M    libboost_math_tr1.a
2.6M    libboost_math_tr1f.a
2.6M    libboost_log_setup.a
2.3M    libboost_unit_test_framework.a
2.3M    libboost_test_exec_monitor.a
2.0M    libboost_locale.a
Вывод
В ходе лабораторной работы были освоены следующие команды Linux:

wget - для скачивания файлов

tar - для распаковки архивов

find - для поиска файлов

grep - для поиска текста внутри файлов

du - для анализа размера файлов

Также была изучена структура библиотеки Boost и процесс её компиляции из исходных кодов.
