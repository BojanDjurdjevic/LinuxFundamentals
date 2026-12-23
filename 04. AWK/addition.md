# AWK — Additional Commands & Concepts

Ovo su dopune lekcije `lesson.md`. Cilj nije da sada učimo kompletan AWK ili Bash scripting, već da zaokružimo koncepte iz mentorovog predavanja i pripremimo se za praktične zadatke.

## 1. GREP — preciznije filtriranje imena

| Komanda / obrazac | Značenje |
|-------------------|----------|
| `grep 'txt'` | Pronalazi redove koji sadrže `txt` |
| `grep '\.txt$'` | Pronalazi redove koji se završavaju na `.txt` |
| `grep '^ERROR'` | Pronalazi redove koji počinju sa `ERROR` |
| `grep -F 'results.txt'` | Traži doslovan tekst (tačka nema posebno značenje) |
| `grep -Fx 'results.txt'` | Traži ceo red koji je tačno `results.txt` |

Kada želimo da pronađemo baš fajlove sa određenom ekstenzijom, bolje je da koristimo `find` umesto da filtriramo izlaz `ls`:

```bash
find . -maxdepth 1 -type f -name '*.txt'
```

- `.` -> pretraga od trenutnog foldera.
- `-maxdepth 1` -> ne pretražujemo sadržaj podfoldera.
- `-type f` -> samo obični fajlovi.
- `-name '*.txt'` -> naziv se završava na `.txt`.

Ako želimo i pretragu podfoldera, izostavljamo `-maxdepth 1`.

## 2. XARGS — rad sa imenima fajlova koja sadrže razmake

Recimo da u trenutnom folderu imamo fajlove `notes.txt` i `my notes.txt`.

Naš primer iz predavanja:

```bash
ls | grep '\.txt$' | xargs grep 'a'
```

može pogrešno podeliti `my notes.txt` na dva argumenta (`my` i `notes.txt`).

Pouzdanija kombinacija na Ubuntu-u:

```bash
find . -maxdepth 1 -type f -name '*.txt' -print0 | xargs -0 -r grep -H -- 'a'
```

| Opcija | Značenje |
|--------|----------|
| `find ... -print0` | Razdvaja imena nul-karakterom, umesto novim redom |
| `xargs -0` | Očekuje upravo nul-karakter kao separator argumenata |
| `xargs -r` | Ne pokreće komandu ako nema pronađenih fajlova (GNU opcija) |
| `grep -H` | Prikazuje i naziv fajla uz pronađeni red |
| `--` | Označava kraj opcija za `grep` |

Time bezbedno obrađujemo i imena koja sadrže razmake, navodnike ili nove redove.

Alternativno, `find` može direktno da prosledi pronađene fajlove komandi `grep`, bez `xargs`:

```bash
find . -maxdepth 1 -type f -name '*.txt' -exec grep -H -- 'a' {} +
```

Još jednostavnija varijanta, kada želimo pretragu celog stabla direktorijuma:

```bash
grep -rH --include='*.txt' -- 'a' .
```

Za sada je dovoljno da prepoznaš razliku između ovih pristupa. Detaljno ćemo se vratiti na `find` i `xargs` kada budemo učili automatizaciju.

## 3. AWK — `$0`, `NR` i `NF`

U mentorovoj lekciji koristili smo `$1`, `$2`, `$3` itd. Dodajemo tri vrlo korisne oznake.

| Oznaka | Značenje |
|--------|----------|
| `$0` | Ceo trenutni red |
| `NR` | Broj do sada pročitanih redova (ukupno kroz ulaz) |
| `NF` | Broj polja trenutnog reda |
| `$NF` | Poslednje polje trenutnog reda |

Prikaz rednog broja i celog reda:

```bash
awk '{print NR, $0}' activity.txt
```

Prikaz broja polja:

```bash
awk '{print NR, NF}' activity.txt
```

Provera da li svaki red našeg activity log-a ima tačno šest polja:

```bash
awk 'NF != 6 {print NR, $0}' activity.txt
```

Ako komanda ne ispiše ništa, svi pročitani redovi imaju šest polja (pod pretpostavkom da je fajl uspešno pročitan).

