# Analiza przejazdów Ubera

Projekt analityczny w Pythonie, którego celem jest eksploracja i wizualizacja danych dotyczących przejazdów Ubera. Analiza ma na celu odkrycie wzorców w danych i dostarczenie wniosków biznesowych.

### Pytania analityczne

Projekt odpowiada na następujące pytania:

-   W które dni tygodnia i w jakich godzinach jest największe zapotrzebowanie na przejazdy?
-   Jakie są najpopularniejsze miejsca początkowe i docelowe?
-   Jaka jest średnia wartość i odległość przejazdu?

### Użyte narzędzia

-   Python
-   Pandas (do manipulacji danymi)
-   Matplotlib/Seaborn (do wizualizacji danych)

### Kroki analizy

1.  Wczytanie i wstępna eksploracja danych.
2.  Czyszczenie i przygotowanie danych (np. konwersja typów danych, obsługa brakujących wartości).
3.  Analiza danych.
4.  Wizualizacja danych w celu przedstawienia wniosków.
5.  Podsumowanie i wnioski biznesowe.

---

### **Główne wnioski z analizy przejazdów**

-   **Rozkład godzinowy:** Analiza wykazała, że liczba przejazdów w ciągu dnia jest nienaturalnie stała. Brak wyraźnych szczytów w godzinach porannych i popołudniowych, a także brak zwiększonego ruchu w weekendowe noce, wskazuje na syntetyczny charakter danych.
-   **Rozkład tygodniowy:** Największe zapotrzebowanie na przejazdy zaobserwowano w poniedziałki, soboty i środy. Z kolei najmniejszy ruch występował w czwartki i piątki. Jest to zaskakujące, ponieważ w rzeczywistości popyt na przejazdy jest zazwyczaj najwyższy w piątki.
-   **Najpopularniejsze miejsca początkowe:** Najpopularniejszymi miejscami odbioru były: Khandsa (949), Barakhamba Road (946), Saket (931).
-   **Najpopularniejsze miejsca docelowe:** Najpopularniejszymi miejscami docelowymi były: Ashram (936), Basai Dhankot (917), Lok Kalyan Marg (916).
-   **Wartości przejazdów:** Średnia wartość przejazdów wynosiła 508,30 INR (dane pochodzą z Indii wiec wnioskuje, że ceny są w Rupiach Indyjskich), natomiast mediana wyniosła 414 INR. Minimalna wartość przejazdu to 50 INR, a maksymalna wyniosła 4277 INR.
-   **Odległość przejazdów:** Średnia odległość przejazdu wyniosła 24,64 km, mediana odległości wyniosła 23,72 wiec jest bardzo zbliżona do śrendiej wartości. Najkrótszy przejazd to 1km, a najdłuższy wyniósł 50km.
