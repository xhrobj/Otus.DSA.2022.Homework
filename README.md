# 🧮 ДЗ к курсу OTUS «Алгоритмы и структуры данных»

Коллекция домашек к OTUS'овскому курсу [«Алгоритмы и структуры данных»](https://otus.ru/lessons/algorithm/).

Изначально каждая домашняя работа жила в отдельном GitHub-репозитории. Здесь они собраны в один архивный репозиторий.

- Язык решений: **Swift**.
- Формат решений: **Xcode Playground**.

## Структура

```text
docs/
hw02-lucky-tickets/
hw03-fibonacci/
hw04-king-and-knight/
...
```

В каждой папке сохранён исходный playground, изображения заданий, отчётов и дополнительные материалы, если они были в старом репозитории.

## Домашние работы

| Папка | Тема | Что отрабатывается | Краткое описание |
| --- | --- | --- | --- |
| [`hw02-lucky-tickets`](hw02-lucky-tickets/) | Счастливые билеты | Полный перебор, работа с цифрами числа | Базовый brute force: перебор шестизначных номеров и проверка равенства сумм двух половин билета. |
| [`hw03-fibonacci`](hw03-fibonacci/) | Fibonacci, степень, решето | Рекурсия, итерации, базовая оценка сложности | Несколько простых задач для сравнения прямых, рекурсивных и итеративных реализаций. |
| [`hw04-king-and-knight`](hw04-king-and-knight/) | Король, конь и битовые маски | Битовые операции, шахматная доска 8×8, `UInt64`-маски | Возможные ходы фигур считаются через битборды и маски краёв доски. |
| [`hw05-dynamic-array`](hw05-dynamic-array/) | Динамический массив | `SingleArray`, `VectorArray`, `FactorArray` | Сравнение трёх стратегий роста массива и их влияния на количество копирований. |
| [`hw06-sorting`](hw06-sorting/) | Сортировки | Bubble, insertion, shell, selection, heap, quick, merge | Учебный набор сортировок с демонстрацией работы и небольшими замерами времени. |
| [`hw09-external-sorting`](hw09-external-sorting/) | Внешняя сортировка | Сортировка данных, не помещающихся целиком в память | Модель сортировки через чанки и слияния поверх абстракции виртуального файла. |
| [`hw10-binary-search-tree`](hw10-binary-search-tree/) | Binary Search Tree | Вставка, поиск, удаление, обход дерева | Базовое BST с демонстрацией деградации при последовательной вставке. |
| [`hw12-avl-tree`](hw12-avl-tree/) | AVL Tree | Самобалансирующееся дерево поиска | Продолжение BST: вставки сопровождаются поворотами и поддержанием высоты дерева. |
| [`hw13-hash-table`](hw13-hash-table/) | Hash Table | Бакеты, коллизии, связные списки, rehash | Хэш-таблица с обработкой коллизий через списки и расширением по load factor. |
| [`hw17-topological-sort`](hw17-topological-sort/) | Топологическая сортировка | Ориентированные графы, DAG, матрица смежности | Алгоритм Демукрона раскладывает вершины графа по уровням зависимостей. |
| [`hw18-kruskal-mst`](hw18-kruskal-mst/) | Алгоритм Краскала | Минимальное остовное дерево | MST строится выбором минимальных рёбер с проверкой циклов через BFS. |
| [`hw19-dijkstra`](hw19-dijkstra/) | Алгоритм Дейкстры | Кратчайшие пути во взвешенном графе | Таблица стоимостей и родителей используется для поиска и восстановления кратчайшего пути. |
| [`hw22-string-search`](hw22-string-search/) | Поиск строки | Полный перебор, таблица сдвигов | Два варианта поиска подстроки, адаптированные под особенности строк Swift. |
| [`hw24-kmp`](hw24-kmp/) | КМП | Knuth-Morris-Pratt, таблица переходов | Паттерн предварительно превращается в автомат переходов, затем текст проходится одним сканом. |
| [`hw25-rle`](hw25-rle/) | Run-Length Encoding | Сжатие повторяющихся последовательностей | Простая реализация RLE с обработкой серий повторов и одиночных символов. |
| [`hw28-dynamic-programming`](hw28-dynamic-programming/) | Динамическое программирование | Максимальная сумма пути в треугольнике | Компактный bottom-up DP: оптимальные подрезультаты схлопываются от нижнего уровня к вершине. |
| [`hw31-bloom-filter`](hw31-bloom-filter/) | Bloom Filter | Вероятностная структура данных, хэш-функции | Минимальный Bloom filter с двумя хэш-функциями и демонстрацией ложноположительного ответа. |

