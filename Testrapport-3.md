## Testrapport iteration 5

* **Datum:** 2025-05-08
* **Systemversion:** 0.0.2
* **Testmiljö:** Windows 10 Pro/Google Chrome Version 135.0.7049.114

| Testfall | Scenario | Resultat | Kommentar |
|----------|----------|:--------:|-----------|
| TC1.1 | [UC1 ](https://github.com/sofia-mnord/mediotech/wiki/Kravspecifikation)- Alla fält ifyllda korrekt | :white_check_mark: |  |
| TC1.2 | [UC1 ](https://github.com/sofia-mnord/mediotech/wiki/Kravspecifikation)- Förnamn saknas | :white_check_mark: |  |
| TC1.3 | [UC1 ](https://github.com/sofia-mnord/mediotech/wiki/Kravspecifikation)- Efternamn saknas | :white_check_mark: |  |
| TC1.4 | [UC1](https://github.com/sofia-mnord/mediotech/wiki/Kravspecifikation) - Personnummer saknas | :white_check_mark: |  |
| TC1.5 | [UC1](https://github.com/sofia-mnord/mediotech/wiki/Kravspecifikation) - Personnummer har fel format | :white_check_mark: |  |
| TC1.6 | [UC1](https://github.com/sofia-mnord/mediotech/wiki/Kravspecifikation) - Telefonnummer saknas | :white_check_mark: |  |
| TC1.7 | [UC1](https://github.com/sofia-mnord/mediotech/wiki/Kravspecifikation) - Telefonnummer har fel format | :white_check_mark: |  |
| TC1.8 | [UC1](https://github.com/sofia-mnord/mediotech/wiki/Kravspecifikation) - Apparat-ID saknas | :white_check_mark: |  |
| TC1.9 | [UC1](https://github.com/sofia-mnord/mediotech/wiki/Kravspecifikation) - Datum för återlämning är innan datum för utlåning | :white_check_mark: |  |
| TC1.10 | [UC1](https://github.com/sofia-mnord/mediotech/wiki/Kravspecifikation) - Personalsignatur saknas | :white_check_mark: |  |
| TC1.11 | [UC1 ](https://github.com/sofia-mnord/mediotech/wiki/Kravspecifikation)- Dubbelregistrering | :x: | Kan inte kontrollera dubletter pga ingen koppling till databas ännu |

### Kommentar

TC1.1-1.10 går igenom vid manuella tester. TC1.11 kan inte testas förrän koppling till databas finns.