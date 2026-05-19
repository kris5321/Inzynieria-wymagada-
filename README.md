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
