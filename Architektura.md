# Model architektury

Wyróżnia się trzy warstwy aplikacji:
* Model - Interakcja pomiędzy kontrolerem a bazą danych
* Widok - odpowiada za tworzenie interfejsu graficznego jako strony internetowe
* Kontroler - deleguje sygnały otrzymane z widoku do odpowiednich funkcji modelu

# Wykorzystywane biblioteki i gotowe komponenty

* [Bootstrap](http://getbootstrap.com/) - biblioteka javascript służąca do kontroli skalowalności stron internetowych
* Java EE wersja 7.0
* JPA
* JSF
* HTML 5
* CSS 3
* JAVA DB
* JavaScript

# Model danych

Serwis internetowy korzysta z bazy danych zapisanej na dysku serwera aplikacji.

# Model testu

#### 1. Testowanie ręczne
* Unit testy
* Testy wydajnościowe
* Testy integralności

#### 2. Testowanie automatyczne
Proces automatyzacji testów oprzemy o:
* [Travis-CI](https://travis-ci.org/) - narzędzie do testowania programu,
* [Coveralls](https://coveralls.io/) - narzędzie do sprawdzenie pokrycia testami

#### 3. Serwis będzie testowany przez testerów nieuczestniczących bezpośrednio w projekcie.

# Problemy i ryzyka

* zostaną dodane w trakcie implementacji