## US 1
**Jako:** Niezarejestrowany użytkownik.

**Chcę:** Zarejestrować się w serwisie.

**Aby:** Mieć możliwość logowania się potwierdzając swoją tożsamość.
***
**Warunki początkowe**

Użytkownik nie posiada zarejestrowanego konta w serwisie.

**Częstotliwość wykonania**

Użytkownik rejestruje koto tylko raz.

**Wyzwalacz**

Kliknięcie przycisku do rejestracji nowego użytkownika.

**Warunki końcowe**

W bazie danych systemu istnieje wpis o nowym użytkowniku.


## US 2
**Jako:** Niezalogowany użytkownik użytkownik.

**Chcę:** Zalogować się w serwisie.

**Aby:** Mieć możliwość zapisania się na wydarzenie.
***
**Warunki początkowe**

Użytkownik posiada zarejestrowane konto w serwisie i nie jest zalogowany.

**Częstotliwość wykonania**

Użytkownik loguje się raz podczas sesji http.

**Wyzwalacz**

Wypełnienie pól formularza logowania i potwierdzenie wysłania danych do weryfikacji.

**Warunki końcowe**

Serwer aplikacyjny zapisuje w sesji informację o statusie rozpoznania użytkownika.

## US 3
**Jako:** Zalogowany użytkownik.

**Chcę:** Zapisać się na wydarzenie.

**Aby:** Móc w nim uczestniczyć.
***
**Warunki początkowe**

Zalogowany użytkownik jest nie zapisany na konkretne wydarzenie.

**Częstotliwość wykonania**

Za każdym razem, gdy użytkownik zalogowany chce się zapisać na wydarzenie.

**Wyzwalacz**

Kliknięcie przycisku dołączenia do wydarzenia.

**Warunki końcowe**

Użytkownik jest zapisany na wydarzenie.

## US 4
**Jako:** Użytkownik serwisu (niezarejestrowany, niezalogowany, zalogowany, organizator, administrator).

**Chcę:** Przeglądać wszystkie wydarzenia.

**Aby:** Poznać ofertę organizatorów.
***
**Warunki początkowe**

Wydarzenia nie są wyświetlone.

**Częstotliwość wykonania**

Zawsze gdy użytkownik chce zobaczyć dostępne wydarzenia.

**Wyzwalacz**

Wejście na stronę z listą wydarzeń.

**Warunki końcowe**

Wyświetlone są wszystkie wydarzenia.

## US 5
**Jako:** Organizator.

**Chcę:** Odpowiedzieć na komentarz użytkownika.

**Aby:** Odnieść się do jego treści.
***
**Warunki początkowe**

Użytkownik wystawił słowny komentarz do wydarzenia.

**Częstotliwość wykonania**

Zależna od jakości oraz wielkości danego wydarzenia.

**Wyzwalacz**

Przycisk koło danego komentarza komentarza.

**Warunki końcowe**

Komentarz organizatora znajduje się pod konkretnym komentarzem użytkownika i jest dostępny dla wszystkich innych użytkowników serwisu.

## US 6
**Jako:** Zalogowany użytkownik - organizator.

**Chcę:** Utworzyć nowe płatne wydarzenie.

**Aby:** Umożliwić zapisy na wydarzenie.
***
**Warunki początkowe**

Organizator nie posiada podobnego wydarzenia przypisanego do swojego konta.

**Częstotliwość wykonania**

Zależna od aktywności organizatora.

**Wyzwalacz**

Przycisk w panelu sterowania organizatora.

**Warunki końcowe**

Strona z nowym wydarzeniem jest dostępna dla wszystkich użytkowników serwisu.

## US 7
**Jako:** Zalogowany użytkownik - osoba prywatna.

**Chcę:** Zawsze wystawiać darmowe wydarzenia prywatne.

**Aby:** Umożliwić zapisy na wydarzenie.
***
**Warunki początkowe**

Użytkownik nie posiada podobnego wydarzenia przypisanego do swojego konta.

**Częstotliwość wykonania**

Zależna od aktywności użytkownika.

**Wyzwalacz**

Przycisk w panelu sterowania użytkownika.

**Warunki końcowe**

Strona z nowym wydarzeniem jest dostępna dla wybranych użytkowników serwisu.

