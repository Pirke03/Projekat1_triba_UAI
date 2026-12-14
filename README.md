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
Za sada postoje tabla i geometrija (svaki fajl pokreće svoje testove):

```
python3 tabla.py
python3 geometrija.py
python3 pravila.py
```

(README će se dopunjavati kako projekat bude rastao.)

## Struktura
- `tabla.py` - klasa za tablu (dimenzije, izbačene tačke, ispis, snimanje u fajl)
- `geometrija.py` - kolinearnost, tačka na duži, tačke mreže na duži (preko nzd), presjek duži, dodir trouglova
- `pravila.py` - provjera dozvoljenog poteza, potrošene tačke
- `ploce/` - snimljene ploče
- `DNEVNIK.md` - dnevnik odluka
