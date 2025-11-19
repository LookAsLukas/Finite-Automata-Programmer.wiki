## 1. Построение ε-NFA/NFA из регулярного выражения

### Алгоритм Томпсона
- Первая формальная публикация идеи построения ε-NFA из регулярных выражений
- Строит автомат с ε-переходами
- Рекурсивная конструкция на основе структуры выражения

- [Programming Techniques: Regular expression search algorithm | Communications of the ACM](https://dl.acm.org/doi/10.1145/363347.363387)
- [Thompson's construction - Wikipedia](https://en.wikipedia.org/wiki/Thompson%27s_construction)

### Алгоритм Глушкова
- Построение NFA без ε-переходов напрямую из регулярного выражения
- Использует позиции символов в выражении
- Более компактные автоматы по сравнению с конструкцией Томпсона

- Glushkov V. M., "The abstract theory of automata", Russian Math. Surveys, 16:5 (1961), 1–53

## 2. Построение DFA из NFA

**Алгоритм:** Subset Construction
- Каждое состояние DFA соответствует множеству состояний NFA
- Алгоритм строит все достижимые множества состояний NFA
- Детерминизация устраняет неоднозначность переходов

- [Finite Automata and Their Decision Problems | IBM Journals & Magazine | IEEE Xplore](https://ieeexplore.ieee.org/document/5392601)

## 3. Минимизация DFA

### Алгоритм Хопкрофта
- Разделяет состояния DFA на классы эквивалентности
- Оптимальная асимптотическая сложность: O(n*logn)
- Наиболее эффективный алгоритм на практике

### Алгоритм Бржозовского
- Минимизация через двойное обращение (реверс) DFA
- Прост в реализации
- Может иметь экспоненциальную сложность в худшем случае

- [DFA minimization - Wikipedia](https://en.wikipedia.org/wiki/DFA_minimization)

**Общие ресурсы:**

- [Intro To Automata Theory, Languages And Computation, 2ed - Hopcroft, Motwani, Ullman](https://dn790003.ca.archive.org/0/items/Hopcroft_Rajeev_Ullman-ItAtLnC2ed/Intro%20to%20Automata%20Theory%2C%20Languages%20and%20Computation%2C%202ed%20_%20John%20E%20Hopcroft%2C%20Rajeev%20Motwani%2C%20Jeffrey%20D%20Ullman_text.pdf)
Разделы 2.2–2.4, 4.6 — Томпсон, subset construction, минимизация.

## 4. Отрисовка графа
- https://tikz.dev/gd-overview
- https://www.graphviz.org/
- https://coderivers.org/blog/graphviz-python/
- https://github.com/pygraphviz/pygraphviz?ysclid=mi5c6muuou859231319

Graphviz — это система визуализации графов, которая автоматически преобразует текстовое описание структуры графа в изображение.
Граф обычно задаётся в виде набора вершин и рёбер, что позволяет описывать отношения между объектами в компактной форме.
Python-библиотека `graphviz` служит интерфейсом, передающим это описание внутреннему движку Graphviz.
Процесс визуализации включает чтение структуры графа, построение абстрактной модели и генерацию формата DOT.
Движок Graphviz применяет алгоритмы раскладки, определяя координаты вершин и форму рёбер для повышения читаемости.
Затем структура графа рендерится в различные форматы, такие как PNG, SVG или PDF.
Такой подход позволяет быстро получать наглядные изображения графов без ручного размещения элементов.
