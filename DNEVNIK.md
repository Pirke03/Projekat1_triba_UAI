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

## 2026-12-23

Opet nekoliko dana pauze (od 19.12.), pa sam danas radio duže i uradio dijelove plana za više dana: alfa-beta, AI za velike table, meni u aplikaciji, posebne ploče, pregled partije i eksperiment 5.1.

**Alfa-beta (`minimax.py`, dan 9 plana).** Dodao sam odsijecanje u postojeći minimax (može se isključiti zbog poređenja). Uz alfa = najbolje što ja sigurno mogu dobiti i beta = najbolje što protivnik sigurno može dobiti, kad je alfa ≥ beta ostali potezi u čvoru ne mogu promijeniti rezultat. Provjera: na 15 pozicija (4×4 i 5×5, dubine 2 i 3) alfa-beta daje **istu vrijednost** kao obični minimax.

Redoslijed poteza: probao sam tri: slučajni, prvo "veliki" potezi (troše najviše tačaka) i prvo "mali". Ideja za "velike": veliki trougao ostavi protivniku najmanje poteza, pa je vjerovatno dobar potez, a alfa-beta najviše odsijeca kad je dobar potez prvi. Broj posjećenih čvorova (zbir po 5 pozicija):

| tabla, dubina | bez odsijecanja | alfa-beta, slučajni | alfa-beta, veliki | alfa-beta, mali |
|---|---|---|---|---|
| 4×4 prazna, d=2 | 199160 | 6320 | 5720 | 7315 |
| 4×4 poslije 1 poteza, d=3 | 6463 | 1332 | 883 | 1027 |
| 5×5 poslije 1 poteza, d=2 | 500492 (228 s) | 17762 | 10022 (5,8 s) | 12882 |

Izabrao sam "veliki". Usput sam vidio da se promijenio rezultat pariteta iz 19.12. (4×4: 8/20 umjesto 17/20 protiv slučajnog). Razlog je što paritet daje mnogo jednakih vrijednosti, a među jednakima se sada prvo bira veliki trougao, ne slučajan. Mobilnost je ostala ista (18/20). Rezultati od 19.12. su dobijeni sa slučajnim redoslijedom.

**AI za velike table (`ai.py`, dan 10 plana).** Mjerio sam generisanje svih poteza na 20×20 tokom partije slučajnih igrača: i kad ostane samo 1–5 poteza, traje ~0,05 s, jer svaki put provjerava sve parove slobodnih tačaka (na kraju ih ima još ~110, ali su skoro sve "zatvorene"). Broj slobodnih tačaka zato nije dobra mjera koliko je igre ostalo: partija se završila sa 107 slobodnih tačaka. S 0,05 s po čvoru pretraga ne može ići u dubinu.

