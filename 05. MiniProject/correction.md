# Nastavak mini projekta — Log Analyzer

U ovom delu projekta nastavljamo sa Bash skriptovanjem. Povezujemo rad sa fajlovima, permisije, `grep`, `awk`, pipe operator, redirekcije, sortiranje i brojanje rezultata.

Za sada je praktično otvoriti dva terminala (ili dva taba): jedan za uređivanje skripti pomoću Nano editora, a drugi za njihovo pokretanje i proveru rezultata. Kasnije ćemo upoznati i druga razvojna okruženja za rad sa skriptama.

![Dva terminala za uređivanje i izvršavanje skripti](./screenshots/terminals.png)

## 1. Upis više redova u fajl — Here Document

U fajl koji naša skripta kreira želimo da upišemo više redova odjednom:

```bash
cat > "$LOG_FILE" << EOF
neki text
EOF
```

Ovo se naziva **Here Document (heredoc)**. Shell prosleđuje sve redove između početnog i završnog markera kao standardni ulaz (`stdin`) komande `cat`. Operator `>` preusmerava njen standardni izlaz u navedeni fajl.

`EOF` je uobičajena skraćenica za *End Of File*, ali je ovde samo proizvoljno izabran marker kraja teksta. Možemo koristiti i drugi marker, pod uslovom da je isti na početku i na kraju.

VAŽNO: kod običnog `<< EOF` završni marker mora biti sam u redu, bez uvlačenja i bez razmaka nakon njega. Razmaci u samom sadržaju se čuvaju. Operator `>` kreira fajl ako ne postoji ili prepisuje postojeći sadržaj ako se redirekcija izvrši nad postojećim fajlom.

### Prvi primer — create_logs.sh

```bash
#!/bin/bash

LOG_FILE="auth.log"

if [ ! -f "$LOG_FILE" ]
then
    if touch "$LOG_FILE"
    then
        echo "Log file created."
        cat > "$LOG_FILE" << EOF
Test 123
Bojan 333
EOF
    else
        echo "Failed to create log file."
    fi
else
    echo "File already exists."
fi
```

Ovo je verzija iz vežbe. Ako regularan fajl već postoji, skripta ga ne prepisuje. Ako ne postoji, pokušava da ga kreira i zatim upiše sadržaj. Poruka o kreiranju ovde potvrđuje uspešan `touch`, ali ne i uspešan upis sadržaja. Pouzdanija varijanta koja proverava i upis nalazi se u `addition.md`.

![Skripta sa Here Document sintaksom](./screenshots/pro.png)

![Pokretanje skripte više puta](./screenshots/pro2.png)

Za vežbu smo postojeći testni `auth.log` obrisali, a zatim ponovo pokrenuli skriptu. Brisanje je potrebno samo ako nam postojeći testni sadržaj više nije potreban, a ne pri svakom pokretanju.

## 2. Testni logovi

Za potrebe projekta, u `auth.log` upisujemo sledećih 15 sintetičkih logova (umesto prethodnog testnog teksta):

```text
[2026-12-26] [08:10:15] [server01]: marko 192.168.1.101 LOGIN SUCCESS
[2026-12-26] [08:15:22] [server01]: jelena 192.168.1.102 LOGIN SUCCESS
[2026-12-26] [08:20:34] [server02]: admin 192.168.1.105 LOGIN FAILED
[2026-12-26] [08:21:10] [server02]: admin 192.168.1.105 LOGIN FAILED
[2026-12-26] [08:22:45] [server02]: admin 192.168.1.105 LOGIN FAILED
[2026-12-26] [08:30:12] [server01]: bojan 192.168.1.103 LOGIN SUCCESS
[2026-12-26] [09:05:48] [server03]: marko 192.168.1.101 FILE_UPLOAD SUCCESS
[2026-12-26] [09:12:33] [server01]: unknown 192.168.1.110 LOGIN FAILED
[2026-12-26] [09:13:15] [server01]: unknown 192.168.1.110 LOGIN FAILED
[2026-12-26] [09:25:42] [server02]: jelena 192.168.1.102 PASSWORD_RESET SUCCESS
[2026-12-26] [10:02:18] [server03]: bojan 192.168.1.103 ACCESS_REQUEST DENIED
[2026-12-26] [10:15:56] [server02]: admin 192.168.1.105 LOGIN SUCCESS
[2026-12-26] [11:20:09] [server01]: marko 192.168.1.101 LOGOUT SUCCESS
[2026-12-26] [11:35:27] [server03]: unknown 192.168.1.110 LOGIN FAILED
[2026-12-26] [12:00:01] [server02]: petar 192.168.1.108 LOGIN SUCCESS
```

