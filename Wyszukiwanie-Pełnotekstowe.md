Wyszukiwanie pełnotekstowe jest jednym z działów dzieidzny 'wyszukiwania informacji'
Polecana literatura do rozszerznia wiedzy to ksiażka  [Introduction to Information Retrieval](https://nlp.stanford.edu/IR-book/)

plan na zajęcia:
1. Rozpakuj z poniższego repozytorium zrzut z gazety pravda.ru z czasu rozpoczęcia okupacji Rosji na Ukrainie
2. Stwórz indeks do wyszukiwania pełnotekstowego w narzędziu [Apache Lucene](http://lucene.apache.org/)
2.1 stwórz następujące pola: title, body, date, category dla dokumentu
3. Przy użyciu narzędzia [luke](https://github.com/DmitryKey/luke/releases/tag/luke-swing-7.5.0) dokonaj inspekcji indeksu, który właśnie został stworzony
4. Zmodyfikuj indeksacje w taki sposób aby wyszukiwanie słów w tytule byłow 'ważniejsze'
5. Stwórz zapytanie, które zwróci wszystkie dokumenty zawierające słowo invasion oraz Ukraine w dowolym polu
6. Stwórz zapytanie, które zwróci wszystkie dokumenty zawierające słowo invasion lub war lub opression
7. Stwórz zapytanie, które zwróci wszystkie dokumenty zawierajace słowo dowolne ze słów invasion lub war lub opression i ukraine które są w odległości od siebie nie dalszej niż trzy słowa
8. Stwórz zapytanie, które zwróci wszystkie dokumenty ze słowem Ukraine w pierwszym tygodniu po inwazji


