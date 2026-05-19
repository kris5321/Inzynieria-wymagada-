# Rozwiązanie Zadania 1: System rezerwacji sal konferencyjnych

## a) Identyfikacja aktorów systemu

W systemie rezerwacji TechSpace można wyróżnić pięciu aktorów, których dzielimy na dwie kategorie:

*   **Aktorzy bezpośredni (główni):** Inicjują interakcję z systemem, aby zrealizować w nim swój konkretny cel biznesowy.
    1.  **Niezalogowany użytkownik** — jego celem jest jedynie podgląd ogólnego harmonogramu.
    2.  **Pracownik** — jego celem jest przeglądanie sal, zakładanie i anulowanie rezerwacji oraz zgłaszanie usterek.
    3.  **Menedżer** — rozszerza rolę Pracownika, a jego dodatkowym celem jest zarządzanie statusem rezerwacji VIP oraz generowanie raportów.
    4.  **Administrator** — jego celem jest zarządzanie środowiskiem systemu (sale, konta).
*   **Aktorzy pośredni (pomocniczy):** Uczestniczą w realizacji przypadku użycia, reagując na żądania systemu lub świadcząc dla niego usługi zewnętrzne.
    5.  **System zewnętrzny (e-mail)** — nie inicjuje działań w systemie rezerwacji, ale bierze bierny udział w procesie, realizując wysyłkę powiadomień po zmianie statusu rezerwacji.

---

## b) Analiza i korekta błędów w relacjach

W dostarczonym pierwotnym diagramie wprowadzono następujące błędy:

1.  **Brak generalizacji (dziedziczenia) aktorów**
    *   **Błąd:** Menedżer jest całkowicie odłączony od podstawowych funkcji (np. przeglądania sal i rezerwacji), mimo że opis precyzuje, iż posiada on wszystkie uprawnienia Pracownika.
    *   **Korekta:** Należy dodać relację generalizacji wskazującą od Menedżera do Pracownika, co oznacza, że Menedżer dziedziczy jego przypadki użycia.
2.  **Braki w relacjach `«include»` dotyczących logowania**
    *   **Błąd:** Relacja `include` do przypadku "Zaloguj się" występuje tylko przy rezerwacji sali, a zgodnie z opisem ("Pracownik po zalogowaniu może...") wszystkie akcje przypisane do Pracownika wymagają autoryzacji.
    *   **Korekta:** Należy dodać relacje `«include»` od przypadków: "Przejrzyj dostępność sal", "Anuluj rezerwację" oraz "Zgłoś usterkę" do przypadku "Zaloguj się".
3.  **Błędny kierunek i typ relacji rozszerzenia (`«extend»`) dla powiadomień**
    *   **Błąd:** Zależność między UC "Zatwierdź rezerwację" a "Wyślij powiadomienie" zamodelowano opcjonalną relacją `extend`, której strzałka wskazuje zły kierunek (w UML `extend` kieruje od rozszerzenia do bazy). Ponadto, wysłanie powiadomienia po zmianie statusu jest zachowaniem obowiązkowym (automatycznym), a nie opcjonalnym.
    *   **Korekta:** Należy zamienić relację na obowiązkową `«include»`, poprowadzoną od wszystkich przypadków zmieniających status (Zatwierdź, Odrzuć, Zarezerwuj, Anuluj) do przypadku "Wyślij powiadomienie".

---

## c) Brakujący przypadek "Odrzuć rezerwację"

Przypadek użycia **"Odrzuć rezerwację"** musi zostać zainicjowany przez aktora **Menedżer**.
**Uzasadnienie:** Zgodnie ze specyfikacją ("rezerwacje sal VIP wymagają dodatkowej akceptacji Menedżera"), jest on jedyną osobą decyzyjną uprawnioną do weryfikacji żądań pracowników. Przypadek ten musi dodatkowo zawierać relację `«include»` do "Wyślij powiadomienie", ponieważ odrzucenie stanowi zmianę statusu rezerwacji.

---

## d) Zasadność przypadku użycia "Wyślij powiadomienie"

"Wyślij powiadomienie" w klasycznym modelowaniu UML **nie powinno być przypadkiem użycia**.

Przypadek użycia zawsze definiuje się jako cel biznesowy aktora bezpośredniego, który przynosi mu mierzalną wartość. Aktorzy nie logują się do systemu po to, aby "wysłać automatyczny e-mail" — jest to wyłącznie wewnętrzna akcja systemu i element scenariusza innego przypadku użycia (np. krok nr 5 w scenariuszu "Zatwierdź rezerwację").

**Alternatywne, poprawne modelowanie:**
Przypadek "Wyślij powiadomienie" (UC9) należy całkowicie usunąć z granic systemu (subgraph). Zamiast niego umieszcza się na diagramie aktora pomocniczego "System e-mail", od którego prowadzi się standardową asocjację (linię ciągłą) bezpośrednio do przypadków użycia zmieniających status, takich jak "Zarezerwuj salę" czy "Zatwierdź rezerwację". Świadczy to o tym, że System e-mail bierze udział w realizacji tych konkretnych scenariuszy. 

*(Poniższy diagram wykazuje poprawne relacje `«include»` wymagane w zadaniu (b), i wprowadza ulepszenie polegające na podpięciu zewnętrznego aktora pomocniczego).*

---

## Diagram Use Case (Mermaid)

```mermaid
graph LR
    %% Aktorzy
    N["Niezalogowany uzytkownik"]
    P["Pracownik"]
    M["Menedzer"]
    A["Administrator"]
    SZ["System zewnetrzny (E-mail)"]

    %% Generalizacja
    M -.->|generalizacja| P

    subgraph SYS["System rezerwacji sal"]
        UC0["Sprawdz harmonogram"]
        UC1["Przejrzyj dostepnosc sal"]
        UC2["Zarezerwuj sale"]
        UC3["Anuluj rezerwacje"]
        UC4["Zatwierdz rezerwacje"]
        UC11["Odrzuc rezerwacje"]
        UC5["Zaloguj sie"]
        UC6["Zarzadzaj salami"]
        UC7["Generuj raport"]
        UC8["Zglos usterke"]
        UC9["Wyslij powiadomienie"]
        UC10["Zarzadzaj kontami"]
    end

    %% Asocjacje - Aktorzy bezpośredni
    N --> UC0

    P --> UC1
    P --> UC2
    P --> UC3
    P --> UC8

    M --> UC4
    M --> UC11
    M --> UC7

    A --> UC6
    A --> UC10

    %% Asocjacje - Aktorzy pośredni
    SZ --- UC9

    %% Naprawione zaleznosci <<include>> dla logowania (korekta B2)
    UC1 -.->|include| UC5
    UC2 -.->|include| UC5
    UC3 -.->|include| UC5
    UC8 -.->|include| UC5

    %% Naprawione zaleznosci dla powiadomien (korekta B3 i zadanie C)
    UC2 -.->|include| UC9
    UC3 -.->|include| UC9
    UC4 -.->|include| UC9
    UC11 -.->|include| UC9
