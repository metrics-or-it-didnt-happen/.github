<p align="center">
  <img src="profile/logo.png" alt="ORKiPO logo" width="200">
</p>

<h1 align="center">Otwarte Repozytoria Kodu i Pomiary Oprogramowania</h1>

<p align="center">
  12 laboratoriow po 135 minut — od archeologii w git log, przez metryki zlozonosci cyklomatycznej, az po predykcje defektow z machine learningiem.
</p>

---

## Jak korzystac z repozytoriow

Kazde laboratorium to osobne repozytorium w tej organizacji. Znajdziesz w nich:

- **README.md** — instrukcja z zadaniami na dane zajecia
- **prezentacja.pdf** — slajdy wprowadzajace do tematu
- **requirements.txt** — zaleznosci Pythona (tam, gdzie sa potrzebne)

### Workflow

1. Sklonuj repozytorium danego laboratorium.
2. Utworz branch o nazwie `labXX_nazwisko1_nazwisko2` (np. `lab03_kowalski_nowak`).
3. Pracuj na swoim branchu — branch `main` jest chroniony i nie przyjmuje pushy.
4. Po zakonczeniu pracy wypchnij branch i utworz Pull Request do `main`.

## Praca w parach

- Na zajeciach pracujecie w **parach** (dwie osoby, jeden branch).
- Oba nazwiska musza znalezc sie w nazwie brancha.
- Oba osoby powinny miec commity w historii — commit tylko jednej osoby oznacza, ze druga nie pracowala.
- Para jest stala przez caly semestr, chyba ze prowadzacy zdecyduje inaczej.

## Stack technologiczny

| Narzedzie | Wersja |
|-----------|--------|
| Python | 3.10+ |
| matplotlib | 3.9.2 |
| pandas | 2.2.3 |
| seaborn | 0.13.2 |
| scikit-learn | 1.5.2 |
| radon | 6.0.1 |
| lizard | 1.17.10 |
| requests | 2.32.3 |
| PyGithub | 2.5.0 |
| Jupyter | 1.1.1 |
| Docker | najnowszy |

---

<p align="center">
  <em>"If you can't measure it, it probably has a cyclomatic complexity of 47."</em>
</p>
