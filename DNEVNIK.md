# Dnevnik odluka

## 2026-12-12

**Jezik i tehnologija.** Razmatrao sam Python, Javu i C++. C++ bi bio najbrži za pretragu, ali ga najslabije znam i GUI je kompliciraniji. Java ima Swing, ali je više koda za iste stvari. Izabrao sam **Python**, jer ga najbolje znam i brzo se pišu i testiraju stvari. Za grafiku ću koristiti **pygame** (alternativa je bila tkinter, ali u pygame je lakše crtati tačke i linije i obrađivati klikove). Rizik: Python je spor, pa će na 20×20 biti problem s brojem mogućih poteza. To ću rješavati kasnije.

**Predstavljanje table.** Tačka je par `(red, kolona)`. Tabla pamti `m`, `n` i skup izbačenih tačaka. Razmišljao sam o matrici 0/1 za izbačene tačke, ali skup je jednostavniji za provjeru (`tacka in izbacene`) i ne treba ga mijenjati kad se mijenja veličina. Ograničio sam tablu na najviše 20×20, kako piše u zadatku.

**Snimanje ploče.** Posebne ploče snimam u tekstualni fajl: prva linija `m n`, zatim redovi sa `.` (tačka) i `x` (izbačena). Tako se ploča može napraviti i ručno u editoru.

**Šta nije urađeno:** drugačiji oblici ploče (ne pravougaoni) za sada se mogu dobiti samo izbacivanjem tačaka. Mislim da je to dovoljno, jer se svaki oblik unutar 20×20 može tako napraviti.

## 2026-12-13

**Promjena: grafika u pregledniku umjesto pygame.** Prvobitno sam planirao pygame. Zadatak ne propisuje tehnologiju, pa sam odlučio da grafički prikaz radim u **HTML/CSS/JS** (u pregledniku), a pravila, provjeru poteza i AI ostavim u **Pythonu**. Razlog: u HTML-u je lakše napraviti meni, dugmad i izbor dimenzija nego u pygame, a sva pravila ostaju na jednom mjestu (Python), pa eksperimenti i aplikacija koriste isti kod. Cijena: treba mali server između preglednika i Pythona (vjerovatno Flask), i dva jezika umjesto jednog. GUI još nije pisan, pa promjena ništa ne kvari.

**Geometrija (`geometrija.py`).** Sve provjere radim u cijelim brojevima, preko vektorskog proizvoda (`orijentacija`). Razmatrao sam računanje nagiba prave (`dy/dx`), ali to traži dijeljenje (decimalni brojevi, greške zaokruživanja) i poseban slučaj za vertikalne linije. Vektorski proizvod nema ni jedan od ta dva problema.
- Tri tačke su trougao ako orijentacija nije 0 (to pokriva i slučaj kad su dvije tačke iste).
- Tačke mreže na duži `ab`: ako je pomjeraj `(dr, dk)` i `g = nzd(|dr|, |dk|)`, na duži ima tačno `g + 1` tačaka mreže, s korakom `(dr/g, dk/g)`. Prva ideja je bila proći kroz sve tačke table i za svaku provjeriti leži li na duži, ali to je m·n provjera po duži (400 na 20×20), a s nzd je onoliko koliko tačaka stvarno ima. Sporu verziju sam zadržao samo u testu, da provjerim da obje daju isti rezultat.
- Tačke na stranici (osim vrhova) se poslije ne mogu koristiti, zato postoji `unutrasnje_tacke_duzi` i `tacke_na_stranicama`.