Svaki red ima sedam polja razdvojenih razmacima:

| AWK polje | Značenje |
|-----------|----------|
| `$1` | Datum |
| `$2` | Vreme |
| `$3` | Server |
| `$4` | Korisnik |
| `$5` | IP adresa |
| `$6` | Akcija |
| `$7` | Status |

![Upis testnih logova u skriptu](./screenshots/pro3.png)

## 3. Filtriranje i brojanje uspešnih akcija

U `analyze_ips.sh` prvo dodajemo:

```bash
#!/bin/bash

grep "SUCCESS" auth.log
```

![Prvi primer skripte za analizu](./screenshots/pro4.png)

![Ispis uspešnih akcija](./screenshots/pro5.png)

Ako želimo da prebrojimo redove koji sadrže `SUCCESS`:

```bash
grep "SUCCESS" auth.log | wc -l
```

Rezultat:

```text
8
```

VAŽNO: ovo je broj svih uspešnih akcija u našim testnim podacima, a ne samo uspešnih prijavljivanja. Uključeni su i `FILE_UPLOAD`, `PASSWORD_RESET` i `LOGOUT`.

Za tačno brojanje uspešnih prijavljivanja proveravamo konkretna polja:

```bash
awk '$6 == "LOGIN" && $7 == "SUCCESS"' auth.log | wc -l
```

Rezultat:

```text
5
```

`wc` (Word Count) služi za brojanje:

| Opcija | Značenje |
|--------|----------|
| `-l` | Broj newline znakova (redova završenih novim redom) |
| `-w` | Broj reči |
| `-c` | Broj bajtova |
| `-m` | Broj karaktera |

## 4. Brojanje IP adresa koje se ponavljaju

```bash
awk '{print $5}' auth.log | sort | uniq -c | awk '$1 > 1'
```

Šta smo ovde rekli?

| Komanda | Značenje |
|---------|----------|
| `awk '{print $5}' auth.log` | Ispisuje samo peto polje — IP adresu |
| `sort` | Sortira redove tako da identične adrese budu jedna do druge |
| `uniq -c` | Spaja uzastopne identične redove i prikazuje broj njihovih pojavljivanja |
| `awk '$1 > 1'` | Zadržava redove kod kojih je broj pojavljivanja veći od 1 |

`uniq` samostalno ne uklanja sve duplikate iz nesortiranog fajla, već samo uzastopne identične redove. Zato mu ovde prethodi `sort`.

Nakon `uniq -c`, format podataka se promenio: `$1` više nije datum nego broj pojavljivanja, a `$2` je IP adresa. Svaki AWK u pipeline-u čita polja svog trenutnog ulaza.

Rezultat (redosled sa uobičajenim sortiranjem):

```text
      3 192.168.1.101
      2 192.168.1.102
      2 192.168.1.103
      4 192.168.1.105
      3 192.168.1.110
```

IP `192.168.1.108` je izostavljen jer se pojavljuje samo jednom. Broj 4 uz adresu `.105` označava četiri pojavljivanja ukupno, a ne četiri neuspešna prijavljivanja.

![Pipeline za brojanje IP adresa](./screenshots/print.png)

![Ispis pre i posle filtriranja adresa](./screenshots/print2.png)

## 5. Vežba — akcije i statusi

> Prikazati ponavljajuće akcije sa statusima (formulacija iz beleški).
>
> Primer: `5 LOGIN SUCCESS` ili `6 RATE_LIMIT_EXCEEDED DROPPED`.

