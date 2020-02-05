# Заметки с ссылками на тексты для обработки и прочих примечаний.
Кстати говоря часть статей можно напрямую html кодом взять отсюда:<br>
[Документация python 3.8.1(EN)](https://docs.python.org/3/reference/index.html)<br>
[Часть документации python 3.x (RU)](https://pythoner.name/documentation)

## Просто фичи:

[Сдвиг списка](https://progr.interplanety.org/python-kak-sdelat-sdvig-znacheniy-v-spiske/)

## Теория для обработки:

[использование циклов для обработки двух вложенных в массив значений](https://www.codewars.com/kata/52b7ed099cdc285c300001cd/solutions/python)

    def sum_of_intervals(intervals):
    s, top = 0, float("-inf")
    for a,b in sorted(intervals):
        if top < a: top    = a
        if top < b: s, top = s+b-top, b
    return s