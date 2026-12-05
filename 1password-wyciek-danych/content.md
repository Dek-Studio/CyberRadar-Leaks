## Incydent bezpieczeństwa 1Password

1Password poinformował o incydencie, w którym atakujący uzyskał 19 listopada 2026 r. nieuprawniony dostęp do konta GitHub jednego z pracowników. Według firmy konto wykorzystano do umieszczenia złośliwego kodu w usługach backendowych, co umożliwiło dostęp do części informacji o użytkownikach.

### Dane, których dotyczył incydent

Według opublikowanych informacji dostęp mógł objąć:

- imiona i nazwiska oraz adresy e-mail;
- identyfikatory kont i użytkowników;
- daty utworzenia kont i ostatniego logowania;
- klucze publiczne i parametry protokołu Secure Remote Password (SRP);
- tokeny z niektórych linków e-mailowych służących do zapraszania użytkowników, provisioningu i odzyskiwania kont;
- wewnętrzne informacje o koncie, w tym identyfikatory wersji i plików.

Atakujący skopiował również kod źródłowy z prywatnych repozytoriów i uzyskał dostęp do infrastruktury CI/CD. Firma podała, że skopiowany kod nie zawierał poufnych informacji o użytkownikach i że sam fakt jego pobrania nie wpłynął na dostępność ani bezpieczeństwo usług.

### Dane, które według firmy pozostały bezpieczne

1Password oświadczył, że atakujący nie uzyskał dostępu do zawartości sejfów klientów, haseł ani kluczy szyfrujących. Dane w sejfach są szyfrowane kluczami, które — według firmy — nie są przesyłane na jej serwery.

Firma zaznaczyła, że tokeny z objętych incydentem linków nie wystarczają do bezpośredniego dostępu do kont: wymagane jest dodatkowe uwierzytelnienie przez SSO lub kod weryfikacyjny wysłany na zarejestrowany adres e-mail. Zapobiegawczo wydłużono te kody do dziesięciu znaków alfanumerycznych.

### Reakcja i zalecenia

Firma wyłączyła zaatakowane konto GitHub, unieważniła skradziony token, wzmocniła zabezpieczenia GitHub, CI/CD i urządzeń końcowych, przywróciła czyste wersje dotkniętej usługi oraz przeprowadziła rotację wewnętrznych poświadczeń. 1Password poinformował, że klienci nie muszą podejmować dodatkowych działań, ale powinni zachować czujność wobec nieoczekiwanych wiadomości i prób phishingu.

**Ocena:** potwierdzono dostęp do części informacji o klientach, lecz nie do danych z sejfów. Szczegóły wpływu na poszczególnych klientów mogą zależeć od tego, jakie dane i linki ich dotyczyły.

Źródła:

- [Sekurak — Przejęte konto GitHub pracownika 1Password](https://sekurak.pl/przejete-konto-github-pracownika-1password-atakujacy-wykradl-czesc-danych-uzytkownikow/)
- [1Password — Update on Nov 2026 security incident](https://1password.com/blog/update-on-nov-2026-security-incident)
