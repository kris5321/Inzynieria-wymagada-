mermaid

graph LR

subgraph SYS["System rezerwacji sal"]

UC1["Przejrzyj dostepnosc sal"]

UC2["Zarezerwuj sale"]

UC3["Anuluj rezerwacje"]

UC4["Zatwierdz rezerwacje"]

UC5["Zaloguj sie"]

UC6["Zarzadzaj salami"]

UC7["Generuj raport"]

UC8["Zglos usterke"]

UC9["Wyslij powiadomienie"]

UC10["Zarzadzaj kontami"]

end


P["Pracownik"] --> UC1 & UC2 & UC3 & UC8

M["Menedzer"] --> UC4 & UC7

A["Administrator"] --> UC6 & UC10


UC2 -->|include| UC5

UC4 -.->|extend| UC9
