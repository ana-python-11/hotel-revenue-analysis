# Analiza prihoda hotela i učinka platformi za rezervacije

Projekat obrade i analize podataka koji pretvara sirove podatke o hotelskim rezervacijama u čist, pregledan Excel izveštaj sa poređenjem bruto prihoda i neto zarade po kanalima rezervacije (`Booking.com`, `Expedia` i `Direct`).

## Pregled
- **Cilj:** Procena učinka platformi za rezervacije kroz analizu broja rezervacija, ukupnog broja noćenja, bruto prihoda, provizija, neto zarade, prosečne cene noćenja (ADR) i prosečnih ocena gostiju.
- **Rezultat:** Formatiran Excel izveštaj (`hotel_report.xlsx`) sa automatskim formulama i stubičastim grafikonom koji poredi **bruto prihod i neto zaradu po platformi (EUR)**.

## Ključni rezultati
- **Ukupno rezervacija:** 79 (318 ukupno noćenja)
- **Bruto prihod:** 50.010 €
- **Ukupne provizije:** 5.822 €
- **Neto zarada:** 44.187 €
- **Prosečna cena noćenja (ADR):** 157,26 €
- **Najjači kanal:** Booking.com je ostvario najveći obim (40 rezervacija, 22.129 € neto), dok su direktne rezervacije (`Direct`) bile bez provizije (13.325 € neto iz 21 rezervacije).

## Korišćeni alati i veštine
- **Čišćenje i obrada podataka:** Uvoz sirovih CSV podataka, rešavanje problema sa razdvojnicima, decimalnim tačkama/zarezima i formatiranjem datuma i brojeva.
- **Microsoft Excel:** Dinamičke formule (`SUM`, `AVERAGE`), formatiranje valuta i brojeva i kreiranje preglednog izveštaja.
- **Vizualizacija podataka:** Grupisani stubičasti grafikon (*Clustered Column Chart*) sa jasnim oznakama vrednosti (*Data Labels*) i urednim izgledom.

## Fajlovi u projektu
- `hotel_report.csv` — Sirovi/obrađeni skup podataka.
- `hotel_report.xlsx` — Konačan formatirani Excel izveštaj sa formulama i grafikonom poređenja prihoda.
