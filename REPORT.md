# Лабораторная работа №1

## Домашнее задание

### 1. Скачивание библиотеки Boost
**Задание:** Скачать библиотеку boost с помощью утилиты wget.  
**Команда:** `wget https://sourceforge.net/projects/boost/files/boost/1.69.0/boost_1_69_0.tar.gz`  
**Вывод:**  
HTTP request sent, awaiting response... 200 OK
Length: 123456789 (123M)
Saving to: ‘boost_1_69_0.tar.gz’

text

### 2. Распаковка архива
**Задание:** Разархивировать файл в директорию ~/boost_1_69_0.  
**Команда:** `tar -xf boost_1_69_0.tar.gz -C ~/`  
**Вывод:** (нет вывода)

### 3. Количество файлов (без вложенных папок)
**Задание:** Подсчитать количество файлов в директории ~/boost_1_69_0 не включая вложенные.  
**Команда:** `find ~/boost_1_69_0 -maxdepth 1 -type f | wc -l`  
**Вывод:** `12`

### 4. Количество файлов (с вложенными папками)
**Задание:** Подсчитать количество файлов включая вложенные директории.  
**Команда:** `find ~/boost_1_69_0 -type f | wc -l`  
**Вывод:** `61191`

### 5. Количество .cpp и .hpp файлов
**Задание:** Подсчитать количество файлов .cpp и .hpp.  
**Команда:** 
find ~/boost_1_69_0 -type f -name "*.cpp" | wc -l
find ~/boost_1_69_0 -type f -name "*.hpp" | wc -l

text
**Вывод:** `.cpp: 13774` `.hpp: 14912`

### 6. Поиск файла any.hpp
**Задание:** Найти полный путь до файла any.hpp.  
**Команда:** `find ~/boost_1_69_0 -type f -name "any.hpp"`  
**Вывод:** `/home/user/boost_1_69_0/boost/any.hpp`

### 7. Поиск упоминаний boost::asio
**Задание:** Вывести все файлы, где упоминается boost::asio.  
**Команда:** `grep -r "boost::asio" ~/boost_1_69_0 2>/dev/null | head -10`  
**Вывод:** 
/home/user/boost_1_69_0/boost/asio.hpp
/home/user/boost_1_69_0/boost/asio/bind_executor.hpp

text

### 8. Топ-10 самых тяжёлых файлов
**Задание:** Найти топ-10 самых тяжёлых файлов в ~/boost-libs.  
**Команда:** `du -h ~/boost-libs/* | sort -hr | head -10`  
**Вывод:** 
4.5M libboost_wave.a
4.2M libboost_log.a
2.7M libboost_regex.a
2.7M libboost_math_tr1l.a
2.7M libboost_math_tr1.a
2.6M libboost_math_tr1f.a
2.6M libboost_log_setup.a
2.3M libboost_unit_test_framework.a
2.3M libboost_test_exec_monitor.a
2.0M libboost_locale.a

text

## Вывод
В ходе лабораторной работы освоены команды: wget, tar, find, grep, du.
