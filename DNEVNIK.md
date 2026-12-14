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

## 2026-12-14

**Presjek duži (`duzi_se_sijeku` u `geometrija.py`).** Pravila kažu da stranice dva trougla ne smiju imati *nijednu* zajedničku tačku, pa se kao presjek računa i dodir (kraj jedne duži na drugoj) i preklapanje dvije duži na istoj pravoj. Koristim isti vektorski proizvod kao juče: duži se sijeku ako su krajevi svake s različitih strana druge, a posebni slučajevi su kad je orijentacija 0 (tada provjerim leži li kraj na drugoj duži). Razmatrao sam i rješavanje sistema jednačina za presječnu tačku (parametri `t` i `u`), ali to traži razlomke i poseban slučaj za paralelne duži. Tu verziju (s `Fraction`) sam zadržao samo u testu i na 5000 slučajnih parova (seed 3) obje daju isti rezultat. Važno: presjek ne mora biti tačka mreže (npr. duži (0,0)-(2,1) i (2,0)-(0,1) se sijeku u (1, 0.5)), zato nije dovoljno gledati samo tačke mreže na dužima.

**Dodir trouglova.** Dva trougla se dodiruju ako se neka od 3×3 parova stranica siječe. Namjerno NE provjeravam da li je jedan trougao unutar drugog, jer pravila to dozvoljavaju ako se ne dodiruju.

**Dozvoljen potez (`pravila.py`).** `provjeri_potez` redom provjerava: da li su tačke na tabli, da nisu izbačene, da nisu već iskorištene, da nisu na istoj pravoj, i na kraju da se novi trougao ne dodiruje ni s jednim starim. Vraća i razlog odbijanja, jer će GUI morati reći igraču zašto potez nije dozvoljen.
- "Potrošene" tačke su vrhovi i sve tačke mreže na stranicama odigranih trouglova. Provjera vrhova je zapravo već pokrivena provjerom dodira (vrh na staroj stranici = dodir), ali je brza i daje jasniju poruku, pa sam je ostavio prvu.
- Izbačena tačka ne smije biti vrh, ali stranica smije preći preko nje, pa se izbačene tačke ne gledaju u provjeri dodira.
- Za sada se potrošene tačke računaju ispočetka pri svakoj provjeri. To je sporo kad bude puno poteza (AI će provjeravati hiljade poteza), pa ću ih u stanju igre (sutra) čuvati u skupu i dopunjavati poslije svakog poteza.

**Šta nije radilo:** u jednom testu sam pogrešno očekivao da je trougao (2,2),(2,3),(3,2) unutar trougla (0,0),(0,5),(5,0) bez dodira, a tačke (2,3) i (3,2) leže na hipotenuzi. Kod je bio u pravu, test je popravljen.
