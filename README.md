# Skille JobsDimension

Skille dla asystentów AI od [JobsDimension](https://jobsdimension.pl). Skill to folder z instrukcją (`SKILL.md`), który asystent wczytuje, gdy pasuje do Twojej prośby.

| Skill | Co robi |
| --- | --- |
| [`cvtomat-cv-writer`](plugins/jobs-dimension/skills/cvtomat-cv-writer/SKILL.md) | Pisze, skraca, tłumaczy i ocenia treść CV po polsku i po angielsku dokładnie pod pola i limity znaków [kreatora CV JobsDimension](https://jobsdimension.pl/cvtomat/). Dopasowuje CV do ogłoszenia o pracę: sprawdza, które wymagania w nim widać, i dopytuje o pozostałe. Ostrzega, gdy w treści są dane, których nie warto podawać, np. PESEL. |

Gotową treść uzupełniasz w kreatorze CV pole po polu, wybierasz szablon i pobierasz PDF bez opłat.

## Instalacja

### Claude Code

```text
/plugin marketplace add JobsDimension/skills
/plugin install jobs-dimension@jobsdimension
```

Skill włącza się sam, gdy prosisz o CV. Możesz go też wywołać wprost: `/jobs-dimension:cvtomat-cv-writer`.

### GitHub Copilot CLI

```text
copilot plugin marketplace add JobsDimension/skills
copilot plugin install jobs-dimension@jobsdimension
```

Wywołanie wprost: napisz `/cvtomat-cv-writer` w prośbie.

### Codex

```text
codex plugin marketplace add JobsDimension/skills
codex plugin add jobs-dimension@jobsdimension
```

Otwórz nową sesję Codexa. Skill włącza się sam, gdy prosisz o CV.

### Claude (claude.ai i aplikacja)

1. Pobierz `cvtomat-cv-writer.zip` z zakładki [Releases](https://github.com/JobsDimension/skills/releases). Nie rozpakowuj go.
2. Otwórz [claude.ai/plugins](https://claude.ai/plugins), wybierz Add → Upload plugin i wgraj plik. Jeśli w menu masz jeszcze Dostosuj (Customize), wejdź tam w Skills i wybierz „+”.

Wymaga włączonego wykonywania kodu i tworzenia plików w ustawieniach Claude.

### Microsoft Copilot

1. Pobierz `cvtomat-cv-writer-copilot.zip` z zakładki [Releases](https://github.com/JobsDimension/skills/releases). Nie rozpakowuj go.
2. W Copilocie kliknij prawym przyciskiem Agenci i otwórz Więcej agentów. Potem wybierz Dodaj i prześlij plik jako umiejętność. W części wersji ta opcja jest w Plugins → Add → Upload.

Według Microsoftu skille wymagają wersji Premium. Są dwa pliki, bo Claude oczekuje w archiwum folderu ze skillem, a Copilot pliku `SKILL.md` bez folderu. Treść jest ta sama.

## Przykład

> Napisz mi CV. Jestem księgową z 6-letnim doświadczeniem, szukam pracy w dziale płac. Oto ogłoszenie: …

Asystent dopyta o brakujące dane i odda treść w kolejności pól kreatora, z liczbą znaków przy każdym polu. Więcej przykładów: [`examples/`](plugins/jobs-dimension/skills/cvtomat-cv-writer/examples/).

## Prywatność

Skill to sama instrukcja: nie wysyła nigdzie danych i nie łączy się z jobsdimension.pl. Treść rozmowy przetwarza dostawca Twojego asystenta AI na swoich zasadach.

Skill sprawdza, czy w treści nie ma m.in. numeru PESEL, numeru dokumentu, dokładnego adresu, danych wrażliwych lub danych innych osób. To pomoc, nie gwarancja — przejrzyj CV przed wysłaniem.

## Licencja

[MIT](LICENSE). Zgłoszenia i poprawki: [Issues](https://github.com/JobsDimension/skills/issues).