## US 8
**Jako:** Zalogowany użytkownik prywatny.

**Chcę:** Zapłacić za wydarzenie płatne.

**Aby:** Dostać potwierdzenie od organizatora.
***
**Warunki początkowe**

Użytkownik prywatny wyraził chęć wzięcia udziału w płatnym wydarzeniu, ale jego uczestnictwo jeszcze nie jest potwierdzone płatnością za wydarzenie.

**Częstotliwość wykonania**

Zawsze gdy użytkownik prywatny che potwierdzić swój udział w płatnym wydarzeniu.

**Wyzwalacz**

Kliknięcie przycisku przenoszącego użytkownika do strony firmy zajmującej się obsługą płatności.

**Warunki końcowe**

Płatność jest potwierdzona, użytkownik ma zarezerwowane miejsce na wydarzenie.

## US 9
**Jako:** Użytkownik serwisu.

**Chcę:** Definiować filtry wyświetlanych wydarzeń.

**Aby:** Zobaczyć tylko interesujące mnie wydarzenia.
***

**Częstotliwość wykonania**

Zależna od użytkownika.

**Wyzwalacz**

Kliknięcie przycisku definiowania filtru dla listy wydarzeń.

**Warunki końcowe**

Lista wyświetlanych wydarzeń zawiera tylko te pasujące do reguł filtru.

## US 10
**Jako:** Zalogowany użytkownik, który wziął udział bądź potwierdził chęć udziału w wydarzeniu, które zostało odwołane.

**Chcę:** Ocenić wydarzenie.

**Aby:** Zachęcić/zniechęcić innych użytkowników do uczestnictwa w imprezach danego organizatora.
***
**Warunki początkowe**

Użytkownik wziął udział w wydarzeniu, bądź wydarzenie zostało odwołane przez organizatora.

**Częstotliwość wykonania**

Gdy użytkownik chce wyrazić swoją opinię na temat organizatora.

**Wyzwalacz**

Kliknięcie przycisku oceń organizatora.

**Warunki końcowe**

Opinia użytkownika na temat organizatora jest zapisana.

## US 11
**Jako:** Administrator

**Chcę:** Blokować konta użytkowników.

**Aby:** Zapobiec nieodpowiedniemu wykorzystywania serwisu zgodnie z zasadami przyjętymi w regulaminie serwisu.
***
**Warunki początkowe**

Użytkownik, którego administrator chce zablokować znajduje się jako zapis w bazie danych serwisu.

**Częstotliwość wykonania**

Zależna od użytkowników i administratorów.

**Wyzwalacz**

Wybranie odpowiedniej opcji z panelu sterowania administratora.

**Warunki końcowe**

Użytkownik zablokowany nie może podejmować żadnych działań związanych ze swoim kontem w serwisie.

## US 12
**Jako:** Administrator

**Chcę:** Potwierdzić rejestracje organizatora - osoby publicznej.

**Aby:** Zapobiec tworzeniu fikcyjnych kont organizatorów.
***
**Warunki początkowe**

Wypełniony formularz rejestracyjny jest widoczny dla administratora.

**Częstotliwość wykonania**

Zależna od popularności serwisu.

**Wyzwalacz**

Wybranie zakładki z listą niezatwierdzonych formularzy rejestracyjnych.

**Warunki końcowe**

Administrator podejmuje decyzję, czy należy zatwierdzić rejestrację nowego organizatora w bazie danych.

## US 13
**Jako:** Administrator

**Chcę:** Usuwać komentarze użytkowników.

**Aby:** Cenzurować komentarze użytkowników.
***
**Warunki początkowe**

Użytkownik napisał komentarz słowny do wydarzenia.

**Częstotliwość wykonania**

Zależna od użytkowników serwisu.

**Wyzwalacz**

Naciśnięcie przycisku usunięcia przy liście komentarzy.

**Warunki końcowe**

Wybrany komentarz nie jest widoczny dla użytkowników serwisu.

## US 14
**Jako:** Użytkownik będący osobą prywatną.

**Chcę:** Zrezygnować z wydarzenia płatnego przed upływem terminu rezygnacji (termin ten ustalony jest przez organizatora).

**Aby:** Otrzymać zwrot pieniędzy za bilet.
***
**Warunki początkowe**

