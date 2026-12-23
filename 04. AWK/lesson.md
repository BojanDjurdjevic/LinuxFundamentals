# AWK

U ovoj lekciji nastavljamo rad sa `grep` komandom i upoznajemo `pipe`, `xargs` i `awk`.

Cilj je da naučimo kako da kombinujemo komande, filtriramo redove, izdvajamo kolone i formatiramo rezultate.

## 1. Pipe operator (`|`)

Pipe prosleđuje standardni izlaz (`stdout`) jedne komande na standardni ulaz (`stdin`) sledeće komande.

```bash
ls | grep 'results.txt'
ls | grep 'r'
```

Prva komanda prikazuje redove izlaza komande `ls` koji odgovaraju zadatom obrascu, a druga redove koji sadrže slovo `r`.

![Pipe Linux Commands - pipes](./screenshots/pipes.png)

Ovo je korisno kada, recimo, želimo da proverimo da li se određena slika nalazi u nekom folderu.

Ako želimo doslovno podudaranje sa imenom `results.txt` na zasebnom redu, možemo koristiti:

```bash
ls | grep -Fx 'results.txt'
```

- `-F` -> običan tekst, bez tumačenja regularnih izraza.
- `-x` -> podudaranje sa celim redom.

### Vežba — prikazati sva imena koja se završavaju na `.txt`

```bash
ls | grep '\.txt$'
```

| Deo obrasca | Značenje |
|-------------|----------|
| `\.` | Doslovna tačka |
| `txt` | Tekst koji tražimo |
| `$` | Kraj reda |

U vežbi sam pokušao i:

```bash
ls | grep .txt
```

Ovo može dati očekivani rezultat na jednostavnom skupu imena, ali nije isto što i prethodna komanda. U regularnom izrazu tačka označava bilo koji pojedinačni karakter, a bez `$` ne proveravamo da li se ime završava na `.txt`.

Napomena: `ls | grep` filtrira prikaz komande `ls`, ne proverava tip objekta. Može prikazati i folder sa nastavkom `.txt`, a podrazumevano ne prikazuje skrivene stavke. Za pouzdanu pretragu fajlova koristićemo `find` (vidi `addition.md`).

## 2. XARGS

Ako želimo da pronađemo `.txt` fajlove, a zatim da u njima pretražimo sadržaj, možemo kombinovati `grep` i `xargs`.

```bash
ls | grep '\.txt$' | xargs grep 'a'
```

![Xargs Linux Commands - xargs](./screenshots/xargs.png)

| Komanda | Značenje |
|---------|----------|
| `ls` | Izlistaj vidljive stavke u trenutnom folderu |
| `grep '\.txt$'` | Zadrži redove sa imenima koja se završavaju na `.txt` |
| `xargs grep 'a'` | Pretvori primljena imena u argumente komande `grep` i prikaži redove sa slovom `a` |

Dakle, pipe prosleđuje podatke na standardni ulaz, dok `xargs` od tih podataka pravi argumente nove komande.

VAŽNO: ovo je školski primer koji radi za jednostavna imena fajlova. Običan `xargs` razdvaja argumente i po razmacima, pa ime poput `my notes.txt` može biti pogrešno protumačeno. Takođe, parsiranje ispisa `ls` nije pouzdano za sva moguća imena. Bezbedniju varijantu pomoću `find` i `xargs -0` imamo u `addition.md`.

## 3. AWK — izdvajanje kolona

`awk` je alat i jezik za obradu teksta. Podrazumevano čita ulaz red po red, a svaki red razdvaja na polja prema razmacima i tabulatorima (preciznije, podrazumevani separator je whitespace).

Napravili smo fajl `data.txt` sa podacima poput ovih:

| Ime | Ocena | Datum |
|-----|-------|-------|
| Bojan | 10 | 09.05.2027 |
| Jelena | 8 | 05.05.2027 |
| Marko | 9 | 02.05.2027 |

Za primere ispod pretpostavljamo da `data.txt` sadrži tri reda podataka bez zaglavlja, razdvojena razmacima (ne Markdown tabelu):

