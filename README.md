# Komunikaty Hosther Mail

Ten plik **komunikat.txt** to komunikaty, które widzą klientki w programie Hosther Mail:
awarie, planowane prace, nowości i oferty.

Repozytorium musi zostać **publiczne** — program czyta plik bez logowania.
Nie wpisuj tu niczego poufnego: plik może przeczytać każdy.

## Jak wpisać komunikat (4 kroki)

1. Otwórz plik **komunikat.txt** (najlepiej zapisz sobie tę stronę w zakładkach).
2. Kliknij ikonę **ołówka** („Edit this file”) w prawym górnym rogu pliku.
3. Na samym dole, pod linią `===== KOMUNIKATY (pod tą linią) =====`, wpisz na przykład:

   ```
   rodzaj: awaria
   treść: Poczta chwilowo nie działa. Naprawiamy, szacujemy do 14:00.
   ```

4. Kliknij zielony przycisk **Commit changes…**, a w okienku jeszcze raz **Commit changes**.

Po 5–10 minutach komunikat pojawi się u klientek.

## Jak zmienić albo usunąć komunikat

- **Zmiana** (np. „szacujemy do 15:00”): popraw treść i zapisz tak samo. Klientki, które zamknęły
  poprzednią wersję, zobaczą nową.
- **Koniec awarii:** skasuj swoje linie pod `===== KOMUNIKATY =====` i zapisz.
  Możesz też od razu dopisać `do: …` z godziną — wtedy komunikat zniknie sam.

## Rodzaje

| rodzaj   | wygląd         | gdzie widać                      |
|----------|----------------|----------------------------------|
| awaria   | czerwony pasek | w programie i na ekranie logowania |
| prace    | żółty pasek    | w programie                      |
| nowość   | zwykły pasek   | w programie                      |
| oferta   | zwykły pasek   | w programie, najwyżej 1 nowa oferta na 30 dni |

## Dodatki (nie trzeba)

```
do: 14.12.2026 18:00
link: https://hosther.pl/cennik
```

- `do:` — po tym czasie komunikat sam znika. Sama data (`14.12.2026`) = do końca dnia.
- `link:` — przycisk „Więcej”. Działają tylko adresy `https://` na hosther.pl
  (inne program pomija, żeby nikt nie podsunął klientkom obcej strony).

## Kilka komunikatów naraz

Oddziel je linią `---`:

```
rodzaj: prace
treść: W nocy z soboty na niedzielę (1:00–3:00) prace na serwerze.
do: 15.12.2026 03:00
---
rodzaj: nowość
treść: Nowa wersja programu: przypomnienia o braku odpowiedzi.
```

Program pokazuje najwyżej 3 komunikaty naraz (najpierw awarie, potem prace, nowości, oferty).

## Pomyłki

Program jest odporny na pomyłki: nieznane słowa pomija, a komunikat bez `treść:` w ogóle się
nie pokaże. Wielkość liter i polskie znaki nie mają znaczenia (`Tresc:` też zadziała).

## Automatyczny sygnał

Niezależnie od tego pliku program sam sprawdza, czy serwer poczty odpowiada. Gdy klientka ma
internet, a serwer milczy, zobaczy: „Serwer poczty Hosther chwilowo nie odpowiada. To nie jest
problem z Twoim komputerem ani internetem…”. Ten plik służy do dopisania szczegółów (co się dzieje,
do kiedy).
