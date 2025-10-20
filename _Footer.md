# # ``# Regular expression –(1)--> E-NFA / NFA –(2)--> DFA –(3)--> min DFA``
# # ``# 1)Thompson / Glushkov``
# # ``# 2)(Subset construction)``
# # ``# 3) Hopcroft / Brzozowski)``

# # ``# Алгоритм Томпсона (Thompson’s Construction)``
# # ``# - первая формальная публикация идеи построения ε-NFA из регулярных выражений.``
# # ``# [Programming Techniques: Regular expression search algorithm | Communications of the ACM](https://dl.acm.org/doi/10.1145/363347.363387)``
# # ``# -более понятное объяснение``
# # ``# [Thompson's construction - Wikipedia](https://en.wikipedia.org/wiki/Thompson%27s_construction)``

# # ``# Алгоритм Глушкова (Position Automaton / Glushkov construction)``
# # ``# -Построение NFA без ε-переходов напрямую из регулярного выражения.``
# # ``# -Использует позиции символов в выражении (отсюда “position automaton”).``
# # ``# V. M. Glushkov, “The abstract theory of automata”, Russian Math. Surveys, 16:5 (1961), 1–53``

# # ``# Построение DFA из NFA (Subset Construction)``
# # ``# -Формальное доказательство, что любой NFA можно преобразовать в эквивалентный DFA.``
# # ``# -Алгоритм строит множества состояний NFA как состояния DFA => "subset construction".``
# # ``# [Finite Automata and Their Decision Problems | IBM Journals & Magazine | IEEE Xplore](https://ieeexplore.ieee.org/document/5392601)``

# # ``# Hopcroft’s algorithm``
# # ``# -Разделяет состояния DFA на классы эквивалентности.``
# # ``# -Оптимальное по асимптотике решение: O(n log n).``

# # ``# Brzozowski’s algorithm ``
# # ``# -Минимизация через двойное обращение (реверс) DFA и построение по subset construction.``
# # ``# -Прост в реализации, но может быть экспоненциальным.``

# # ``# [DFA minimization - Wikipedia](https://en.wikipedia.org/wiki/DFA_minimization)``


# # ``# [Intro To Automata Theory, Languages And Computation, 2ed John E Hopcroft, Rajeev Motwani, Jeffrey D Ullman](https://dn790003.ca.archive.org/0/items/Hopcroft_Rajeev_Ullman-ItAtLnC2ed/Intro%20to%20Automata%20Theory%2C%20Languages%20and%20Computation%2C%202ed%20_%20John%20E%20Hopcroft%2C%20Rajeev%20Motwani%2C%20Jeffrey%20D%20Ullman_text.pdf)``
# # ``# Разделы 2.2–2.4, 4.6 — Томпсон, subset construction, минимизация.``