```text
Bojan 10 09.05.2027
Jelena 8 05.05.2027
Marko 9 02.05.2027
```

Ako želimo da ispišemo samo imena:

```bash
awk '{print $1}' data.txt
```

![Awk Linux Commands - awk](./screenshots/awk.png)

| Oznaka | Značenje |
|--------|----------|
| `$0` | Ceo trenutni red |
| `$1` | Prvo polje (ime) |
| `$2` | Drugo polje (ocena) |
| `$3` | Treće polje (datum) |

Navodnici oko AWK programa sprečavaju Shell da proširi `$1`, `$2` i druge oznake pre nego što stignu do `awk`-a.

## 4. AWK — filtriranje redova

ALI — šta ako želimo da ispišemo samo redove gde su ocene veće od 8?

```bash
awk '$2 > 8 {print $1, $2, $3}' data.txt
```

| Deo komande | Značenje |
|-------------|----------|
| `$2 > 8` | Izaberi redove čija je ocena veća od 8 |
| `{print ...}` | Akcija koja se izvršava za izabrane redove |
| `$1, $2, $3` | Ispiši prva tri polja, razdvojena izlaznim separatorom (podrazumevano razmak) |

Rezultat:

```text
Bojan 10 09.05.2027
Marko 9 02.05.2027
```

Ako fajl stvarno sadrži zaglavlje kao prvi red, možemo ga preskočiti:

```bash
awk 'NR > 1 && $2 > 8 {print $1, $2, $3}' data.txt
```

`NR` predstavlja redni broj pročitanog reda. Nemoj dodavati `NR > 1` ako fajl nema zaglavlje, jer bi tada preskočio prvi pravi podatak.

### Vežba — naći osobu kojoj je datum ispita 05.05.2027.

Prvi pokušaj:

```bash
awk '$3 == 05.05.2027 {print $1} data.txt'
```

U beleškama sam zapisao komandu koja nije vratila očekivano ime. Datum nije jedan numerički literal; ovakav izraz nije ispravan način poređenja sa tekstualnim datumom. U zapisu je i `data.txt` ostao unutar jednostrukih navodnika, iako treba da bude argument komande izvan AWK programa. Zavisno od implementacije i tačnog unosa, neispravan zapis može izazvati i sintaksičku grešku.

Ispravno:

```bash
awk '$3 == "05.05.2027" {print $1}' data.txt
```

Rezultat:

```text
Jelena
```

![Awk Linux Commands - awk2](./screenshots/awk2.png)

Unutrašnje dvostruke navodnike koristimo za string unutar AWK programa, dok su spoljašnji jednostruki navodnici namenjeni Shell-u.

## 5. Jedan realan primer AWK-a — komanda `df`

```bash
df
```

Komanda `df` prikazuje zauzet i raspoloživ prostor na filesystemima (ne veličinu pojedinačnih fajlova i foldera).

![Df Linux Commands - df](./screenshots/df.png)

Ako želimo čitljiviji format:

```bash
df -h
```

`-h` (human-readable) prikazuje veličine sa oznakama poput `K`, `M` i `G`. Na GNU/Linux-u koristi stepene broja 1024 (dakle binarne jedinice poput KiB, MiB i GiB).

Tipične kolone izlaza komande `df -h` (pretpostavljamo standardan ispis bez razmaka u nazivu filesystema):

| Kolona | Značenje |
|--------|----------|
| `$1` | Filesystem |
| `$2` | Size — ukupan kapacitet |
| `$3` | Used — zauzeti prostor |
| `$4` | Avail — raspoloživi prostor |
| `$5` | Use% — procenat zauzetosti |
| `$6` | Mounted on — mesto montiranja (u jednostavnom ispisu) |

Pošto nam često ne treba sve, možemo izdvojiti naziv filesystema i raspoloživi prostor:

```bash
df -h | awk '{print $1, $4}'
```

![Awk Linux Commands - awk3](./screenshots/awk3.png)

