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

## 2026-12-19

Pet dana nisam radio na projektu (od 14.12.), pa sam danas u jednom danu uradio dijelove plana predviđene za 4 dana: stanje igre, slučajnog igrača, server i grafički prikaz s klikovima.

**Stanje igre (`igra.py`).** Klasa `Igra` pamti tablu, odigrane trouglove, ko je koji odigrao i ko je na potezu. Potrošene tačke čuvam u skupu i dopunjavam poslije svakog poteza (kako sam planirao 14.12.), a `provjeri_potez` sada može primiti gotov skup, pa ga ne računa ispočetka. Nedozvoljen potez se ne odigra i stanje ostaje isto. Kraj igre: igrač na potezu nema dozvoljen potez i gubi. Za to nije potrebno generisati sve poteze, dovoljno je naći jedan, a rezultat pamtim dok se ne odigra novi potez.

**Generisanje svih poteza.** Najjednostavnije je proći kroz sve trojke slobodnih tačaka i za svaku pozvati `provjeri_potez`. Ali ista duž (npr. `ab`) se pojavljuje u mnogo trouglova, pa je pitanje "dira li duž `ab` neki stari trougao" računato mnogo puta. Zato rezultat za svaki par tačaka pamtim u rječniku, i trojku uopšte ne gledam ako par `ab` ne valja. Provjera: na 2×2 ima 4 poteza, na 3×3 ima 76 (84 trojke minus 8 na istoj pravoj), a na 6×6 s dva odigrana trougla generator daje isti skup od 410 poteza kao provjera svih trojki preko `pravila.py`.

**Konzolna igra (`konzola.py`).** Potez se unosi kao 6 brojeva. Ovo je samo za testiranje pravila prije GUI-ja.

**Slučajni igrač (`igraci.py`).** Mora birati *slučajan dozvoljen potez* i primati seed (zbog ponovljivosti eksperimenata). Ima svoj `random.Random(seed)`, da ne zavisi od globalnog `random`. Prva ideja je bila generisati sve poteze i izabrati jedan, ali na praznoj 20×20 ima oko 10 miliona trojki tačaka. Zato biram slučajne trojke slobodnih tačaka dok ne naiđem na dozvoljenu. Pošto je svaka trojka jednako vjerovatna, svaki dozvoljen potez je jednako vjerovatan, isto kao da sam izabrao iz liste svih. Ako ni poslije N pokušaja ne nađem potez, generišem sve i biram iz liste.
- **Šta nije radilo:** s N = 500 partija slučajni protiv slučajnog na 20×20 trajala je ~14 s. Profiler je pokazao da skoro sve vrijeme odlazi na generisanje svih poteza pred kraj partije (12 miliona poziva `duzi_se_sijeku`). Dvije popravke:
  1. Okvir (pravougaonik) oko duži i oko trougla: ako se okviri ne preklapaju, presjek je nemoguć i ne računam ga. Sa ovim je partija trajala ~7 s.
  2. Broj pokušaja: izmjerio sam prosječno vrijeme partije na 20×20 (3 partije) za N = 500: 7,3 s, N = 3000: 3,3 s, N = 10000: 4,1 s, N = 30000: 5,8 s. Izabrao sam 3000. S više pokušaja se rjeđe generišu svi potezi, ali previše pokušaja na kraju partije (kad stvarno nema poteza) troši više vremena nego generisanje.
- Slučajni protiv slučajnog (`python3 igraci.py`): 4×4: prvi pobijedio 130/200; 6×6: 89/200; 10×10: 27/50; 20×20: 4/10. Ovo još nije eksperiment, samo provjera da sve radi do kraja.
- Ostaje problem: kraj partije na 20×20 je i dalje skup. Kad bude AI igrač, to ću opet mjeriti (eksperiment 5.1 traži 1000 partija na 20×20).

**Server (`server.py`).** U planu je bio Flask. Odlučio sam se za `http.server` iz standardne biblioteke: za tri putanje (stanje, potez, nova partija) Flask nije potreban, a ovako se projekat pokreće bez instaliranja ičega, što je bitno da bi svako mogao ponovo pokrenuti projekat. Cijena je malo više koda (ručno slanje JSON-a i fajlova). Server pamti jednu partiju (jedan korisnik), sluša samo na `127.0.0.1` i daje samo fajlove iz foldera `web/`.

**Grafički prikaz (`web/`).** Razmatrao sam canvas i SVG. Izabrao sam **SVG**, jer je svaka tačka poseban element koji može imati svoj klik, pa ne moram računati koju je tačku korisnik kliknuo iz koordinata miša. Izgled je kao na slici u zadatku: tamna pozadina, plavi (igrač 1) i narandžasti (igrač 2) trouglovi, crveni vrhovi, tamnije potrošene tačke i bočne linije u boji igrača na potezu. Izbačene tačke su mali sivi x.