## Как запустить

1. Открыть нужную папку с домашней работой.
2. Открыть файл `*.playground` в Xcode.
3. Запустить playground и посмотреть вывод в консоли или timeline.

Пример:

```bash
open hw24-kmp/kmp.playground
```

## Обзор домашних работ

### HW02. Счастливые билеты

**Папка:** [`hw02-lucky-tickets`](hw02-lucky-tickets/)  
**Код:** [`Alg.hw2.LuckyTickets.playground`](hw02-lucky-tickets/Alg.hw2.LuckyTickets.playground/)

Первая алгоритмическая работа: полный перебор чисел от `0` до `999_999` и подсчёт счастливых билетов. Для каждого числа сумма первых трёх цифр сравнивается с суммой последних трёх цифр.

**Комментарий:** базовый пример brute force-подхода. Код намеренно простой: основной акцент не на оптимизации, а на корректном обходе пространства вариантов.

#### Задание

<a href="hw02-lucky-tickets/readme.task.png">
  <img src="docs/previews/hw02_readme.task.png" alt="HW02 task" width="720">
</a>

#### Отчёт

<a href="hw02-lucky-tickets/readme.report.png">
  <img src="docs/previews/hw02_readme.report.png" alt="HW02 report" width="720">
</a>

### HW03. Fibonacci / возведение в степень / решето Эратосфена

**Папка:** [`hw03-fibonacci`](hw03-fibonacci/)  
**Код:** [`Fibonacci.playground`](hw03-fibonacci/Fibonacci.playground/)

В playground собраны несколько базовых упражнений: возведение числа в целую степень, итеративное и рекурсивное вычисление чисел Фибоначчи, а также подсчёт простых чисел через решето Эратосфена.

**Комментарий:** работа показывает переход от простых циклов к сравнению разных реализаций одной задачи. Особенно полезно смотреть рядом итеративный и рекурсивный Fibonacci: результат один, но вычислительная стоимость у подходов принципиально разная.

#### Задание

<a href="hw03-fibonacci/readme.task.png">
  <img src="docs/previews/hw03_readme.task.png" alt="HW03 task" width="720">
</a>

#### Отчёт

<a href="hw03-fibonacci/readme.report.png">
  <img src="docs/previews/hw03_readme.report.png" alt="HW03 report" width="720">
</a>

### HW04. Король, конь и битовые маски

**Папка:** [`hw04-king-and-knight`](hw04-king-and-knight/)  
**Код:** [`kingAndKnight.playground`](hw04-king-and-knight/kingAndKnight.playground/)

Задача про шахматную доску 8×8, представленную как `UInt64`. Позиция фигуры и возможные ходы кодируются битовыми масками. Для короля и коня отдельно используются маски краёв доски (`noA`, `noH`, `noAB`, `noGH`), чтобы битовые сдвиги не давали некорректные переходы через границы.

**Комментарий:** работа хорошо показывает, почему битовые представления удобны для компактных игровых досок: возможные ходы считаются набором сдвигов и масок, без явного обхода двумерного массива.