### Numerička konverzija pomoću `+0`

Ako želimo da izdvojimo numerički deo kolone Size:

```bash
df -h | awk 'NR > 1 {print $2+0}'
```

Dodavanjem `0` prisiljavamo AWK da vrednost tretira kao broj. Ovo **nije zaokruživanje** niti konverzija jedinica.

Na primer:

| Ulaz | Rezultat `+0` |
|------|----------------|
| `4.5G` | 4.5 |
| `512M` | 512 |
| `800K` | 800 |

Važno: `512M` i `4.5G` nisu sada izraženi u istoj jedinici. Izgubili smo oznake jedinica, pa te brojeve ne smemo direktno porediti kao jednake jedinice.

Možemo izdvojiti samo one prikazane veličine koje se završavaju na `G` i čiji je numerički deo veći od 1:

```bash
df -h | awk 'NR > 1 && $2+0 > 1 && $2 ~ /G$/ {print $2+0}'
```

- `&&` -> logičko I (svi uslovi moraju biti ispunjeni).
- `~` -> vrednost odgovara regularnom izrazu.
- `/G$/` -> oznaka `G` na kraju polja.
- `> 1` -> strogo više od 1, ne uključuje tačno 1.

![Awk Linux Commands - awk4](./screenshots/awk4.png)

Ovo je vežba filtriranja prikazanih vrednosti. Za precizno poređenje kapaciteta (uključujući veličine prikazane u drugim jedinicama) bolje je koristiti `df -k`.

## 6. Vežbe sa raspoloživim prostorom (Available)

### Vežba — pronaći filesysteme sa manje od 5 GiB slobodnog prostora

U mojim prvobitnim beleškama stajao je uslov `>`, iako tekst zadatka kaže **manje od 5**. Znak `>` bi pronašao suprotan skup rezultata.

Koristimo `df -Pk`, kako bismo eksplicitno dobili blokove od 1024 bajta i po jedan red za svaki filesystem. Opcija `-P` koristi POSIX format ispisa.

```text
1 GiB = 1024 MiB = 1024 * 1024 KiB
5 GiB = 5 * 1024 * 1024 KiB = 5242880 KiB
```

```bash
df -Pk | awk 'NR > 1 && $4 < 5242880 {print $1, $4}'
```

Ili:

```bash
df -Pk | awk 'NR > 1 && $4 < 5*1024*1024 {print $1, $4}'
```

Kada posle uslova ne navedemo akciju, podrazumevana akcija AWK-a je ispis celog izabranog reda:

```bash
df -Pk | awk 'NR > 1 && $4 < 5*1024*1024'
```

Ako zaista želimo filesysteme sa **više od 5 GiB**, tada koristimo `>`:

```bash
df -Pk | awk 'NR > 1 && $4 > 5*1024*1024 {print $1, $4}'
```

![Awk Linux Commands - awk5](./screenshots/awk5.png)

### Vežba — isti rezultat izraziti u GiB

```bash
df -Pk | awk 'NR > 1 && $4 < 5*1024*1024 {print $1, ($4/1024/1024) " GiB"}'
```

Deljenjem vrednosti u KiB sa `1024*1024` dobijamo GiB. U AWK-u se dva susedna izraza bez zareza mogu spojiti (konkatenacija), kao broj i string `" GiB"` u ovom primeru.

![Awk Linux Commands - awk6](./screenshots/awk6.png)

Napomena: originalni screenshotovi su zadržani kao dokumentacija vežbe; moguće je da prikazuju prvobitni uslov `>` i oznaku `G` umesto ovde korigovanih komandi.

## 7. Printf — formatiranje rezultata

`print` je dovoljan za jednostavan ispis, dok nam `printf` omogućava preciznije formatiranje.

Ispravna sintaksa je da posle format stringa navedemo zarez i odgovarajuću vrednost:

```bash
df -Pk | awk 'NR > 1 && $4 < 5*1024*1024 {printf "%f GiB\n", $4/1024/1024}'
```