### Moje rešenje

```bash
awk '{print $6, $7}' auth.log | sort | uniq -c | awk '$1 > 1'
```

Rezultat za kombinacije koje se pojavljuju više puta:

```text
      6 LOGIN FAILED
      5 LOGIN SUCCESS
```

![Skripta sa analizom akcija i statusa](./screenshots/print3.png)

![Rezultat analize akcija i statusa](./screenshots/print4.png)

### Greška prilikom prvog pokušaja

```bash
awk '{print $6,7}' auth.log | sort | uniq -c | awk '$6 > 1'
```

Prva greška: `7` nije sedmo polje nego obična numerička konstanta. AWK prepoznaje sintaksu i ispisuje broj `7` uz svaku akciju, umesto stvarnog statusa.

Druga greška: poslednji AWK sada prima rezultat iz `uniq -c`, pa broj pojavljivanja više nije u `$6`, nego u `$1`. U tom izlazu postoje tri polja: broj, akcija i status. Šesto polje ne postoji.

Ispravljeno:

```bash
awk '{print $6, $7}' auth.log | sort | uniq -c | awk '$1 > 1'
```

### Mentorovo rešenje

```bash
awk '{print $6, $7}' auth.log | sort | uniq -c
```

Rezultat uključuje i kombinacije koje se pojavljuju samo jednom:

```text
      1 ACCESS_REQUEST DENIED
      1 FILE_UPLOAD SUCCESS
      6 LOGIN FAILED
      5 LOGIN SUCCESS
      1 LOGOUT SUCCESS
      1 PASSWORD_RESET SUCCESS
```

Oba pristupa su ispravna za različite zahteve. Moje rešenje prikazuje samo ponovljene kombinacije (više od jednog pojavljivanja), što odgovara doslovnoj formulaciji u beleškama. Mentor je, prema njegovom naknadnom obrazloženju, želeo sve kombinacije i njihovu učestalost, uključujući one koje se javljaju samo jednom. Za taj zahtev poslednji AWK nije potreban.

## 6. Domaći zadatak

> Ispisati koliko ukupno redova imamo u `auth.log`.
>
> Pronaći IP adresu koja se pojavljuje najviše puta.

### Moje rešenje

```bash
wc -l auth.log

awk '{print $5}' auth.log | sort | uniq -c | sort -nr | head -n 1
```

Očekivani rezultat za naše testne podatke:

```text
15 auth.log
      4 192.168.1.105
```

`sort -nr` sortira numerički (`-n`) u obrnutom redosledu (`-r`), tako da najveći broj bude prvi. `head -n 1` prikazuje samo prvi red. Ako više IP adresa ima isti maksimalni broj, ova komanda prikazuje samo jednu od njih.

### Mentorovo rešenje

```bash
wc -l auth.log

echo "Most used IP:"
awk '{print $5}' auth.log | sort | uniq -c | sort -nr | head -1
```

Mentor je dodao naslov pomoću `echo` radi čitljivijeg ispisa. `head -1` radi u GNU okruženju koje koristimo, ali je `head -n 1` jasniji, standardni oblik.

## 7. Najvažnije za zapamtiti

- Here Document omogućava upis više redova bez pojedinačnih `echo` komandi.
- `>` prepisuje sadržaj, dok `>>` dodaje sadržaj na kraj.
- `grep` filtrira redove, a AWK može da poredi tačno određena polja.
- `$7` predstavlja sedmo polje, dok `7` predstavlja broj.
- Svaki naredni AWK vidi polja ulaza koji je dobio od prethodne komande.
- `sort | uniq -c` grupiše jednake redove i broji njihova pojavljivanja.
- `sort -nr | head -n 1` izdvaja jedan rezultat sa najvećim brojem pojavljivanja.
- U izveštaju moramo razlikovati broj svih uspešnih akcija od broja uspešnih prijavljivanja.

Ovo je lokalni školski projekat sa sintetičkim podacima, a ne produkcijski sistem za analizu autentifikacije.