*Graf slobodnih duži.* Poziciju pamtim kao graf: tačke su slobodne tačke, a dvije su spojene ako duž između njih ne dira nijedan trougao. Potez je trougao u grafu (tri duži, tačke nisu na istoj pravoj). Poslije poteza samo izbacim potrošene tačke i duži koje diraju novi trougao. Iz grafa izbacujem i duži koje nisu stranica nijednog mogućeg trougla, jer ni kasnije neće biti (graf se samo smanjuje). Pred kraj partije graf ima samo nekoliko desetina duži. 19.12. je filtriranje **poteza** bilo sporije od generisanja ispočetka. Ovdje filtriram **duži**, kojih je mnogo manje nego poteza, pa se isplati. Test: na 5 partija 6×7 graf daje isti skup poteza kao `igra.py` poslije svakog poteza.
- Graf je i ključ za tabelu riješenih pozicija: pozicija je potpuno određena grafom, jer oba igrača biraju iz istih poteza. Pamtim samo sigurne rezultate (pobjeda/poraz), jer oni ne zavise od dubine.
- **Greška koju sam našao:** prvo sam poziciju pamtio kao izgubljenu i kad je alfa-beta prekinuo petlju. Tada ostali potezi nisu ni pogledani, pa poraz nije dokazan. Popravljeno: poraz se pamti samo ako su pogledani svi potezi.
- **Greška (nađena čitanjem koda, prije prvog pokretanja):** vrijednost pobjede je bila 1000, kao u `minimax.py`, a "sigurna pobjeda" je bila sve iznad 900. Procjena je broj mogućih poteza, a u `ai.py` ih može biti i do 1500. Pozicija s puno poteza bi se tada računala kao dokazana pobjeda, pretraga bi stala, a pozicija bi se pogrešno upisala u tabelu riješenih. Popravljeno: pobjeda je 100 000, a "sigurno" je sve iznad 99 000.
- **Sporo čišćenje grafa (nađeno čitanjem koda, prije pokretanja):** prva verzija `ocisti_graf` je poslije svakog poteza ponovo provjeravala sve duži grafa. Na praznoj 20×20 to je ~80 000 duži, i to za svako dijete u pretrazi. Popravljeno: provjeravam samo tačke koje su izgubile neku duž, a kad izbacim duž ab, na provjeru opet idu a i b.
- **Prva proba AI-ja protiv slučajnog** (ograničenje 0,25 s po potezu, bez redoslijeda poteza): 6×6 15/20, 10×10 18/20, 20×20 4/6. Mala tabla je ispala najgora, što me navelo da pogledam poraze (vidi dolje).
- Pretragu sam napisao kao *negamax*: isti minimax, samo je vrijednost uvijek iz ugla igrača na potezu (moja vrijednost = −protivnikova), pa ima jedna grana umjesto dvije.

*Iterativno produbljivanje.* Dubina 1, 2, 3... dok ima vremena. Ako vrijeme istekne usred dubine, važi zadnja završena dubina, a njen najbolji potez se na sljedećoj dubini proba prvi.

*Previše poteza.* Na praznoj 20×20 ima ~10 miliona poteza. Ako ih u poziciji ima više od 1500, AI ne pretražuje, nego igra potez "otvaranja" (vidi dolje). Ispod 1500 poteza pretražuje sve poteze.

*Vrijeme ili "rad".* Prvo sam pretragu ograničio vremenom. Ali zadatak traži da se svaki broj može ponovo dobiti, a s vremenom ista partija ispadne drugačije na sporijem računaru ili kad računar radi još nešto. Onda sam probao broj čvorova. Na 20×20 se pokazalo da čvor s velikim grafom (700 duži) traje ~2 ms, a s malim skoro ništa, pa je isti broj čvorova trajao od 0 do 6 s. Na kraju sam izabrao **broj pregledanih duži** ("rad"): najviše vremena ode na pravljenje grafa djeteta, a ono pregleda sve duži roditelja. Na mom računaru je to ~430 000 duži u sekundi. (Test sa 30 000 čvorova po potezu na 10×10 i 20×20 nije završio ni za 10 minuta, pa sam ga prekinuo. Mjerenje je pokazalo da na 20×20 jedan potez sa samo 3000 čvorova traje do 5,7 s, jer su čvorovi s velikim grafom skupi.) U aplikaciji AI koristi vrijeme (korisnik ga bira u meniju), a u eksperimentima rad.

*Redoslijed poteza u pretrazi.* Za ovaj AI sam umjesto broja potrošenih tačaka uzeo **površinu** trougla. Veliki trougao siječe najviše duži, pa najprije ostavi protivnika bez poteza. Na 6×6 protiv slučajnog (40 partija, rad ograničen na 3000 čvorova): po površini 7 poraza, bez redoslijeda 11.

**Šta nije radilo:** sa 3000 čvorova je AI na 6×6 izgubio 4/20 partija. U svim porazima je imao 230–960 mogućih poteza i stigao samo do dubine 1, pa nije vidio da slučajni igrač ima potez poslije kojeg AI nema poteza. Na 6×6 su partije kratke (4–8 poteza), jer slučajni igrač igra velike trouglove. S redoslijedom po površini dubina 2 je stala u 3000 čvorova, a s 30 000 čvorova AI je u istoj poziciji za ~1 s dokazao pobjedu (dubina 4).

