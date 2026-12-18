## Incydent bezpieczeństwa i wyciek bazy danych Pepper.pl

16 grudnia 2026 r., podczas rutynowego audytu bezpieczeństwa, zespół Pepper.pl (Atolls Germany GmbH / Atolls GmbH) wykrył nieuprawniony dostęp osoby trzeciej do części systemów. Z ustaleń wynika, że nieuprawniony dostęp rozpoczął się w nocy z 3 na 4 grudnia 2026 r.

Sprawca dostał się do infrastruktury poprzez narzędzie zewnętrznego dostawcy używane wewnętrznie przez firmę i mógł skopiować dane z bazy użytkowników.

### Zakres incydentu i dane

Incydent objął następujące dane użytkowników:

- nazwa użytkownika,
- adres e-mail,
- wewnętrzny identyfikator użytkownika (ID),
- hash hasła (ciąg utworzony z hasła w procesie jednokierunkowym),
- w niektórych przypadkach data rejestracji.

Nie stwierdzono oznak modyfikacji danych kont.

### Reakcja i status

- Wyłączono narzędzie zewnętrznego dostawcy, którego dotyczył incydent, i zablokowano nieuprawniony dostęp.
- Zmieniono wszystkie hasła i klucze dostępu do objętych incydentem wewnętrznych systemów i baz danych.
- Powiadomiono właściwe organy ochrony danych (BayLDA).
- Zalecono użytkownikom zmianę haseł w serwisie Pepper.pl (oraz w innych serwisach, jeśli było współdzielone) oraz zachowanie ostrożności wobec prób phishingu.

**Ocena:** nieautoryzowany dostęp do bazy użytkowników z wyciekiem haseł w postaci skróconej (hashów), adresów e-mail oraz loginów.

Źródła:

- Komunikat e-mail wysłany do użytkowników Pepper.pl (16-18 grudnia 2026 r.)
