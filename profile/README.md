<p align="center">
  <img src="logo.png" alt="ORKiPO logo" width="200">
</p>

<h1 align="center">Otwarte Repozytoria Kodu i Pomiary Oprogramowania</h1>

<p align="center">
  12 laboratoriów po 135 minut — od archeologii w git log, przez metryki złożoności cyklomatycznej, aż po predykcję defektów z machine learningiem.
</p>

---

## Jak korzystać z repozytoriów

Każde laboratorium to osobne repozytorium w tej organizacji. Znajdziesz w nich:

- **README.md** — instrukcja z zadaniami na dane zajęcia
- **prezentacja.pdf** — slajdy wprowadzające do tematu
- **requirements.txt** — zależności Pythona (tam, gdzie są potrzebne)

### Workflow

1. Sklonuj repozytorium danego laboratorium.
2. Utwórz branch o nazwie `labXX_nazwisko1_nazwisko2` (np. `lab03_kowalski_nowak`).
3. Pracuj na swoim branchu — branch `main` jest chroniony i nie przyjmuje pushy.
4. Po zakończeniu pracy wypchnij branch i utwórz Pull Request do `main`.

## Praca w parach

- Na zajęciach pracujecie w **parach** (dwie osoby, jeden branch).
- Oba nazwiska muszą znaleźć się w nazwie brancha.
- Obie osoby powinny mieć commity w historii — commit tylko jednej osoby oznacza, że druga nie pracowała.
- Para jest stała przez cały semestr, chyba że prowadzący zdecyduje inaczej.

## Stack technologiczny

| Narzędzie | Wersja |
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
