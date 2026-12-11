# practice6

Коллекции и работа с файлами в Java

Данный репозиторий содержит решение практической работы № 6. В ходе работы освоены коллекции Java: тестирование ArrayList и LinkedList, а также создание собственной реализации коллекции, аналогичной ArrayList. Дополнительно реализована работа с текстовыми файлами: запись введённой с клавиатуры информации, вывод содержимого файла на экран, замена содержимого файла и добавление текста в конец файла.

Структура проекта

Код разделён на пакеты по темам практической работы:

pr6.collections — коллекции: классы TestArrayList, TestLinkedList, MyArrayList.
pr6.files — работа с файлами: классы WriteToFile, ReadFromFile, ReplaceFileContent, AppendToFile.
Содержание выполненных работ
Практическая работа № 6. Коллекции, очереди, списки в Java

Цель: изучение работы с различными коллекциями в Java.

Задание 1. Протестировать работу коллекции ArrayList.
Класс TestArrayList демонстрирует основные методы ArrayList<String>: добавление элементов (add, add(index, obj)), получение элемента по индексу (get), установка значения (set), определение размера (size), проверка наличия элемента (contains), удаление конкретного объекта и удаление по индексу (remove), преобразование списка в массив (toArray) и обход через цикл for-each.

Задание 2. Протестировать работу коллекции LinkedList.
Класс TestLinkedList показывает работу связанного списка LinkedList<String> и LinkedList<Person>: методы добавления в начало/конец (addFirst, addLast), удаления первого/последнего элемента (removeFirst, removeLast), получения первого/последнего элемента (getFirst, getLast), а также стандартные методы интерфейса Collection (add, remove, contains, size). Класс Person хранит имя и предоставляет метод getName().

Задание 3. Создать свою коллекцию, такую же как и ArrayList.
Класс MyArrayList<E> реализует интерфейс List<E> и повторяет логику ArrayList: внутреннее хранение в массиве Object[] elements, динамическое увеличение ёмкости при переполнении (удвоение массива и копирование элементов), реализация методов add(E e), add(int index, E element), get(int index), set(int index, E element), remove(int index), remove(Object o), contains(Object o), size(), isEmpty(), clear(), indexOf(Object o), lastIndexOf(Object o), subList(int fromIndex, int toIndex), toArray(), обход через итератор. Поддерживается проверка индексов и выброс IndexOutOfBoundsException.

Практическая работа № 16. Работа с файлами

Цель: освоить на практике работу с файлами на языке Java, получить навыки чтения и записи данных в файл.

Задание 1. Реализовать запись в файл введённой с клавиатуры информации.
Класс WriteToFile запрашивает у пользователя строку через Scanner, записывает её в файл notes.txt с помощью FileWriter в режиме перезаписи (append = false), затем дописывает перевод строки и символ 'E' методом append(), вызывает flush() для принудительной записи буфера.

Задание 2. Реализовать вывод информации из файла на экран.
Класс ReadFromFile открывает файл notes.txt через FileReader и читает его посимвольно в цикле while ((c = reader.read()) != -1), выводя каждый символ на экран через System.out.print((char)c).

Задание 3. Заменить информацию в файле на информацию, введённую с клавиатуры.
Класс ReplaceFileContent считывает новую строку с клавиатуры и полностью перезаписывает файл notes.txt новым содержимым через FileWriter с параметром false (перезапись).

Задание 4. Добавить в конец исходного файла текст, введённый с клавиатуры.
Класс AppendToFile запрашивает строку и дописывает её в конец файла notes.txt через FileWriter с параметром true (дозапись), после чего выводит подтверждение о добавлении текста.

Использованные классы и методы
java.util.ArrayList, java.util.LinkedList, java.util.List, java.util.Collection — коллекции списков; методы add, addFirst, addLast, remove, removeFirst, removeLast, get, set, contains, size, toArray, обход через for-each.
java.util.Scanner — ввод данных с клавиатуры.
java.io.FileWriter, java.io.FileReader, java.io.Writer, java.io.Reader — запись и чтение текстовых файлов; конструкторы с путём к файлу и флагом append, методы write(String), append(char), flush(), read().
try-with-resources — автоматическое закрытие потоков ввода-вывода.
catch (IOException ex) — обработка ошибок ввода-вывода с выводом сообщения исключения.
собственная коллекция MyArrayList<E> — внутренний массив Object[], управление ёмкостью, реализация методов интерфейса List<E>.
