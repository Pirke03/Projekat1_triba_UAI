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
Za sada postoji samo tabla:

```
python3 tabla.py
```

(README će se dopunjavati kako projekat bude rastao.)

## Struktura
- `tabla.py` - klasa za tablu (dimenzije, izbačene tačke, ispis, snimanje u fajl)
- `ploce/` - snimljene ploče
- `DNEVNIK.md` - dnevnik odluka
