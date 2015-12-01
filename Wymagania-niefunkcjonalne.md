# Wymagania względem projektu

* Termin zakończenie projektu 31.01.2016r.
* Terminarz zakończenia poszczególnych etapów pracy (zgodny z umieszczonym we [wprowadzeniu](https://github.com/PatrykLesiak/Gathering/wiki/Wprowadzenie))

# Reguły biznesowe

#### Obowiązujące prawo dotyczące ochrony danych osobowych:
Konieczność stosowania ustawy z dnia 29 sierpnia 1997 r. o ochronie danych osobowych jest przerzucona na odbiorcę produktu - organizatora (tj. hotel, biuro podróży itd.)

#### Dla biur podróży:
Obecnie uczestnicy wyjazdów (w tym zagranicznych) organizowanych przez biura podróży zmuszeni są zabrać ze sobą dodatkową ilość gotówki w lokalnej walucie, którą pierwszego lub drugiego dnia opłacają wycieczki fakultatywne poprzez przekazanie gotówki rezydentom oraz wpisanie się na listę.

Nasz system zapewnia brak konieczności posiadania przy sobie gotówki w trakcie wycieczek oraz zapewnia automatyzację procesu zapisu. Nie jest wymagana obecność rezydenta.

# Ograniczenia implementacji

* nie są brane pod uwagę rozwiązania płatne dla projektów komercyjnych

ograniczenia wybranych technologii:

* Java EE wersja 7.0
* HTML 5
* CSS 3
* JAVA DB
* JavaScript

# Dostępność, wydajność, niezawodność

Aplikacja webowa będzie dostępna przez dowolną przeglądarkę internetową, co zwiększa dostępność rozwiązania do maksimum. System będzie w stanie obsłużyć wielu użytkowników jednocześnie, przy jednoczesnym ograniczeniu do maksymalnej prędkości łącza. Dokładna ilość operacji przeprowadzanych w jednym momencie nie została jeszcze określona.

# Użyteczność

* nasz produkt będzie skracał czas przygotowania wydarzenia przez organizatora poprzez szereg funkcjonalności oraz ułatwiał zwykłym użytkownikom możliwość znalezienia interesującego ich wydarzenia oraz wzięcie w nim udziału, co będzie przekładało się na satysfakcję
* ograniczenie błędów implementacyjnych do minimum,
* system będzie bardzo prosty w obsłudze,
* cykliczny powrót do korzystania z naszego produktu (np. co wakacje),
* efektywność pod względem wyglądu i możliwości.

# Dokumentacja

* instrukcja obsługi systemu dla osób chcących się zapisać na wydarzenia oraz organizatorów,
* dokumentacja analityczna systemu (produkt analizy biznesowej, zawiera procesy biznesowe, wymagania funkcjonalne i niefunkcjonalne),
* dokumentacja architektury systemu,
* samodokumentujący się kod (taki, którego obiekty i wywoływane na nich metody czyta się jak poprawnie gramatyczne zdania, dzięki czemu programista nie musi się zastanawiać co dana metoda robi).

# Utrzymanie systemu

W przypadku produktu spersonalizowanego wsparcie dla klientów będzie udzielane przez okres dziesięciu lat od daty wdrożenia. Natomiast w przypadku zwykłej wersji aplikacji wsparcie to będzie udzielane przez cały okres istnienia jej na rynku.

# Problemy i ryzyka

* istnieje mała szansa na powstanie podobnego systemu przed ukończeniem prac nad naszym systemem,
* zdecydowanie większe prawdopodobieństwo istnieje na powstanie kolejnych konkurencyjnych produktów po uruchomieniu naszego
* konieczność przetrzymywania w bazie danych osobowych stwarza duże prawdopodobieństwo ataku hakerów chcących wykraść dane użytkowników,
* konieczność używania zewnętrznych systemów płatniczych.
