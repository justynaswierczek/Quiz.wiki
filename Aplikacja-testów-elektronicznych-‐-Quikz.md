<div align="center">

# Dokumentacja Projektu Quikz

</div>

## 1. Charakterystyka oprogramowania
### a. Nazwa skrócona: Quikz
### b. Nazwa pełna: Aplikacja testów elektronicznych - Quikz
### c. Krótki opis ze wskazaniem celów:
Quikz to aplikacja umożliwiająca tworzenie, zarządzanie i rozwiązywanie testów online. Celem aplikacji jest ułatwienie procesu tworzenia i przeprowadzania testów, zapewniając użytkownikom narzędzia do łatwego tworzenia pytań, zarządzania testami oraz przeglądania wyników.

## 2. Prawa autorskie
### a. Autorzy: 
- Wiktor Granica
- Justyna Świerczek
- Zosia Wrzesińska

### b. Warunki licencyjne do oprogramowania:
MIT License

Copyright (c) 2024 Justyna Świerczek, Zofia Wrzesińska, Wiktor Granica

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
## 3. Specyfikacja wymagań
| ID   | Nazwa                                      | Opis                                                                                          | Priorytet  | Kategoria     |
|------|--------------------------------------------|-----------------------------------------------------------------------------------------------|------------|---------------|
| 1.A  | Rejestracja i logowanie użytkownika        | Umożliwienie użytkownikowi zarejestrowania się i zalogowania w systemie.                      | Wymagane   | Funkcjonalne  |
| 1.B  | Weryfikacja danych użytkownika             | Weryfikacja poprawności wprowadzonych danych podczas rejestracji.                             | Wymagane   | Funkcjonalne  |
| 1.C  | Resetowanie hasła użytkownika              | Zapewnienie możliwości zresetowania zapomnianego hasła przez użytkownika.                      | Opcjonalne | Funkcjonalne  |
| 1.D  | Wylogowanie użytkownika                    | Umożliwienie użytkownikowi wylogowania się z systemu.                                         | Wymagane   | Funkcjonalne  |
| 2.A  | Rozpoczęcie testów elektronicznych         | Zapewnienie użytkownikowi możliwości rozpoczęcia testów.                                      | Wymagane   | Funkcjonalne  |
| 2.B  | Tworzenie testów elektronicznych           | Umożliwienie użytkownikowi tworzenia nowych testów.                                           | Wymagane   | Funkcjonalne  |
| 2.C  | Dodawanie pytań do testów elektronicznych  | Pozwolenie użytkownikowi na dodawanie pytań do istniejących testów.                           | Przydatne  | Funkcjonalne  |
| 2.D  | Przeglądanie innych quizów                 | Umożliwienie użytkownikowi przeglądania innych dostępnych quizów.                             | Przydatne  | Funkcjonalne  |
| 3.A  | Zapisywanie odpowiedzi użytkownika         | Zapewnienie możliwości zapisywania odpowiedzi użytkownika w trakcie testu.                    | Wymagane   | Funkcjonalne  |
| 3.B  | Powrót do poprzednich pytań                | Umożliwienie użytkownikowi powrotu do poprzednich pytań podczas testu.                        | Przydatne  | Funkcjonalne  |
| 3.C  | Przeglądanie wyników użytkownika           | Umożliwienie użytkownikowi przeglądania swoich wyników z testów.                              | Przydatne  | Funkcjonalne  |
| 4.A  | Założenie i przyłączenie bazy danych       | Utworzenie bazy danych i jej integracja z projektem.                                          | Wymagane   | Niefunkcjonalne|
| 4.B  | Dostosowanie bazy danych                   | Dostosowanie struktury bazy danych pod potrzeby i wymagania projektu.                         | Wymagane   | Niefunkcjonalne|

## 4. Architektura systemu/oprogramowania
### a. Architektura rozwoju - stos technologiczny

- **Python**:
  - Wszechstronny, wysokopoziomowy język programowania.
  - Znany z prostoty i czytelności składni.
  - Używany w różnych dziedzinach, od aplikacji webowych po analizę danych.

- **Pycharm**:
  - Zaawansowane zintegrowane środowisko programistyczne (IDE) dla Pythona.
  - Oferuje automatyczne uzupełnianie kodu, debugowanie, kontrolę wersji.
  - Wsparcie dla frameworków webowych jak Django.

- **GitHub**:
  - Platforma hostingowa dla projektów programistycznych używająca Git.
  - Umożliwia współpracę między programistami, śledzenie zmian w kodzie.
  - Zarządzanie wersjami i hostowanie kodu źródłowego.

- **Django**:
  - Wysokopoziomowy framework webowy napisany w Pythonie.
  - Szybkie tworzenie bezpiecznych i skalowalnych aplikacji webowych.
  - Oferuje wbudowane rozwiązania dla zarządzania użytkownikami, sesjami, formularzami.

- **Frontend**:
  - **HTML**:
    - Podstawowy język do tworzenia struktur stron internetowych.
    - Definiowanie elementów jak nagłówki, akapity, linki, obrazy.
  - **CSS**:
    - Język do opisywania wyglądu i formatowania dokumentów HTML.
    - Stylizacja stron internetowych poprzez kolory, czcionki, układ.

