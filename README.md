# Triba - projekat iz Uvoda u vještačku inteligenciju (KN210, Projekat B)

Računarski igrač za igru Triba i aplikacija u kojoj se igra može igrati.

## Pravila (ukratko)
- Igra se na mreži m×n tačaka, igrači naizmjenično biraju trougao (3 tačke koje nisu na istoj pravoj).
- Trouglovi se ne smiju sjeći ni dodirivati.
- Tačke preko kojih prođe stranica trougla se više ne mogu koristiti.
- Ko ostane bez poteza, gubi.

## Potrebno
- Python 3 (radim na 3.13)

## Pokretanje

**Aplikacija u pregledniku** (čovjek protiv čovjeka):

```
python3 server.py          # tabla 8x10
python3 server.py 6 6      # druga dimenzija
python3 server.py ploce/test_ploca.txt   # posebna ploča iz fajla
```

pa otvoriti http://localhost:8000. Ne treba ništa instalirati, server koristi samo standardnu Python biblioteku.

**Igra u konzoli** (čovjek protiv čovjeka): `python3 konzola.py 6 6`, potez se unosi kao `red1 kol1 red2 kol2 red3 kol3`.

**Slučajni protiv slučajnog:** `python3 igraci.py`

**Minimax protiv slučajnog** (i poređenje procjena): `python3 minimax.py`

**Testovi** (svaki fajl pokreće svoje provjere):

```
python3 tabla.py
python3 geometrija.py
python3 pravila.py
python3 igra.py
python3 minimax.py
```

## Struktura
- `tabla.py` - klasa za tablu (dimenzije, izbačene tačke, ispis, snimanje u fajl)
- `geometrija.py` - kolinearnost, okvir (brza predprovjera), tačka na duži, tačke mreže na duži (preko nzd), presjek duži, dodir trouglova
- `pravila.py` - provjera dozvoljenog poteza, potrošene tačke
- `igra.py` - stanje partije (ko je na potezu, odigrani trouglovi, kraj, pobjednik), generisanje svih poteza
- `konzola.py` - igra u konzoli, čovjek protiv čovjeka
- `igraci.py` - slučajni igrač (sa seedom), odigravanje partije između dva igrača
- `minimax.py` - AI igrač: minimax do zadate dubine, procjene pozicije (mobilnost, paritet)
- `server.py` - web server (JSON API) između preglednika i Pythona
- `web/` - grafički prikaz (HTML/CSS/JS)
- `ploce/` - snimljene ploče
- `DNEVNIK.md` - dnevnik odluka
