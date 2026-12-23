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

**Aplikacija u pregledniku:**

```
python3 server.py          # tabla 8x10, čovjek protiv AI
python3 server.py 6 6      # druga dimenzija
python3 server.py ploce/test_ploca.txt   # posebna ploča iz fajla
```

pa otvoriti http://localhost:8000. Ne treba ništa instalirati, server koristi samo standardnu Python biblioteku.

U meniju lijevo se biraju dimenzije, ko igra (čovjek ili AI, za svakog igrača posebno, pa se
dobije čovjek protiv AI, AI protiv AI ili čovjek protiv čovjeka) i vrijeme AI-ja po potezu.
Posebna ploča: izbor oblika (krug, romb, krst) i/ili "Uredi ploču", pa klik na tačke koje se
izbacuju. Ploča se može snimiti u `.txt` fajl i učitati. Ispod table su strelice za pregled
partije potez po potez.

**Igra u konzoli** (čovjek protiv čovjeka): `python3 konzola.py 6 6`, potez se unosi kao `red1 kol1 red2 kol2 red3 kol3`.

**Slučajni protiv slučajnog:** `python3 igraci.py`

**Minimax protiv slučajnog** (i poređenje procjena, alfa-beta protiv običnog minimaxa): `python3 minimax.py`

**AI igrač** (provjere + kratka partija protiv slučajnog): `python3 ai.py`

**Eksperiment 5.1** (AI protiv slučajnog, 1000 partija na 6×6, 10×10 i 20×20):

```
python3 eksperiment_5_1.py                 # sve (dugo traje, vidi DNEVNIK)
python3 eksperiment_5_1.py 100 6x6 10x10   # manje partija / druge table
```

Rezultati idu u `rezultati/eksperiment_5_1.csv`, a potezi izgubljenih partija u `rezultati/porazi_5_1.txt`.
Svaka partija ima svoj seed i AI je ograničen brojem pregledanih duži (ne vremenom), pa ponovno pokretanje daje iste brojeve.

**Testovi** (svaki fajl pokreće svoje provjere):

```
python3 tabla.py
python3 geometrija.py
python3 pravila.py
python3 igra.py
python3 minimax.py
python3 ai.py
```

## Struktura
- `tabla.py` - klasa za tablu (dimenzije, izbačene tačke, ispis, snimanje u fajl, oblici ploče)
- `geometrija.py` - kolinearnost, okvir (brza predprovjera), tačka na duži, tačke mreže na duži (preko nzd), presjek duži, dodir trouglova
- `pravila.py` - provjera dozvoljenog poteza, potrošene tačke
- `igra.py` - stanje partije (ko je na potezu, odigrani trouglovi, kraj, pobjednik), generisanje svih poteza
- `konzola.py` - igra u konzoli, čovjek protiv čovjeka
- `igraci.py` - slučajni igrač (sa seedom), odigravanje partije između dva igrača
- `minimax.py` - prvi AI igrač: minimax s alfa-beta odsijecanjem do zadate dubine, procjene pozicije (mobilnost, paritet); za male table i poređenja
- `ai.py` - glavni AI igrač: graf slobodnih duži, alfa-beta s iterativnim produbljivanjem, ograničenje vremena ili rada po potezu, otvaranje na velikim tablama
- `eksperiment_5_1.py` - eksperiment 5.1 (AI protiv slučajnog)
- `rezultati/` - rezultati eksperimenata
- `server.py` - web server (JSON API) između preglednika i Pythona
- `web/` - grafički prikaz (HTML/CSS/JS)
- `ploce/` - snimljene ploče
- `DNEVNIK.md` - dnevnik odluka