- **Biblioteki i narzędzia**:
  - **Bootstrap**:
    - Popularny framework CSS.
    - Tworzenie responsywnych i estetycznych stron internetowych.
    - Gotowe komponenty jak przyciski, formularze, nawigacja.
  - **FontAwesome**:
    - Biblioteka skalowalnych ikon wektorowych.
    - Łatwe do integracji z aplikacjami webowymi.
    - Stylizowane za pomocą CSS.
  - **FaunaDB**:
    - Nowoczesna baza danych NoSQL o architekturze serverless.
    - Globalna replikacja, wysoka dostępność, obsługa transakcji ACID.
    - Łatwa do skalowania i zarządzania bez potrzeby administrowania serwerami.
  - **pytz**:
    - Biblioteka Pythona do obsługi stref czasowych.
    - Konwersja dat i czasów między różnymi strefami czasowymi.
    - Przydatna w aplikacjach obsługujących użytkowników z różnych części świata.
  - **hashlib**:
    - Wbudowana w Python biblioteka do kryptograficznych funkcji hashujących.
    - Tworzenie bezpiecznych skrótów (hashy) dla danych.
    - Kluczowa dla bezpieczeństwa w aplikacjach webowych.

### b. Architektura uruchomieniowa - stos technologiczny

- **FaunaDB**:
  - Nowoczesna baza danych NoSQL o architekturze serverless.
  - Globalna replikacja, wysoka dostępność, obsługa transakcji ACID.
  - Łatwa do skalowania i zarządzania bez potrzeby administrowania serwerami.

## 5. Testy

### Scenariusz 1: Rejestracja nowego użytkownika
**Cel:** Upewnić się, że nowi użytkownicy mogą pomyślnie zarejestrować się na stronie.

1. Przejdź na stronę rejestracji (/register/).
2. Wprowadź unikalną nazwę użytkownika.
3. Wprowadź prawidłowy adres e-mail.
4. Wprowadź silne hasło.
5. Kliknij przycisk "Register".
6. Sprawdź, czy użytkownik został przekierowany na stronę logowania i czy wyświetlony jest komunikat potwierdzający rejestrację.

**Wynik:** Test zakończony sukcesem.

**Uwagi:** Użytkownik został pomyślnie zarejestrowany i przekierowany na stronę logowania. Komunikat potwierdzający rejestrację wyświetlił się poprawnie.

### Scenariusz 2: Logowanie użytkownika
**Cel:** Upewnić się, że zarejestrowani użytkownicy mogą się zalogować.

1. Przejdź na stronę logowania (/login/).
2. Wprowadź poprawną nazwę użytkownika i hasło.
3. Kliknij przycisk "Sign in".
4. Sprawdź, czy użytkownik został przekierowany na stronę panelu użytkownika (/dashboard/) i czy wyświetlono odpowiednie powitanie.

**Wynik:** Test zakończony sukcesem.

**Uwagi:** Użytkownik został pomyślnie zalogowany i przekierowany na stronę panelu użytkownika. Wyświetlono odpowiednie powitanie.

### Scenariusz 3: Tworzenie nowego quizu
**Cel:** Upewnić się, że użytkownicy mogą tworzyć nowe quizy.

1. Zaloguj się na konto użytkownika.
2. Przejdź na stronę tworzenia quizu (/create-quiz/).
3. Wprowadź nazwę quizu, opis oraz liczbę pytań.
4. Kliknij przycisk "Create Quiz".
5. Sprawdź, czy quiz został pomyślnie utworzony i czy użytkownik został przekierowany na stronę dodawania pytań (/create-questions/).

**Wynik:** Test zakończony sukcesem.

**Uwagi:** Quiz został pomyślnie utworzony i użytkownik został przekierowany na stronę dodawania pytań.

### Scenariusz 4: Dodawanie pytań do quizu
**Cel:** Upewnić się, że użytkownicy mogą dodawać pytania do quizów.

1. Przejdź na stronę dodawania pytań (/create-questions/).
2. Wybierz quiz z listy rozwijanej.
3. Wprowadź pytanie oraz cztery możliwe odpowiedzi, w tym prawidłową.
4. Kliknij przycisk "Create Question".
5. Sprawdź, czy pytanie zostało pomyślnie dodane i czy użytkownik może dodać kolejne pytania.

**Wynik:** Test zakończony sukcesem.

**Uwagi:** Pytanie zostało pomyślnie dodane do quizu. Użytkownik mógł dodać kolejne pytania bez problemów.

### Scenariusz 5: Rozwiązywanie quizu
**Cel:** Upewnić się, że użytkownicy mogą rozwiązywać quizy.

1. Przejdź na stronę wyboru quizu (/quiz/).
2. Wybierz quiz i kliknij przycisk "Start Test".
3. Odpowiedz na wszystkie pytania w quizie.
4. Kliknij przycisk "Save Answer" po każdym pytaniu.
5. Po ukończeniu quizu sprawdź, czy wynik quizu jest poprawnie wyświetlany na stronie wyników (/quiz-result/).