`%f` prikazuje decimalni broj sa fiksnom decimalnom tačkom (podrazumevano šest decimala).

Ako želimo samo dve decimale:

```bash
df -Pk | awk 'NR > 1 && $4 < 5*1024*1024 {printf "%s: %.2f GiB\n", $1, $4/1024/1024}'
```

![Awk Linux Commands - awk7](./screenshots/awk7.png)

| Oznaka | Značenje |
|--------|----------|
| `%s` | String |
| `%f` | Broj u decimalnom formatu |
| `%.2f` | Broj formatiran na dve decimale |
| `\n` | Novi red |

Za razliku od `print`, `printf` ne dodaje novi red automatski.

Prvobitni zapis `printf "%f" $4/1024/1024 "G"` nije ispravan za željeni rezultat: bez zareza se izrazi mogu spojiti u format string, umesto da vrednost bude prosleđena kao argument za `%f`.

## 8. Domaći zadatak — obrada activity log-a

Imamo fajl `activity_log.txt`. Na Ubuntu-u sam ga kopirao iz projekta u `~/Documents` i preimenovao u `activity.txt`.

> Prikazati samo uspešne LOGIN aktivnosti.
>
> Od njih izdvojiti samo aktivnosti IT odeljenja.
>
> Prikazati samo imena korisnika.

Fajl sadrži šest polja po redu, bez zaglavlja:

| Polje | Značenje |
|-------|----------|
| `$1` | Datum |
| `$2` | Vreme |
| `$3` | Korisnik |
| `$4` | Aktivnost |
| `$5` | Status |
| `$6` | Odeljenje |

### Moje rešenje

Korigovani zapis moje komande (nedostajao je završni dvostruki navodnik iza `SUCCESS` u beleškama):

```bash
cat activity.txt | awk '$4 == "Login" && $5 == "SUCCESS" && $6 == "IT" {print $3}'
```

Rezultat:

```text
Marko
```

![Awk Linux Commands - awk8](./screenshots/awk8.png)

Pošto `awk` može direktno da čita fajl, ista logika može se napisati i kraće, bez `cat`:

```bash
awk '$4 == "Login" && $5 == "SUCCESS" && $6 == "IT" {print $3}' activity.txt
```

### Mentorovo rešenje (kako je zapisano u mojim beleškama)

```bash
grep SUCCESS activity.txt | grep 'IT' | grep 'Login' | awk '{print $1}'
```

Za ovaj konkretan fajl postoje dve napomene:

1. Ime korisnika je u trećem polju (`$3`), ne u prvom (`$1`), koje predstavlja datum.
2. `grep` pretražuje red u celini; ne proverava da li je reč `IT` zaista u polju za odeljenje, odnosno `SUCCESS` u polju za status.

Ispravka kolone, uz očuvanje mentorovog pristupa:

```bash
grep SUCCESS activity.txt | grep 'IT' | grep 'Login' | awk '{print $3}'
```

Na datom skupu podataka i ova komanda vraća `Marko`, ali AWK rešenje sa preciznim poređenjem polja bolje odgovara zahtevu zadatka i pouzdanije je za buduće podatke.

## 9. Najvažnije za zapamtiti

- Pipe (`|`) povezuje standardni izlaz prve komande sa standardnim ulazom sledeće.
- `xargs` pretvara primljene podatke u argumente komande; treba voditi računa o imenima fajlova sa razmacima.
- `grep` je odličan za filtriranje redova, a `awk` i za izdvajanje, filtriranje i obradu pojedinačnih polja.
- Osnovna struktura AWK programa je `uslov {akcija}`.
- `$0` je ceo red, `$1`, `$2` itd. su polja, a `NR` je broj reda.
- `+0` vrši numeričku konverziju, ne zaokruživanje ni pretvaranje jedinica.
- `df -h` je dobar za ljudski pregled; `df -Pk` je pogodniji za numeričku obradu raspoloživog prostora.
- `printf` formatira izlaz; zarez odvaja format od vrednosti, a `\n` dodaje novi red.