**Дополнительная заметка:** в [`readme.report.txt`](hw04-king-and-knight/readme.report.txt) сохранена ссылка на решение задачи [`LeetCode 191`](https://leetcode.com/problems/number-of-1-bits/) про подсчёт установленных битов:
[https://leetcode.com/problems/number-of-1-bits/solutions/1972706/SSS:-Simple-Swift-Solution-(4-different-approaches)/](https://leetcode.com/problems/number-of-1-bits/solutions/1972706/SSS:-Simple-Swift-Solution-(4-different-approaches)/)

#### Задание

<a href="hw04-king-and-knight/readme.task.png">
  <img src="docs/previews/hw04_readme.task.png" alt="HW04 task" width="720">
</a>

#### Отчёт

<a href="hw04-king-and-knight/readme.report.png">
  <img src="docs/previews/hw04_readme.report.png" alt="HW04 report" width="720">
</a>

### HW05. Динамический массив

**Папка:** [`hw05-dynamic-array`](hw05-dynamic-array/)  
**Код:** [`DinamicArray.playground`](hw05-dynamic-array/DinamicArray.playground/)

Реализованы три варианта динамического массива:

- `SingleArray` - расширение на один элемент;
- `VectorArray` - расширение фиксированным вектором;
- `FactorArray` - расширение с множителем.

В демонстрационном коде проверяются добавление элементов и вставки в начало, середину и конец.

**Комментарий:** работа показывает главный компромисс динамического массива: можно экономить память и часто копировать данные, а можно выделять память с запасом и реже делать дорогое расширение.

#### Отчёт

SingleArray:

<a href="hw05-dynamic-array/readme.report.singleArray.png">
  <img src="docs/previews/hw05_readme.report.singleArray.png" alt="HW05 SingleArray report" width="720">
</a>

VectorArray:

<a href="hw05-dynamic-array/readme.report.vectorArray.png">
  <img src="docs/previews/hw05_readme.report.vectorArray.png" alt="HW05 VectorArray report" width="720">
</a>

FactorArray:

<a href="hw05-dynamic-array/readme.report.factorArray.png">
  <img src="docs/previews/hw05_readme.report.factorArray.png" alt="HW05 FactorArray report" width="720">
</a>

### HW06. Сортировки

**Папка:** [`hw06-sorting`](hw06-sorting/)  
**Код:** [`Sorting.playground`](hw06-sorting/Sorting.playground/)

Реализован набор сортировок для элементов, соответствующих `Comparable`: bubble, insertion, shell, selection, heap, quick и merge. В playground сортируются числовые и строковые массивы, а затем запускается небольшой замер времени на массивах разного размера.

**Комментарий:** работа хорошо подходит как обзор базовых сортировок. В коде есть учебная заметка про binary insertion sort: бинарный поиск уменьшает число сравнений при поиске позиции вставки, но не убирает необходимость сдвигать элементы массива, поэтому общая сложность сортировки остаётся квадратичной.

#### Отчёт

<a href="hw06-sorting/readme.report.png">
  <img src="docs/previews/hw06_readme.report.png" alt="HW06 report" width="720">
</a>

### HW09. Внешняя сортировка

**Папка:** [`hw09-external-sorting`](hw09-external-sorting/)  
**Код:** [`OuterSorting.playground`](hw09-external-sorting/OuterSorting.playground/)

Работа моделирует внешнюю сортировку через `VirtualFileDataController`. Данные воспринимаются как последовательность, которую нельзя удобно целиком держать в памяти. Сначала выполняется предварительная сортировка чанков, затем последовательность разбивается на серии и сливается.

**Комментарий:** важная часть работы - не только сама сортировка, но и абстракция доступа к данным через `DataControllerProtocol`. Это делает решение похожим на работу с файлом, хотя фактически используется виртуальное хранилище.

#### Отчёт

<a href="hw09-external-sorting/readme.report.png">
  <img src="docs/previews/hw09_readme.report.png" alt="HW09 report" width="720">
</a>

### HW10. Binary Search Tree

**Папка:** [`hw10-binary-search-tree`](hw10-binary-search-tree/)  
**Код:** [`Alg.hw10.BST.playground`](hw10-binary-search-tree/Alg.hw10.BST.playground/)

Реализовано бинарное дерево поиска с операциями вставки, поиска и удаления. В playground есть ручная демонстрация на небольшом дереве, а затем сравнение сценариев со случайными и последовательными вставками.

**Комментарий:** работа показывает слабое место обычного BST: при последовательной вставке дерево может деградировать и начать вести себя как связный список. Именно эта проблема дальше мотивирует переход к AVL-дереву.

#### Отчёт

<a href="hw10-binary-search-tree/readme.report.png">
  <img src="docs/previews/hw10_readme.report.png" alt="HW10 report" width="720">
</a>

### HW12. AVL Tree

**Папка:** [`hw12-avl-tree`](hw12-avl-tree/)  
**Код:** [`Alg.hw12.AVLTree.playground`](hw12-avl-tree/Alg.hw12.AVLTree.playground/)

Реализовано AVL-дерево: у узлов хранится высота, вычисляется balance factor, а для восстановления баланса используются повороты `leftRotate`, `rightRotate`, `rightLeftRotate` и `leftRightRotate`.

**Комментарий:** это логичное продолжение BST. Последовательная вставка от `1` до `50` не превращает структуру в линейную цепочку, потому что дерево перебалансируется после вставок.

#### Отчёт

<a href="hw12-avl-tree/readme.report.png">
  <img src="docs/previews/hw12_readme.report.png" alt="HW12 report" width="720">
</a>

### HW13. Hash Table

**Папка:** [`hw13-hash-table`](hw13-hash-table/)  
**Код:** [`HashTable.playground`](hw13-hash-table/HashTable.playground/)

Реализована хэш-таблица с бакетами на связных списках. Есть операции добавления, обновления значения по существующему ключу, поиска и удаления. При превышении `loadFactor = 0.75` выполняется `rehash` с увеличением хранилища.

**Комментарий:** работа показывает практическую механику хэш-таблицы: индекс считается через `hashValue`, коллизии попадают в список внутри бакета, а расширение массива бакетов требует перераспределения уже добавленных элементов.

#### Задание

<a href="hw13-hash-table/readme.task.png">
  <img src="docs/previews/hw13_readme.task.png" alt="HW13 task" width="720">
</a>

#### Отчёт

<a href="hw13-hash-table/readme.report1.png">
  <img src="docs/previews/hw13_readme.report1.png" alt="HW13 report 1" width="720">
</a>

<a href="hw13-hash-table/readme.report2.png">
  <img src="docs/previews/hw13_readme.report2.png" alt="HW13 report 2" width="720">
</a>

### HW17. Топологическая сортировка

**Папка:** [`hw17-topological-sort`](hw17-topological-sort/)  
**Код:** [`Alg.hw17.TopologicalSort.playground`](hw17-topological-sort/Alg.hw17.TopologicalSort.playground/)  
**Дополнительный материал:** [`Топологическая сортировка`](<hw17-topological-sort/topological-sort.pdf>)

Реализована топологическая сортировка ориентированного ациклического графа. Граф переводится в матрицу смежности, после чего алгоритм последовательно находит вершины с нулевой входящей степенью, добавляет их на очередной уровень и удаляет исходящие рёбра.

**Комментарий:** результат возвращается не просто линейным списком, а массивом уровней. Это удобно для понимания зависимостей: вершины одного уровня можно выполнять независимо, а следующий уровень зависит от удаления предыдущего.

#### Задание

<a href="hw17-topological-sort/readme.task.png">
  <img src="docs/previews/hw17_readme.task.png" alt="HW17 task" width="720">
</a>

#### Пример

<a href="hw17-topological-sort/readme.example.png">
  <img src="docs/previews/hw17_readme.example.png" alt="HW17 example" width="720">
</a>

#### Иллюстрация алгоритма

<a href="hw17-topological-sort/topologicalSort.png">
  <img src="docs/previews/hw17_topologicalSort.png" alt="HW17 topological sort illustration" width="720">
</a>

#### Отчёт

<a href="hw17-topological-sort/readme.report.png">
  <img src="docs/previews/hw17_readme.report.png" alt="HW17 report" width="720">
</a>

### HW18. Алгоритм Краскала

**Папка:** [`hw18-kruskal-mst`](hw18-kruskal-mst/)  
**Код:** [`Alg.hw18.Kraskal.playground`](hw18-kruskal-mst/Alg.hw18.Kraskal.playground/)

Реализован алгоритм Краскала для построения минимального остовного дерева. Рёбра сортируются по весу, затем последовательно добавляются в результирующий граф, если не создают цикл. Проверка достижимости между концами ребра сделана через BFS.

**Комментарий:** работа демонстрирует базовую идею MST без отдельной структуры DSU/Union-Find. Для учебного примера BFS-проверка цикла читается проще, хотя для больших графов эффективнее использовать систему непересекающихся множеств.

**Примечание по переносу:** в исходном имени playground сохранено написание `Kraskal`, а папка названа нормализованно - `hw18-kruskal-mst`.

#### Отчёт

<a href="hw18-kruskal-mst/readme.report.png">
  <img src="docs/previews/hw18_readme.report.png" alt="HW18 report" width="720">
</a>

### HW19. Алгоритм Дейкстры

**Папка:** [`hw19-dijkstra`](hw19-dijkstra/)  
**Код:** [`Alg.hw19.Dijkstra.playground`](hw19-dijkstra/Alg.hw19.Dijkstra.playground/)  
**Дополнительный материал:** [`Графы - кратчайший путь`](<hw19-dijkstra/dijkstra-shortest-path.pdf>)

Реализован поиск кратчайшего пути во взвешенном графе. Для каждой вершины хранится текущая стоимость и родитель, затем выбирается ещё не обработанная вершина с минимальной стоимостью, обновляются соседи и в конце восстанавливается путь.

**Комментарий:** работа полезна как компактная ручная реализация Дейкстры. В коде хорошо видно разделение на инициализацию таблицы родителей, выбор минимальной вершины и обратное восстановление маршрута.

#### Задание

<a href="hw19-dijkstra/readme.task.png">
  <img src="docs/previews/hw19_readme.task.png" alt="HW19 task" width="720">
</a>

#### Отчёт

<a href="hw19-dijkstra/readme.report.png">
  <img src="docs/previews/hw19_readme.report.png" alt="HW19 report" width="720">
</a>

### HW22. Поиск строки

**Папка:** [`hw22-string-search`](hw22-string-search/)  
**Код:** [`FindMyString.playground`](hw22-string-search/FindMyString.playground/)

Реализованы два варианта поиска подстроки: полный перебор и вариант с таблицей сдвигов. Для упрощения индексации строки в Swift преобразуются в массивы `Character`.

**Комментарий:** работа фиксирует важную особенность Swift: строки не являются простой индексируемой последовательностью байтов или символов, поэтому для учебного алгоритма проще явно перейти к `[Character]`. Это делает сам алгоритм заметнее, а не прячет его за особенностями API строк.

#### Задание

<a href="hw22-string-search/readme.task.png">
  <img src="docs/previews/hw22_readme.task.png" alt="HW22 task" width="720">
</a>

#### Отчёт

<a href="hw22-string-search/readme.report.png">
  <img src="docs/previews/hw22_readme.report.png" alt="HW22 report 1" width="720">
</a>

<a href="hw22-string-search/readme.report2.png">
  <img src="docs/previews/hw22_readme.report2.png" alt="HW22 report 2" width="720">
</a>

### HW24. КМП

**Папка:** [`hw24-kmp`](hw24-kmp/)  
**Код:** [`kmp.playground`](hw24-kmp/kmp.playground/)

Работа посвящена поиску подстроки по мотивам алгоритма Knuth-Morris-Pratt. В реализации паттерн предварительно превращается в таблицу переходов: для каждой позиции и символа из алфавита паттерна вычисляется следующее состояние.

**Комментарий:** по сравнению с ручным поиском из HW22 здесь хорошо видна идея предварительной подготовки паттерна. После построения таблицы основной текст проходится одним сканом, без отката индекса назад по строке.

#### Отчёт

<a href="hw24-kmp/readme.report.png">
  <img src="docs/previews/hw24_readme.report.png" alt="HW24 report" width="720">
</a>

### HW25. Run-Length Encoding

**Папка:** [`hw25-rle`](hw25-rle/)  
**Код:** [`runLengthEncoding.playground`](hw25-rle/runLengthEncoding.playground/)

Реализовано простое RLE-сжатие. Повторяющиеся символы кодируются парой «количество + символ», а последовательности одиночных символов собираются отдельно. В демонстрации есть длинная строка с edge case на переполнение диапазона счётчика.

**Комментарий:** работа показывает, что даже простой алгоритм сжатия требует аккуратной обработки границ: длинные серии надо дробить, а одиночные символы выгоднее группировать отдельно, чтобы не раздувать результат.

#### Отчёт

<a href="hw25-rle/readme.report.png">
  <img src="docs/previews/hw25_readme.report.png" alt="HW25 report" width="720">
</a>

### HW28. Динамическое программирование

**Папка:** [`hw28-dynamic-programming`](hw28-dynamic-programming/)  
**Код:** [`dp.playground`](hw28-dynamic-programming/dp.playground/)

Реализована задача поиска максимальной суммы пути в числовом треугольнике. Алгоритм идёт снизу вверх: для каждого элемента берётся максимум из двух возможных продолжений на следующем уровне, после чего сумма записывается обратно в текущий уровень.

**Комментарий:** это компактный пример dynamic programming без лишней инфраструктуры. Вместо перебора всех путей решение переиспользует уже посчитанные оптимальные подрезультаты.

#### Отчёт

<a href="hw28-dynamic-programming/readme.report.png">
  <img src="docs/previews/hw28_readme.report.png" alt="HW28 report" width="720">
</a>

### HW31. Bloom Filter

**Папка:** [`hw31-bloom-filter`](hw31-bloom-filter/)  
**Код:** [`VerySimpleBloomFilter.playground`](hw31-bloom-filter/VerySimpleBloomFilter.playground/)

Реализован простой Bloom filter: битовое хранилище, набор хэш-функций и операции `insert` / `query`. В демонстрации используются две хэш-функции (`djb2` и `sdbm`) и маленький размер фильтра, чтобы наглядно получить коллизию.

**Комментарий:** ключевая идея хорошо отражена в комментарии к коду: `false` означает, что значения точно нет, а `true` означает только «может быть есть». На маленьком хранилище легко увидеть ложноположительное срабатывание.

#### Отчёт

<a href="hw31-bloom-filter/readme.report.png">
  <img src="docs/previews/hw31_readme.report.png" alt="HW31 report" width="720">
</a>

## Сертификат

<a href="docs/otus.dsa.2022.png">
  <img src="docs/otus.dsa.2022.png" alt="Сертификат OTUS по курсу Алгоритмы и структуры данных" width="720">
</a>