**Wynik:** Test zakończony sukcesem.

**Uwagi:** Użytkownik mógł pomyślnie rozwiązać quiz, odpowiedzi były zapisywane poprawnie, a wynik quizu został wyświetlony zgodnie z oczekiwaniami.

Wszystkie scenariusze testowe zakończyły się sukcesem. Aplikacja działa zgodnie z oczekiwaniami, umożliwiając użytkownikom rejestrację, logowanie, tworzenie quizów, dodawanie pytań oraz rozwiązywanie quizów. Wyniki testów potwierdzają poprawność działania głównych funkcjonalności aplikacji.

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Nazwa</th>
      <th>Opis</th>
      <th>Priorytet</th>
      <th>Kategoria</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1.A</td>
      <td>Rejestracja i logowanie użytkownika</td>
      <td>Umożliwienie użytkownikowi zarejestrowania się i zalogowania w systemie.</td>
      <td style="color: red;">Wymagane</td>
      <td>Funkcjonalne</td>
    </tr>
    <tr>
      <td>1.B</td>
      <td>Weryfikacja danych użytkownika</td>
      <td>Weryfikacja poprawności wprowadzonych danych podczas rejestracji.</td>
      <td style="color: red;">Wymagane</td>
      <td>Funkcjonalne</td>
    </tr>
    <tr>
      <td>1.C</td>
      <td>Resetowanie hasła użytkownika</td>
      <td>Zapewnienie możliwości zresetowania zapomnianego hasła przez użytkownika.</td>
      <td style="color: orange;">Opcjonalne</td>
      <td>Funkcjonalne</td>
    </tr>
    <tr>
      <td>1.D</td>
      <td>Wylogowanie użytkownika</td>
      <td>Umożliwienie użytkownikowi wylogowania się z systemu.</td>
      <td style="color: red;">Wymagane</td>
      <td>Funkcjonalne</td>
    </tr>
    <tr>
      <td>2.A</td>
      <td>Rozpoczęcie testów elektronicznych</td>
      <td>Zapewnienie użytkownikowi możliwości rozpoczęcia testów.</td>
      <td style="color: red;">Wymagane</td>
      <td>Funkcjonalne</td>
    </tr>
    <tr>
      <td>2.B</td>
      <td>Tworzenie testów elektronicznych</td>
      <td>Umożliwienie użytkownikowi tworzenia nowych testów.</td>
      <td style="color: red;">Wymagane</td>
      <td>Funkcjonalne</td>
    </tr>
    <tr>
      <td>2.C</td>
      <td>Dodawanie pytań do testów elektronicznych</td>
      <td>Pozwolenie użytkownikowi na dodawanie pytań do istniejących testów.</td>
      <td style="color: yellow;">Przydatne</td>
      <td>Funkcjonalne</td>
    </tr>
    <tr>
      <td>2.D</td>
      <td>Przeglądanie innych quizów</td>
      <td>Umożliwienie użytkownikowi przeglądania innych dostępnych quizów.</td>
      <td style="color: yellow;">Przydatne</td>
      <td>Funkcjonalne</td>
    </tr>
    <tr>
      <td>2.E</td>
      <td>Usuwanie quizów</td>
      <td>Zapewnienie możliwości usuwania przez użytkownika stworzonych quizów.</td>
      <td style="color: orange;">Opcjonalne</td>
      <td>Funkcjonalne</td>
    </tr>
    <tr>
      <td>3.A</td>
      <td>Zapisywanie odpowiedzi użytkownika</td>
      <td>Zapewnienie możliwości zapisywania odpowiedzi użytkownika w trakcie testu.</td>
      <td style="color: red;">Wymagane</td>
      <td>Funkcjonalne</td>
    </tr>
    <tr>
      <td>3.B</td>
      <td>Powrót do poprzednich pytań</td>
      <td>Umożliwienie użytkownikowi powrotu do poprzednich pytań podczas testu.</td>
      <td style="color: yellow;">Przydatne</td>
      <td>Funkcjonalne</td>
    </tr>
    <tr>
      <td>3.C</td>
      <td>Przeglądanie wyników użytkownika</td>
      <td>Umożliwienie użytkownikowi przeglądania swoich wyników z testów.</td>
      <td style="color: yellow;">Przydatne</td>
      <td>Funkcjonalne</td>
    </tr>
    <tr>
      <td>4.A</td>
      <td>Założenie i przyłączenie bazy danych</td>
      <td>Utworzenie bazy danych i jej integracja z projektem.</td>
      <td style="color: red;">Wymagane</td>
      <td>Niefunkcjonalne</td>
    </tr>
    <tr>
      <td>4.B</td>
      <td>Dostosowanie bazy danych</td>
      <td>Dostosowanie struktury bazy danych pod potrzeby i wymagania projektu.</td>
      <td style="color: red;">Wymagane</td>
      <td>Niefunkcjonalne</td>
    </tr>
  </tbody>
</table>