**Potez klikom.** Igrač klikne tri tačke (ponovni klik poništava izbor), JS ih pošalje serveru, a **pravila provjerava samo Python**. JS ne zna pravila, samo prikazuje poruku koju vrati server (npr. "tacka (0, 0) je vec iskoristena"). Tako su pravila na jednom mjestu i aplikacija ne može dozvoliti potez koji Python ne bi dozvolio.
- Testirao sam API preko `curl`-a (dozvoljen i nedozvoljen potez, pogrešan JSON, pokušaj čitanja fajla van `web/`) i cijelu partiju na 4×4 do kraja.

### 2026-12-19, nastavak (dan 8 plana): minimax

**Poništavanje poteza (`Igra.vrati_potez`).** Minimax mora probati potez, procijeniti poziciju i vratiti potez. Kopiranje cijele igre za svaki čvor bilo bi sporo, pa sam dodao `vrati_potez`. Tačke vraćenog trougla samo izbacim iz skupa potrošenih. To je sigurno jer se trouglovi ne smiju dodirivati, pa nijedna tačka ne pripada obodu dva trougla. Test: odigraj pa vrati daje isto stanje i iste moguće poteze.

**Minimax (`minimax.py`).** Osnovni minimax bez odsijecanja, do zadate dubine. Vrijednost je uvijek iz ugla AI igrača: na njegovom potezu bira maksimum, na protivnikovom minimum.
- Kraj igre: igrač na potezu bez poteza gubi, vrijednost ±1000. Dodajem i preostalu dubinu, da AI bira bržu pobjedu i što kasniji poraz.
- Poseban slučaj: ako u poziciji postoji **tačno jedan** potez, igrač na potezu sigurno pobjeđuje. Poslije poteza mogući potezi su podskup dosadašnjih bez odigranog, dakle prazan skup. Ovo se prepozna bez spuštanja za još jedan nivo.
- Kad je više poteza jednako dobro, AI bira slučajno među njima (svoj `random.Random(seed)`), da ne igra uvijek isto, a da partija bude ponovljiva.

**Procjena.** U planu je pisalo "razlika broja mogućih poteza". Kad sam počeo pisati, vidio sam da to u Tribi nema smisla: oba igrača biraju iz **istog** skupa poteza (potez ne pripada igraču), pa bi razlika uvijek bila 0. Napravio sam dvije procjene i izmjerio ih:
1. **mobilnost**: broj mogućih poteza, pozitivan ako sam ja na potezu, negativan ako je protivnik (što manje izbora ostavim protivniku, to bolje).
2. **paritet**: gornja granica broja preostalih poteza je (slobodne tačke) // 3. Ako je neparna, igrač na potezu bi odigrao zadnji potez.

Rezultati (`python3 minimax.py`, pola partija AI igra prvi, pola drugi):

| tabla | dubina | mobilnost vs slučajni | paritet vs slučajni |
|---|---|---|---|
| 3×4 | 2 | 18/20 | 18/20 |
| 4×4 | 1 | 18/20 | 17/20 |
| 5×5 | 1 | 16/20 | 10/20 |

Mobilnost protiv pariteta direktno (4×4, dubina 1): 34/40 za mobilnost. Na malim tablama razlike skoro nema, jer tamo odluku donose kraj igre i pravilo "tačno jedan potez". Na 5×5 je paritet na nivou slučajnog igrača. Granica (slobodne // 3) je previše gruba, jer stranice troše i tačke između vrhova. Zadana procjena je mobilnost.

**Šta nije radilo: ubrzanje filtriranjem poteza.** Dubina 2 na 4×4 trajala je ~3,6 s po partiji. Profiler je pokazao da skoro sve vrijeme odlazi na generisanje svih poteza u svakom čvoru (8459 čvorova za jedan potez). Ideja je bila da dijete ne generiše poteze ispočetka, nego da od roditeljeve liste zadrži poteze koji ne diraju novi trougao. Napisao sam to i test je pokazao da daje isti skup poteza kao generator, ali je bilo **sporije**. Cijeli test sam morao prekinuti poslije 10 minuta. Mjerenje: 20 puta generisanje poteza poslije jednog poteza na 4×4 trajalo je 0,01 s, a filtriranje istih 20 lista 0,06 s. Razlog: generator pamti rezultat za svaki **par tačaka** (na 4×4 ima ~120 parova), a filtriranje radi punu provjeru dodira dva trougla (9 parova stranica) za svaki od ~500 poteza. Vratio sam generisanje ispočetka. Pravo ubrzanje treba doći od alfa-beta odsijecanja (sljedeći dan), koje smanjuje broj čvorova.

**Ostaje:** dubina 1 na 5×5 traje ~1,3 s po partiji, a na 10×10 i 20×20 minimax ovako ne može ni prvi potez, jer na praznoj 20×20 ima ~10 miliona trojki. To je dan 10 (ograničen skup kandidata, iterativno produbljivanje).
