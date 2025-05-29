| ID | Namn | Status | Prio | Testfall | Beroenden |
|----|------|--------|------|----------|-----------|
| FR5 | Utlåning | :white_check_mark: Testat | Hög | TC1 |  |
| FR1 | Logga in | :white_check_mark: Testat | Hög | TC2 |  |
| FR4 | Logga ut | :white_check_mark: Testat | Hög | TC3 | FR1 |
| FR7 | Översikt | :white_check_mark: Testat | Hög | TC5 | FR1, FR5 |
| FR6 | Återlämning | :white_check_mark: Testat | Hög | TC4 | FR1, FR5 |
| FR2 | Skapa användare | Ej implementerat | Medel |  | FR1 |
| NFR2 | Användarvänlighet | Ej testat | Medel |  |  |
| NFR3 | Prestanda | Ej testat | Medel |  |  |
| FR3 | Lägga till apparater | Ej implementerat | Låg |  | FR1 |
| NFR1 | Säkerhet | Ej implementerat | Låg |  |  |
| FR8 | Bekräftelse | Ej implementerat | Låg |  | FR5, FR6 |