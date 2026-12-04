# OS Lab 1 — синхронизация потоков (производитель / потребитель)

Лабораторная работа по курсу «Операционные системы» (ТГУ).

Два потока на C++ обмениваются событиями: поставщик раз в секунду генерирует событие, потребитель его обрабатывает. Синхронизация построена на `std::mutex` и `std::condition_variable`: каждый поток ждёт своей очереди, гонок и активного ожидания нет.

## Стек
C++17, `<thread>`, `<mutex>`, `<condition_variable>`

## Сборка и запуск
```bash
g++ -std=c++17 -pthread OS_Lab1.cpp -o lab1
./lab1
```

Пример вывода:
```
Generated transmission No 1
Received transmission No 1
Generated transmission No 2
Received transmission No 2
```
