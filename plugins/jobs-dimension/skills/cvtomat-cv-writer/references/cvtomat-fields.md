# Pola i limity kreatora CV

Nazwy sekcji i pól są dokładnie takie jak w kreatorze CV na jobsdimension.pl, w kolejności na ekranie. Limity to maksymalna liczba znaków (ze spacjami i znakami nowej linii), chyba że napisano inaczej.

<!-- Tabele sprawdza test PublicCvSkillLimitsTests w apps/careers/tests.py: wiersze „| Etykieta pola | liczba |” muszą odpowiadać etykietom i limitom formularzy kreatora CV. -->

## Dane podstawowe

| Pole | Limit znaków |
|---|---|
| Imię | 150 |
| Nazwisko | 150 |
| Numer telefonu | 32 |
| LinkedIn | 300 |
| Miasto | 160 |

Bez limitu do pilnowania: E-mail kontaktowy (adres widoczny w CV), Zdjęcie profilowe (dobrowolne; „Pokaż zdjęcie w CV” pozwala je ukryć). LinkedIn: pełny adres w formacie `https://www.linkedin.com/in/nazwa-profilu`.

## Język CV

Wybór: polski albo angielski. Zmienia etykiety sekcji w PDF (np. „Doświadczenie zawodowe” → „Work experience”); wpisana treść zostaje bez zmian.

## Profil zawodowy

| Pole | Limit znaków |
|---|---|
| Stanowisko lub specjalizacja | 160 |
| Nazwa sekcji w CV | 80 |
| Podsumowanie | 3000 |

„Stanowisko lub specjalizacja” wyświetla się pod imieniem i nazwiskiem. „Nazwa sekcji w CV” to nagłówek nad podsumowaniem (np. O mnie, Profil zawodowy, Professional profile); puste = „Profil zawodowy”.

## Doświadczenie zawodowe

Przycisk otwiera okno „Dodaj doświadczenie zawodowe”.

| Pole | Limit znaków |
|---|---|
| Stanowisko | 200 |
| Firma lub pracodawca | 200 |
| Miasto | 160 |
| Obowiązki i osiągnięcia | 10000 |

Daty: Data rozpoczęcia, Data zakończenia (pełna data z kalendarza) oraz pole wyboru „Pracuję tutaj obecnie”.

## Wykształcenie

Okno „Dodaj wykształcenie”.

| Pole | Limit znaków |
|---|---|
| Nazwa szkoły lub uczelni | 200 |
| Kierunek, profil lub poziom wykształcenia | 200 |
| Miasto | 160 |
| Dodatkowe informacje | 3000 |

Daty: Data rozpoczęcia, Data zakończenia oraz „Nauka trwa nadal”. „Dodatkowe informacje” są opcjonalne.

## Certyfikaty i kursy

Okno „Dodaj certyfikat lub kurs”.

| Pole | Limit znaków |
|---|---|
| Nazwa certyfikatu lub szkolenia | 200 |
| Organizator lub instytucja wydająca | 200 |
| Miasto | 160 |
| Zdobyte kompetencje | 3000 |
| Link do certyfikatu | 200 |

Daty: Data rozpoczęcia lub uzyskania, Data ukończenia (puste, gdy kurs trwał krócej niż miesiąc albo podajesz tylko datę uzyskania), Ważny do (puste, gdy certyfikat nie wygasa). „Zdobyte kompetencje” i „Link do certyfikatu” są opcjonalne.

## Powiązane umiejętności (w oknie każdego wpisu)

| Pole | Limit znaków |
|---|---|
| Dodaj nowe umiejętności | 100 |

Limit dotyczy jednej umiejętności. Umiejętności oddziela się przecinkami albo wpisuje każdą w nowym wierszu. Wcześniej użyte można zaznaczyć w „Używane wcześniej”.

## Języki obce

Okno „Dodaj język”.

| Pole | Limit znaków |
|---|---|
| Język | 100 |

Poziom znajomości: Podstawowy, Komunikatywny, Zaawansowany, Płynny, Ojczysty albo CEFR A1–C2. W angielskim CV poziomy opisowe pokazują się jako Basic, Conversational, Advanced, Fluent, Native.

## Klauzula CV

| Pole | Limit znaków |
|---|---|
| Treść klauzuli | 1000 |

Przełącznik „Pokaż w CV” włącza klauzulę w dokumencie.

## Limity całego CV

| Limit | Wartość |
|---|---|
| Wpisów w CV łącznie (praca, nauka, certyfikaty) | 30 |
| Języków obcych | 10 |
| Umiejętności przy jednym wpisie | 20 |
| Łączna długość tekstu: podsumowanie, klauzula i wszystkie opisy | 50000 |

## Formatowanie

W podsumowaniu i opisach działa tylko: `**pogrubienie**`, lista punktowana (linia zaczyna się od `- `), lista numerowana (`1. `), pusta linia jako nowy akapit. Inne znaczniki pokażą się jako zwykły tekst.