**Meni u aplikaciji (dan 11 plana).** Lijevo je meni: dimenzije (2–20), ko igra prvi, a ko drugi (čovjek ili AI, pa se dobiju sva tri načina igre) i vrijeme AI-ja po potezu. AI potez računa Python (`/api/ai`). JS samo vidi da je AI na potezu i zamoli server da odigra. Između AI poteza je pauza 0,4 s, da se AI protiv AI može pratiti, i postoji dugme za pauzu. Razmatrao sam da server sam igra AI poteze u posebnoj niti, ali onda bi preglednik morao stalno pitati za stanje. Ovako nema niti, a server i dalje sve provjerava (čovjek ne može poslati potez kad je AI na potezu). Ispod table piše dubina i vrijeme zadnjeg AI poteza i da li AI zna da pobjeđuje.

**Posebne ploče (dan 12 plana).** "Uredi ploču": klik na tačku je izbacuje ili vraća. Oblici (krug, romb, krst) su izbačene tačke van oblika. Računa ih Python (`napravi_oblik` u `tabla.py`), da bi se isti oblici mogli koristiti i u eksperimentima. Snimanje i učitavanje koriste isti tekstualni format kao `ploce/` (`.` i `x`). Fajl se snima u pregledniku (preuzimanje), a tekst pretvara Python. Učitavanje provjerava fajl (dimenzije 1–20, dovoljno redova, samo `.` i `x`) i javlja grešku umjesto da napravi pogrešnu ploču.

**Pregled partije (dan 13 plana).** Strelice ispod table: na početak, potez nazad, naprijed, na kraj. JS ne zna koje tačke potrošiti (to traži nzd iz `geometrija.py`), pa server u stanju šalje i potrošene tačke za svaki potez posebno. Na zadnjem potezu se pregled vraća na igru uživo, a dok je pregled uključen, klikovi na tablu ne rade. Zadnji odigrani trougao je nacrtan deblje.
- API sam testirao `curl`-om: potez čovjeka kad je AI na potezu se odbija, AI protiv AI odigra partiju 7×9 s izbačenim tačkama do kraja, pogrešne dimenzije, nepoznat igrač, tačka van table i neispravan fajl ploče se odbijaju s porukom.

**Otvaranje na velikim tablama.** Dok ima više od 1500 poteza, AI ne pretražuje. Probao sam tri pravila:
- "mali": najmanji trougao (3 susjedne tačke). Ideja je da troši najmanje tačaka i ne kvari tablu.
- "slucajni": slučajan potez iz grafa.
- "veliki": od 50 slučajnih poteza onaj s najvećom površinom. Ideja je da se partija brže približi kraju, gdje AI pretražuje.

Prvo sam uporedio budžete rada (300 000 i 1 000 000 duži po potezu) za "mali" i "slucajni". Na 6×6 je s 300 000 bilo 8 i 5 poraza od 40, a s 1 000 000 po 2. Zato eksperiment koristi 1 000 000 (~2 s po potezu). Onda sam, sa 1 000 000, uporedio sva tri otvaranja (porazi):

| otvaranje | 10×10 (40 partija) | 20×20 (10 partija) |
|---|---|---|
| mali | 6 | 1 |
| slucajni | 4 | 2 |
| veliki | 3 | 4 |

Razlike su male i idu u različitim smjerovima na dvije table, pa ih ne mogu razlikovati od slučajnosti (premalo partija). Izabrao sam **slučajno otvaranje**, jer je najjednostavnije, a nijedno drugo nije pokazalo da je bolje. Primijetio sam i da otvaranje "mali" na 20×20 čini partiju jako dugom (78 poteza u jednoj partiji), pa AI dugo ostaje s velikim grafom. Ovo nije riješeno. Pravo pitanje je kako igrati dok je tabla velika, a to ostaje za analizu poraza.

