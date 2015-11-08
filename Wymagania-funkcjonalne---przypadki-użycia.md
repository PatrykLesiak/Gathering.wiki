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
**Jako: ** 
**Chcę: ** 
**Aby: ** 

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