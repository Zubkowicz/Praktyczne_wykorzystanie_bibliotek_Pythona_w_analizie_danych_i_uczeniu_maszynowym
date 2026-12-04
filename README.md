<h1 align="center"> Predykcja dochodów </h1>
<div align="center">
    <a href="https://github.com/Zubkowicz/Praktyczne_wykorzystanie_bibliotek_Pythona_w_analizie_danych_i_uczeniu_maszynowym/blob/main/README.md"><img src="https://img.shields.io/badge/lang-pl-green.svg"></a>
    <a href="https://github.com/Zubkowicz/Praktyczne_wykorzystanie_bibliotek_Pythona_w_analizie_danych_i_uczeniu_maszynowym/blob/main/README.en.md"><img src="https://img.shields.io/badge/lang-en-red.svg"></a>
</div>

Projekt klasyfikacji binarnej wykonany na danych spisowych _UCI Adult_. Model ma za zadanie przewidzieć roczny dochód powyżej lub poniżej 50 000 USD na podstawie cech demograficznych i zawodowych.

## Spis Treści 
* [Zamysł Projektu](https://github.com/Zubkowicz/Praktyczne_wykorzystanie_bibliotek_Pythona_w_analizie_danych_i_uczeniu_maszynowym#zamys%C5%82-projektu)
* [Analizowane Dane](https://github.com/Zubkowicz/Praktyczne_wykorzystanie_bibliotek_Pythona_w_analizie_danych_i_uczeniu_maszynowym#analizowane-dane)
* [Główne Etapy Analizy](https://github.com/Zubkowicz/Praktyczne_wykorzystanie_bibliotek_Pythona_w_analizie_danych_i_uczeniu_maszynowym#g%C5%82%C3%B3wne-etapy-analizy)
    - [Czyszczenie Danych](https://github.com/Zubkowicz/Praktyczne_wykorzystanie_bibliotek_Pythona_w_analizie_danych_i_uczeniu_maszynowym#czyszczenie-danych)
    - [Analiza Danych](https://github.com/Zubkowicz/Praktyczne_wykorzystanie_bibliotek_Pythona_w_analizie_danych_i_uczeniu_maszynowym#analiza-danych)
    - [Budowa Modelu Predykcyjnego](https://github.com/Zubkowicz/Praktyczne_wykorzystanie_bibliotek_Pythona_w_analizie_danych_i_uczeniu_maszynowym#budowa-modelu-predykcyjnego)
* [Wykorzystane Technologie i Biblioteki](https://github.com/Zubkowicz/Praktyczne_wykorzystanie_bibliotek_Pythona_w_analizie_danych_i_uczeniu_maszynowym#wykorzystane-technologie-i-biblioteki)
* [Autorzy](https://github.com/Zubkowicz/Praktyczne_wykorzystanie_bibliotek_Pythona_w_analizie_danych_i_uczeniu_maszynowym#wykorzystane-technologie-i-biblioteki)

## Zamysł Projektu
Głównym założeniem projektu było zbudowanie modelu uczenia maszynowego do klasyfikacji binarnej, którego zadaniem jest przewidywanie, czy roczny dochód danej osoby przekracza 50 000 USD. Decyzja jest podejmowana na podstawie cech demograficznych oraz zawodowych zawartych w danych spisowych _UCI Adult_.  
Wykorzystywany zbiór danych był niezrównoważony, co pozwoliło nam na głębszą eksplorację algorytmów używanych w uczeniu maszynowym. Porównaliśmy ze sobą różne sposoby takie jak regresja logistyczna, lasy losowe czy SVM i wybraliśmy ten, które osiągał najlepsze wyniki. 
Poprawnie zbudowany model pozwala zbadać wpływ czynników takich jak wiek, płeć, wykształcenie czy status zawodowy na poziom zarobków.
Oprócz tego, może być również wykorzystywany w celu biznesowym np. przy segmentacji klientów pod kątem produktów premium w marketingu lub jako wsparcie do scoringu kredytowego w bankowości.


## Analizowane Dane

## Główne Etapy Analizy
### Czyszczenie Danych
Budowanie modelu rozpoczęliśmy od oczyszczenia danych. W bazie wszystkie braki danych zostały oznaczone znakiem `?` - przy wczytywaniu danych zapewniliśmy, że symbol zostanie zastąpiony wartością `NULL`.  
W następnym kroku przeanalizowaliśmy ilośc braków w danych kolumnach. Występowały one w trzech kategoriach - `workclass`, `occupation` oraz `native-country`. Ponieważ zbiór zawierał dużą ilość rekordów, a w znalezionych kolumnach braki były mniejsze niż 6%, usunięcie rekordów zawierających wartości `NULL` nie będzie mieć negatywnego wpływu na moc statystyczną modelów.
 
### Analiza Danych
### Budowa Modelu Predykcyjnego

## Wykorzystane Technologie i Biblioteki


## Autorzy
* [Adamczyk Klaudia](https://github.com/admczyk)
* [Latoszek Oliwia](https://github.com/olivvia373)
* [Zubkowicz Gabrysia](https://github.com/Zubkowicz)
