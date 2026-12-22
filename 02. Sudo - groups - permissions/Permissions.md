# Permisije

Za svaki fajl i folder možemo definisati dozvole (permissions) i tako odrediti ko sme da čita, menja ili izvršava određeni fajl, odnosno pristupa određenom folderu.

## Osnovne permisije – r, w, x

Iste oznake koristimo za fajlove i foldere, ali njihovo značenje nije potpuno isto.

| Oznaka | Značenje | Fajl | Folder |
|--------|----------|------|--------|
| `r` | Read | Čitanje sadržaja fajla | Izlistavanje imena fajlova i podfoldera |
| `w` | Write | Izmena sadržaja fajla | Kreiranje, brisanje i preimenovanje stavki unutar foldera (uz `x`) |
| `x` | Execute | Izvršavanje fajla kao programa ili skripte | Ulazak u folder i pristup stavkama čije ime znamo, ako ostale dozvole to dopuštaju |
| `-` | Bez dozvole | Odgovarajuća dozvola nije dodeljena | Odgovarajuća dozvola nije dodeljena |

VAŽNO:

- Za ulazak u folder pomoću `cd` potrebna nam je dozvola `x`.
- Za normalan pregled sadržaja i pristup fajlovima unutar foldera obično su nam potrebne dozvole `r` i `x`.
- Za kreiranje, brisanje i preimenovanje fajlova unutar foldera obično su nam potrebne dozvole `w` i `x` nad tim folderom. Brisanje fajla ne zavisi direktno od njegove `w` dozvole.

## Pregled permisija – ls -l

Za pregled permisija fajlova i foldera unutar trenutnog direktorijuma:

```bash
ls -l
```

Primer rezultata:

```text
drwxrwxr-x 3 bojan bojan 4096 Dec 10 02:57 moj_prvi_folder
```

Prvih 10 karaktera prikazuje tip stavke i njene osnovne permisije:

```text
d | rwx | rwx | r-x
```

| Deo | Značenje |
|-----|----------|
| `d` | Directory – u pitanju je folder |
| `rwx` | Owner – vlasnik ima Read, Write i Execute |
| `rwx` | Group – pripadajuća grupa ima Read, Write i Execute |
| `r-x` | Others – svi ostali imaju Read i Execute, ali ne i Write |

Prvi karakter označava tip stavke. Najčešće ćemo videti:

- `d` – folder (directory)
- `-` – običan fajl (regular file)
- `l` – simbolički link (symbolic link)

Preostalih 9 karaktera podeljeno je u tri grupe po tri karaktera: `rwx`, `rwx` i `r-x`.

U prikazanom rezultatu prvi `bojan` označava vlasnika foldera, a drugi `bojan` označava grupu kojoj folder pripada.

Linux bira odgovarajuću grupu permisija: ako smo vlasnik, primenjuju se Owner dozvole. Ako nismo vlasnik, ali pripadamo odgovarajućoj grupi, primenjuju se Group dozvole. U suprotnom se primenjuju Others dozvole. Ove tri grupe osnovnih permisija se ne sabiraju.

ALI – ako želimo da proverimo permisije samog foldera, a ne njegovog sadržaja, koristimo:

```bash
ls -ld moj_prvi_folder
```

## Provera permisija pomoću stat

Za detaljne informacije o određenom fajlu ili folderu:

```bash
stat moj_prvi_folder
```

Komanda `stat` prikazuje tip stavke, veličinu, permisije, vlasnika, grupu, vremenske oznake i druge informacije.

Ako želimo kraći prikaz, možemo definisati sopstveni format:

```bash
stat -c "%a %n" moj_prvi_folder
```

- `-c` – koristi zadati format (`--format`).
- `%a` – prikazuje permisije u oktalnom (numeričkom) formatu.
- `%n` – prikazuje ime fajla ili foldera.

Rezultat:

```text
775 moj_prvi_folder
```

Možemo prikazati i numeričke i slovne permisije zajedno:

```bash
stat -c "%a %A %n" moj_prvi_folder
```

Rezultat:

```text
775 drwxrwxr-x moj_prvi_folder
```

`%A` prikazuje permisije u formatu koji možemo čitati kao `rwx`.

## Numerički prikaz permisija

Svaka osnovna dozvola ima svoju vrednost:

```text
r = 4
w = 2
x = 1
- = 0
```

Sabiranjem ovih vrednosti dobijamo jednu cifru za svaku grupu permisija.

```text
rwx = 4 + 2 + 1 = 7
r-x = 4 + 0 + 1 = 5
--x = 0 + 0 + 1 = 1
```

| Broj | Permisije | Značenje |
|------|-----------|----------|
| `0` | `---` | Bez dozvola |
| `1` | `--x` | Execute |
| `2` | `-w-` | Write |
| `3` | `-wx` | Write, Execute |
| `4` | `r--` | Read |
| `5` | `r-x` | Read, Execute |
| `6` | `rw-` | Read, Write |
| `7` | `rwx` | Read, Write, Execute |

Na primer:

```text
775 = rwx rwx r-x

7 -> Owner
7 -> Group
5 -> Others
```

## Upravljanje permisijama – chmod (numerički način)

Za promenu permisija koristimo komandu `chmod` (Change Mode).

Sintaksa:

```bash
chmod BROJ_PERMISIJA PUTANJA
```

Na primer:

```bash
chmod 777 moj_prvi_folder
```

Ovom komandom dodeljujemo sve tri osnovne dozvole vlasniku, grupi i svima ostalima nad folderom `moj_prvi_folder`.

Proveravamo rezultat:

```bash
ls -ld moj_prvi_folder
```

Deo rezultata koji prikazuje permisije:

```text
drwxrwxrwx
```

Vraćamo permisije na `775`:

```bash
chmod 775 moj_prvi_folder
```

![Numerička promena permisija pomoću chmod](./screenshots/chmod.png)

VAŽNO:

- Numeričkim načinom direktno postavljamo osnovne `r`, `w` i `x` dozvole za sve tri grupe.
- `chmod 777` koristimo ovde radi vežbe, a ne kao uobičajeno rešenje problema sa permisijama. U praksi dodeljujemo samo neophodne dozvole.
- Ove komande menjaju permisije samog foldera, a ne automatski i permisije svih fajlova i podfoldera unutar njega.
- Permisije obično može da menja vlasnik stavke ili korisnik sa odgovarajućim administratorskim privilegijama.

## Upravljanje permisijama – chmod (simbolički način)

Umesto brojeva možemo koristiti slova i operatore.

Sintaksa:

```text
chmod [who][operator][permission] PUTANJA
```

Kako izgleda `who`?

| Oznaka | Značenje |
|--------|----------|
| `u` | User – vlasnik (Owner) |
| `g` | Group – grupa |
| `o` | Others – svi ostali |
| `a` | All – sve tri kategorije (`u`, `g`, `o`) |

Kako izgledaju operatori?

| Operator | Značenje |
|----------|----------|
| `+` | Dodaje navedene dozvole, bez menjanja ostalih |
| `-` | Oduzima navedene dozvole, bez menjanja ostalih |
| `=` | Postavlja tačno navedene osnovne dozvole za izabranu kategoriju |

Na primer:

```bash
chmod o+x moj_prvi_folder
```

-> Dodaj svima ostalima dozvolu `x`.

```bash
chmod o-x moj_prvi_folder
```

-> Oduzmi svima ostalima dozvolu `x`.

```bash
chmod u+rwx moj_prvi_folder
```

-> Dodaj vlasniku sve tri osnovne dozvole.

Ako želimo da svim kategorijama eksplicitno dodamo dozvolu `x`:

```bash
chmod a+x moj_prvi_folder
```

Možemo koristiti i kraću varijantu:

```bash
chmod +x moj_prvi_folder
```

ALI – ako ne navedemo `who`, na promenu utiče `umask` (sistemska maska dozvola trenutnog procesa). Zbog toga `chmod +x` ne mora uvek da dodeli `x` svim kategorijama.

Ako želimo da budemo sigurni da se dozvola dodaje svima, koristimo `a+x`.

## Kombinovanje više promena u jednoj komandi

Ako želimo da dodamo `x` vlasniku i svima ostalima, a da ne menjamo dozvole grupe:

```bash
chmod u+x,o+x moj_prvi_folder
```

Možemo i kraće:

```bash
chmod uo+x moj_prvi_folder
```

Kada imamo više odvojenih pravila za permisije, razdvajamo ih zarezom, bez razmaka.

Ovo nije ispravan način za kombinovanje pravila:

```bash
chmod u+x o+x moj_prvi_folder
```

Linux će `o+x` protumačiti kao naziv fajla ili foldera i prijaviti grešku. Pritom se `u+x` ipak može primeniti na `moj_prvi_folder`, pa ne treba pretpostaviti da greška znači da nije izvršena nijedna promena.

Ako ne navedemo ime fajla ili foldera:

```bash
chmod u+r
```

Dobićemo grešku:

```text
chmod: missing operand
```

![Vežbanje simboličkog načina i greške u sintaksi](./screenshots/chmod2.png)

## Zadatak

> Anuliraj sve osnovne permisije u `moj_prvi_folder`.
>
> Dodaj sledeće permisije u jednom redu – jednom komandom:
>
> - Owner = Read, Write, Execute
> - Group = Read, Execute
> - Others = Nothing

Rešenje vežbe:

```bash
chmod 000 moj_prvi_folder
chmod u=rwx,g=rx moj_prvi_folder
```

Druga komanda postavlja dozvole vlasnika i grupe. Dozvole za Others ostaju nepromenjene (`---`), jer smo ih prethodnom komandom već uklonili.

Proveravamo rezultat:

```bash
ls -ld moj_prvi_folder
stat -c "%a %n" moj_prvi_folder
```

Očekivane permisije i numerički prikaz:

```text
drwxr-x---
750 moj_prvi_folder
```

![Rezultat vežbe – permisije 750](./screenshots/chmod3.png)

Ako želimo da dobijemo isti rezultat nezavisno od prethodnih osnovnih permisija, možemo eksplicitno postaviti sve tri kategorije:

```bash
chmod u=rwx,g=rx,o= moj_prvi_folder
```

Ili numerički:

```bash
chmod 750 moj_prvi_folder
```

## Najvažnije za zapamtiti

- `r = 4`, `w = 2`, `x = 1`.
- Permisije su podeljene na Owner (`u`), Group (`g`) i Others (`o`).
- `r`, `w` i `x` nemaju potpuno isto značenje kod fajlova i foldera.
- `ls -l` prikazuje permisije stavki unutar trenutnog foldera, a `ls -ld` permisije samog zadatog foldera.
- `stat -c "%a %n"` prikazuje numeričke permisije i naziv stavke.
- `chmod` koristimo za promenu permisija, numerički ili simbolički.
- `+` dodaje, `-` oduzima, a `=` postavlja osnovne dozvole izabrane kategorije.
- Više simboličkih pravila razdvajamo zarezom bez razmaka.
- `chmod 777` nije preporučeno rešenje za svakodnevne probleme sa permisijama.

Napredne dozvole, detaljan rad sa `umask`, ACL i specijalne permisije ostavljamo za kasnije lekcije.