**Eksperiment 5.1 (`eksperiment_5_1.py`, dan 14 plana).** AI (rad 1 000 000 duži po potezu, slučajno otvaranje) protiv slučajnog igrača, 1000 partija na 6×6, 10×10 i 20×20. U parnim partijama AI igra prvi, u neparnim drugi. Partija i koristi seed i za AI i 100000 + i za slučajnog igrača. Partije su nezavisne, pa se igraju paralelno (`multiprocessing`, sva jezgra). Rezultat ne zavisi od broja procesa, jer svaka partija ima svoje seedove, a AI je ograničen radom, ne vremenom. Proba s 8 partija pokrenuta dva puta dala je isti rezultat.
- Zašto 1 000 000 duži (~2 s po potezu, a samo dok ima ≤1500 poteza): manji budžet je na 6×6 davao primjetno više poraza, a veći bi eksperiment produžio na više sati. Procjena trajanja s ovim budžetom je ~2 sata na 8 jezgara.

## 2026-12-24

**Greška: eksperiment 5.1 je pao na 20×20.** 6×6 i 10×10 su završili (948/1000 i 877/1000), a na 20×20 je AI pao s `IndexError` u `slucajni_potez`: izabrao je tačku iz grafa koja nema nijednog susjeda. Uzrok je u `graf_poslije_poteza`. Svaku duž gledam samo jednom, iz manje tačke (a < b). Kad je ta manja tačka potrošena, preskočio sam je, ali njene susjede nisam stavio na čišćenje, pa su u grafu ostajale tačke bez susjeda i beskorisne duži. Potezi su i dalje bili ispravni (test "isti potezi kao `igra.py`" je prolazio), jer trougao traži sve tri duži. Zato se greška vidjela tek u otvaranju na 20×20.
- Popravka: kad je tačka potrošena, svi njeni nepotrošeni susjedi idu na čišćenje.
- Novi, jači test: graf dopunjavan potez po potez mora biti **jednak** grafu napravljenom ispočetka iz stanja igre. Stari kod pada na tom testu (5 pozicija se razlikovalo), novi prolazi. Prethodni test je provjeravao samo poteze, a ne i sam graf, pa ovo nije uhvatio.
- Rezultate za 6×6 i 10×10 iz prvog pokretanja ne koristim. Partije su bile po pravilima, ali popravljeni AI pretražuje malo drugačije (tabela riješenih pozicija ima druge ključeve), pa se ti brojevi ne bi mogli ponoviti sa sadašnjim kodom. Eksperiment sam pokrenuo ispočetka.

**Rezultati eksperimenta 5.1** (`python3 eksperiment_5_1.py`, AI: rad 1 000 000 duži po potezu, slučajno otvaranje; završeno 25.12.):

| tabla | AI prvi | AI drugi | ukupno | prosječno poteza u partiji |
|---|---|---|---|---|
| 6×6 | 469/500 | 476/500 | 945/1000 | 6,4 |
| 10×10 | 441/500 | 441/500 | 882/1000 | 17,1 |
| 20×20 | 393/500 | 410/500 | 803/1000 | 67,1 |

- Vremena u `rezultati/eksperiment_5_1.csv` (kolona `sekundi`) i trajanje u ispisu (99, 490 i 1349 min) **nisu tačna**. Laptop je na bateriji više puta otišao na spavanje dok je eksperiment radio. Na same rezultate to ne utiče, jer je AI ograničen radom, a ne vremenom. U prvom pokretanju, dok je računar bio budan, 6×6 je trajalo 6,6 min, a 10×10 24,3 min.
- Što je tabla veća, AI je slabiji: na 20×20 izgubi skoro svaku petu partiju. Moje objašnjenje, koje još treba provjeriti: na 20×20 AI pretražuje samo dok ima ≤1500 poteza, a do tada igra slučajno (otvaranje), isto kao protivnik. Kad počne pretraživati, pozicija je možda već izgubljena, a graf je još velik, pa ni s 1 000 000 duži ne stigne duboko.
- Na 6×6 i 10×10 nema velike razlike između igre kao prvi i kao drugi. Na 20×20 AI kao prvi izgubi 107, a kao drugi 90 partija.
- Potezi svih 370 izgubljenih partija su u `rezultati/porazi_5_1.txt`. Svaki poraz treba pogledati, to je sljedeći korak (analiza poraza, dan 15 plana).
