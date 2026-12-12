# Dnevnik odluka

## 2026-12-12

**Jezik i tehnologija.** Razmatrao sam Python, Javu i C++. C++ bi bio najbrži za pretragu, ali ga najslabije znam i GUI je kompliciraniji. Java ima Swing, ali je više koda za iste stvari. Izabrao sam **Python**, jer ga najbolje znam i brzo se pišu i testiraju stvari. Za grafiku ću koristiti **pygame** (alternativa je bila tkinter, ali u pygame je lakše crtati tačke i linije i obrađivati klikove). Rizik: Python je spor, pa će na 20×20 biti problem s brojem mogućih poteza. To ću rješavati kasnije.

**Predstavljanje table.** Tačka je par `(red, kolona)`. Tabla pamti `m`, `n` i skup izbačenih tačaka. Razmišljao sam o matrici 0/1 za izbačene tačke, ali skup je jednostavniji za provjeru (`tacka in izbacene`) i ne treba ga mijenjati kad se mijenja veličina. Ograničio sam tablu na najviše 20×20, kako piše u zadatku.

**Snimanje ploče.** Posebne ploče snimam u tekstualni fajl: prva linija `m n`, zatim redovi sa `.` (tačka) i `x` (izbačena). Tako se ploča može napraviti i ručno u editoru.

**Šta nije urađeno:** drugačiji oblici ploče (ne pravougaoni) za sada se mogu dobiti samo izbacivanjem tačaka. Mislim da je to dovoljno, jer se svaki oblik unutar 20×20 može tako napraviti.