Użytkownik zapłacił za bilet.

**Częstotliwość wykonania**

Zawsze gdy użytkownik ma bilet na płatne wydarzenie, ale chce zrezygnować.

**Wyzwalacz**

Kliknięcie przycisku rezygnacji z wydarzenia.

**Warunki końcowe**

Użytkownik nie bierze udziału w wydarzeniu.

## US 15
**Jako:** Zalogowany użytkownik (osoba prywatna, publiczna).

**Chcę:** Odwołać bezpłatne wydarzenie.

**Aby:** Zapisani użytkownicy na wydarzenie dostali powiadomienie mailowe.
***
**Warunki początkowe**

Użytkownicy są zapisani na wydarzenie bezpłatne, a organizator chce je odwołać.

**Częstotliwość wykonania**

Zawsze gdy organizator chce odwołać bezpłatne wydarzenie.

**Wyzwalacz**

Kliknięcie przycisku odwołania wydarzenia.

**Warunki końcowe**

Wydarzenie zostało odwołane, zapisanie na nie użytkownicy dostali powiadomienia o tym.

## US 16
**Jako:** Zalogowany użytkownik (osoba publiczna).

**Chcę:** Anulować istniejące wydarzenie.

**Aby:** Powiadomić użytkowników o odwołaniu wydarzenia oraz uzyskać informację potrzebne do zwrotów przelewów.
***
**Warunki początkowe**

Organizator posiada przypisane do siebie wydarzenie, które chce anulować.

**Częstotliwość wykonania**

Zależne od organizatora. Rzadko.

**Wyzwalacz**

Kliknięcie przycisku odwołania wydarzenia.

**Warunki końcowe**

Wydarzenie zostało odwołane, zapisanie na nie użytkownicy dostali powiadomienia o tym.

## US 17
**Jako:** Zalogowana osoba prywatna.

**Chcę:** Zmienić status swojego konta na pozwalające dodawać płatne wydarzenia.

**Aby:** Otrzymać pieniądze za płatne wydarzenia.
***
**Warunki początkowe**

Użytkownik posiada konto, które nie posiada informacji potrzebnych do zapłacenia mu za wydarzenie.

**Częstotliwość wykonania**

Zawsze gdy użytkownik prywatny chce zacząć organizować płatne wydarzenia.

**Wyzwalacz**

Kliknięcie przycisku zapisującego wymagane informacje w profilu użytkownika.

**Warunki końcowe**

Użytkownik posiada konto pozwalające na dodawanie płatnych wydarzeń.

## US 18
**Jako:** Zalogowany organizator wydarzenia.

**Chcę:** Wysłać prośbę o unieważnienie oceny/komentarza do użytkownika.

**Aby:** Poprawić ocenę ogólną organizatora.
***
**Warunki początkowe**

Organizator posiada ocenę/komentarz od użytkownika, który chce unieważnić.

**Częstotliwość wykonania**

Zawsze gdy organizator chce unieważnienia oceny/komentarza.

**Wyzwalacz**

Kliknięcie przycisku wysyłającego prośbę o unieważnienie oceny/komentarza.

**Warunki końcowe**

Użytkownik, który wystawił ocenę/komentarz dostaje prośbę o unieważnienie go.

## US 19
**Jako:** Zalogowany użytkownik, który nie odzyskał pieniędzy w terminie, które organizator jest zobowiązany mu oddać.

**Chcę:** Uzyskać kontakt do administratora systemu.

**Aby:** Napisać wiadomość ze zgłoszeniem naruszenia regulaminu (wypełnienie odpowiedniego formularza).
***
**Warunki początkowe**

Użytkownik nie dostał zwrotu pieniędzy od organizatora w wyznaczonym terminie.

**Częstotliwość wykonania**

Zawsze gdy użytkownik chce zgłosić fakt, że organizator nie zwrócił mu pieniędzy.

**Wyzwalacz**

Wypełnienie odpowiedniego formularza i kliknięcie przycisku wysłania.

**Warunki końcowe**

Administrator dostaje odpowiednią wiadomość.

# [Wymagania funkcjonalne : przypadki użycia](https://github.com/PatrykLesiak/Gathering/wiki/Wymagania-funkcjonalne-:-przypadki-u%C5%BCycia)