Prikaz poslednjeg polja, koje je u našem logu odeljenje:

```bash
awk '{print $NF}' activity.txt
```

## 4. AWK — drugačiji separator polja (`-F`)

Do sada smo radili sa podacima razdvojenim razmacima ili tabulatorima. Nekada su polja razdvojena drugim karakterom, na primer dvotačkom ili tačka-zarezom.

Recimo da imamo jednostavan fajl `students.txt`:

```text
Bojan;10;09.05.2027
Jelena;8;05.05.2027
Marko;9;02.05.2027
```

Sa običnim `awk '{print $1}'` ne bismo dobili samo ime, jer AWK podrazumevano ne razdvaja polja po `;`.

Zato koristimo `-F` (field separator):

```bash
awk -F ';' '{print $1, $2}' students.txt
```

Rezultat:

```text
Bojan 10
Jelena 8
Marko 9
```

Jedan realan Linux primer:

```bash
awk -F ':' '{print $1, $3}' /etc/passwd
```

Izdvajamo korisničko ime i UID iz lokalnog fajla `/etc/passwd`. Ovo je dobar spoj sa prethodnim predavanjem o korisnicima i grupama. Za sada samo čitamo taj fajl; ne menjamo ga.

Napomena: jednostavan separator nije kompletan CSV parser (npr. ne obrađuje pouzdano separatore unutar citiranih CSV vrednosti).

## 5. AWK — poređenje vrednosti i regularni izrazi

| Operator | Značenje |
|----------|----------|
| `==` | Jednakost |
| `!=` | Nejednakost |
| `>` / `<` | Veće / manje |
| `>=` / `<=` | Veće ili jednako / manje ili jednako |
| `&&` | Logičko I |
| `\|\|` | Logičko ILI |
| `~` | Odgovara regularnom izrazu |
| `!~` | Ne odgovara regularnom izrazu |

Za proveru tačne vrednosti u određenoj koloni koristimo jednakost:

```bash
awk '$5 == "FAILURE" {print $3, $4}' activity.txt
```

Za pretragu obrasca unutar polja koristimo `~`:

```bash
awk '$4 ~ /Login/ {print $3, $4}' activity.txt
```

Ako bi u fajlu postojala aktivnost `Login_Attempt`, drugi primer bi pronašao i nju, dok bi `$4 == "Login"` zahtevao tačno podudaranje vrednosti.

## 6. AWK — prvi mali korak ka računanju rezultata (opciono)

AWK može da pamti promenljive i računa rezultate dok čita fajl. Ovo je korisno kod logova.

Recimo da želimo samo ukupan broj neuspešnih aktivnosti:

```bash
awk '$5 == "FAILURE" {count++} END {print count+0}' activity.txt
```

Rezultat za naš activity log:

```text
2
```

- Za svaki red sa statusom `FAILURE`, povećavamo `count` za 1.
- `END` se izvršava nakon čitanja svih redova.
- `count+0` osigurava numerički ispis `0` i ako nema podudaranja.

Naravno, za ovako jednostavno brojanje možemo koristiti i `grep -c` kada nam je dovoljno podudaranje u celom redu. AWK nam omogućava da precizno odredimo polje koje se proverava.

Nećemo za sada ulaziti u napredne AWK skripte, nizove, agregacije po grupama, `BEGIN`, `sed` ili `sort`/`uniq`.

## 7. Najvažnije za zapamtiti

- `find` je namenjen pronalaženju fajlova, `grep` pretraživanju teksta, a `awk` obradi strukturiranih tekstualnih redova.
- Kada prosleđujemo nazive fajlova kroz `xargs`, `-print0` i `-0` čuvaju granice između argumenata.
- `$0`, `NR`, `NF` i `$NF` vrlo su korisni za analizu i validaciju logova.
- `-F` omogućava rad sa drugim separatorima polja.
- Za precizno filtriranje statusa, aktivnosti ili odeljenja proveravamo odgovarajuću kolonu pomoću `==`.
- Ove komande su dopuna mentorovom gradivu, ne obaveza da sada savladamo ceo jezik AWK.
