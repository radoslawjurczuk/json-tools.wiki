# Retrospektywa Sprintu 1
 
**Sprint:** 17.11.2026 - 15.12.2026
**Uczestnicy:** cały zespół (Scrum Master Sprintu 1: Radosław Jurczuk)
 
## Przebieg sprintu
 
- **17.11** - planowanie sprintu, wybór ról, oszacowanie elementów Product Backlogu.
- **do 24.11** - repozytorium na GitHubie, Product Backlog i Sprint Backlog w GitHub Issues, tablica w GitHub Projects, ochrona gałęzi `main`.
- **od 1.12** - konfiguracja GitHub Actions, wgranie ramy projektu, podstawa wzorca Dekorator, minifikacja i formatowanie JSON.
- **do 14.12** - filtry własności, REST API, porównywanie tekstów, testy, diagram klas UML, README.
- **14.12** - wydanie wersji `v1.0.0` (tag i release).
 
**Wynik:** cel sprintu osiągnięty, zrealizowano 6 elementów Product Backlogu (6 BV).
 
## Co poszło dobrze
 
- Wszystkie elementy zaplanowane na sprint zostały zrealizowane.
- Praca była rozłożona na cały sprint - commity pojawiały się co tydzień, a nie dopiero na końcu.
- Gałąź `main` była chroniona, więc wszystkie zmiany trafiały do niej przez pull requesty.
- Podział elementów na małe zadania w GitHub Issues ułatwił śledzenie postępu.
- Automatyczny build w GitHub Actions od razu pokazywał, czy kod się kompiluje i czy testy przechodzą.
- Wzorzec Dekorator pozwolił pracować równolegle: każdy rozwijał osobną operację.
 
## Co poszło źle
 
- Na początku sprintu nie było jasne, co jest wymagane na kolejne zajęcia (np. GitHub Projects, dostęp prowadzącego).
- Część elementów i zadań w Issues powstała bez kryteriów akceptacji, które trzeba było dopisywać później.
- Spełnienie elementów Definition of Done sprawdziliśmy dopiero przy samoocenie na koniec sprintu.
 
## Wnioski
 
### Zaczynamy
 
- Dopisujemy kryteria akceptacji od razu przy tworzeniu elementu Product Backlogu.
- W połowie sprintu sprawdzamy listę elementów Definition of Done, a nie dopiero na końcu.
- Piszemy testy z obiektami mock (Mockito).
 
### Przestajemy
 
- Domyślać się wymagań - niejasności wyjaśniamy z prowadzącym od razu na zajęciach.
 
### Kontynuujemy
 
- Pracę na osobnych gałęziach i łączenie zmian przez pull requesty (chroniona gałąź `main`).
- Regularne wrzucanie kodu przez cały sprint.
- Dzielenie elementów Product Backlogu na małe zadania w GitHub Issues.
- Zamykanie zadań w commitach i pull requestach przez `Closes #numer`.
- Pilnowanie, żeby build w GitHub Actions był zawsze zielony.
 
## Zmiana ról
 
Zgodnie z zasadami przedmiotu na Sprint 2 wybraliśmy nowego Scrum Mastera (Piotr Pośniak) oraz Proxy Product Ownera (Filip Stachowiak). Zmiana wynika z rotacji ról przewidzianej w zadaniu, a nie z zastrzeżeń do pracy poprzedniego Scrum Mastera.
 
## Działania na Sprint 2
 
Działanie jest zadaniem w Sprint Backlogu Sprintu 2:
 
| Działanie | Zadanie |
|---|---|
| Testy z Mockito | #… |