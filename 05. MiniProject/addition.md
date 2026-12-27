# Mini Project — Additional Notes

Dopuna mentorovog projekta `log_analyzer`. Cilj je da bolje razumemo nekoliko novih koncepata i učvrstimo ono gde smo tokom projekta pravili greške, bez ulaska u kompletan Bash Scripting kurs.

Sve primere radimo u svom testnom direktorijumu, ne nad pravim sistemskim logovima.

## 1. Here Document — `<< EOF` i `<< 'EOF'`

Here Document prosleđuje više redova teksta na standardni ulaz komande.

```bash
NAME="Bojan"

cat << EOF
Hello $NAME
EOF
```

Rezultat:

```text
Hello Bojan
```

Ako želimo da se tekst prenese doslovno, bez zamene promenljivih i izvršavanja shell substitucija, stavljamo marker pod navodnike:

```bash
cat << 'EOF'
Hello $NAME
EOF
```

Rezultat:

```text
Hello $NAME
```

Ova druga varijanta je posebno korisna za statičke testne logove i konfiguracije koje sadrže znak `$`.

Marker se može zvati i drugačije, npr. `END_LOGS`. Završni marker pišemo bez navodnika, sam u redu, bez razmaka ispred ili iza njega.

### Razlika između operatora

| Operator | Namena |
|----------|--------|
| `>` | Preusmerava izlaz u fajl (kreira ga ili prepisuje sadržaj) |
| `>>` | Preusmerava izlaz na kraj fajla (kreira ga ako ne postoji) |
| `<` | Prosleđuje sadržaj fajla kao standardni ulaz |
| `<< 'EOF'` | Prosleđuje višelinijski doslovni tekst kao standardni ulaz |
| `\|` | Prosleđuje standardni izlaz prethodne komande narednoj komandi |

U izrazima `cat > "$LOG_FILE" << 'EOF'` dva operatora rade zajedno: heredoc obezbeđuje ulaz za `cat`, a `>` određuje gde će njegov izlaz biti upisan.

## 2. Kreiranje fajla i provera uspešnosti upisa

U mentorovom primeru prvo smo koristili `touch`, a zatim `cat >`.

Međutim, `cat >` sam kreira fajl ako ne postoji, pod uslovom da imamo odgovarajuće dozvole. Zato `touch` nije obavezan. Takođe, uspešan `touch` ne garantuje da će naknadni upis sadržaja uspeti.

Primer koji možemo samostalno isprobati u posebnom testnom fajlu `demo.log`:

```bash
#!/bin/bash

LOG_FILE="demo.log"

if [ -f "$LOG_FILE" ]
then
    echo "File already exists."
elif [ -e "$LOG_FILE" ] || [ -L "$LOG_FILE" ]
then
    echo "Path exists, but is not a regular file." >&2
    exit 1
elif cat > "$LOG_FILE" << 'EOF'
Test 123
Bojan 333
EOF
then
    echo "Log file created."
else
    echo "Failed to create or write log file." >&2
    exit 1
fi
```

Šta smo ovde dodali?

- `if` proverava da li fajl već postoji.
- `elif` uvodi dodatni uslov; `-e` proverava postojanje putanje, dok `-L` prepoznaje simbolički link (uključujući neispravan link).
- `elif cat ...` proverava uspešnost same komande i redirekcije, a poruku o uspehu prikazuje tek nakon upisa.
- `>&2` preusmerava poruku o grešci na standardni izlaz za greške (`stderr`).
- `exit 1` završava skriptu sa statusom neuspeha.

Za sada je dovoljno da razumemo ideju. U produkciji bi trebalo razmotriti i delimično upisan fajl, konkurentna pokretanja i druge posebne slučajeve; ova vežba nije atomsko kreiranje fajla niti garantuje oporavak nakon neuspelog upisa.

VAŽNO: `LOG_FILE="demo.log"` je relativna putanja. Fajl se traži u trenutnom radnom direktorijumu, ne nužno u folderu gde je skripta sačuvana. Zato pre pokretanja proverimo `pwd` i po potrebi uđemo u folder projekta. Kasnije ćemo učiti pouzdanije rukovanje putanjama u skriptama.

## 3. AWK — polja se određuju prema trenutnom ulazu

Originalni red iz projekta:

```text
[2026-12-26] [08:10:15] [server01]: marko 192.168.1.101 LOGIN SUCCESS
```

| `$1` | `$2` | `$3` | `$4` | `$5` | `$6` | `$7` |
|------|------|------|------|------|------|------|
| Datum | Vreme | Server | Korisnik | IP | Akcija | Status |

Ako izvršimo:

```bash
awk '{print $6, $7}' auth.log
```

Dobijamo redove oblika:

```text
LOGIN SUCCESS
LOGIN FAILED
```

Sada postoje samo dva polja: `$1` je akcija, a `$2` je status.

Nakon grupisanja:

```bash
awk '{print $6, $7}' auth.log | sort | uniq -c
```

Dobijamo, između ostalog:

```text
      6 LOGIN FAILED
      5 LOGIN SUCCESS
```

| AWK polje | Novo značenje |
|-----------|---------------|
| `$1` | Broj pojavljivanja |
| `$2` | Akcija |
| `$3` | Status |

Zato poslednji AWK treba da proverava `$1`, a ne `$6` ili `$7`:

```bash
awk '{print $6, $7}' auth.log | sort | uniq -c | awk '$1 > 1'
```

AWK ne pamti raspored kolona iz originalnog `auth.log` fajla kada obrađuje novi ulaz. Ovo je veoma važno kod svakog dužeg pipeline-a.

### Razlika između `7` i `$7`

```bash
awk '{print $6, 7}' auth.log
```

Primer rezultata:

```text
LOGIN 7
LOGIN 7
```

Sintaksa je validna, ali logika nije ispravna za naš zahtev. Broj `7` je konstanta. Ako želimo sedmo polje, pišemo `$7`:

```bash
awk '{print $6, $7}' auth.log
```

## 4. Sortiranje i brojanje duplikata

Komanda `uniq` poredi susedne redove, a ne sva pojavljivanja u celom ulazu.

Na primer, ako redovi izgledaju ovako:

```text
A
B
A
A
```

`uniq -c` bez sortiranja daje:

```text
      1 A
      1 B
      2 A
```

Dok `sort | uniq -c` daje:

```text
      3 A
      1 B
```

Korisne opcije:

| Komanda | Namena |
|---------|--------|
| `sort` | Tekstualno sortiranje redova prema lokalnim postavkama |
| `sort -n` | Numeričko sortiranje |
| `sort -r` | Obrnut redosled |
| `sort -nr` | Numerički, od najvećeg ka najmanjem |
| `sort -u` | Sortiranje i uklanjanje duplikata, bez brojanja |
| `uniq -c` | Broj pojavljivanja u svakoj grupi uzastopnih jednakih redova |
| `uniq -d` | Samo redovi koji se uzastopno ponavljaju |

Na primer, jedinstvene IP adrese bez brojanja:

```bash
awk '{print $5}' auth.log | sort -u
```

Broj različitih IP adresa:

```bash
awk '{print $5}' auth.log | sort -u | wc -l
```

Rezultat za naših 15 logova je `6`.

Kod brojanja i prikazivanja najčešće IP adrese iz domaćeg zadatka koristimo `sort -nr` nakon `uniq -c`, jer tada red počinje brojem pojavljivanja. `head -n 1` vraća samo jednu adresu čak i ako je maksimalna učestalost zajednička za više adresa.

## 5. Precizno filtriranje i brojanje

U projektu smo koristili:

```bash
grep "SUCCESS" auth.log | wc -l
```

Rezultat je `8`, odnosno broj redova koji sadrže tekst `SUCCESS`. Kraća varijanta je:

```bash
grep -c "SUCCESS" auth.log
```

`grep -c` broji odgovarajuće redove, a ne pojedinačna pojavljivanja teksta unutar jednog reda. Nije ograničen na određenu kolonu.

Ako tražimo tačno određenu akciju i status, AWK je precizniji:

```bash
awk '$6 == "LOGIN" && $7 == "SUCCESS"' auth.log | wc -l
```

Rezultat je `5`.

Još jedan način brojanja pomoću AWK-a, koristeći promenljivu i `END` iz prethodne dopune AWK predavanja:

```bash
awk '$6 == "LOGIN" && $7 == "SUCCESS" {count++} END {print count+0}' auth.log
```

`count++` povećava brojač za svaki odgovarajući red, a `END` izvršava ispis nakon čitanja celog fajla. `+0` obezbeđuje numeričku nulu i kada nije bilo podudaranja.

### WC — bajtovi, karakteri i redovi

| Komanda | Namena |
|---------|--------|
| `wc -l auth.log` | Broj newline znakova i naziv fajla |
| `wc -l < auth.log` | Samo broj newline znakova |
| `wc -w auth.log` | Broj reči |
| `wc -c auth.log` | Broj bajtova |
| `wc -m auth.log` | Broj karaktera |

Bajtovi i karakteri nisu isto kada koristimo višebajtno kodiranje (npr. srpska slova u UTF-8). Takođe, poslednji red koji nije završen newline znakom neće biti uračunat u `wc -l`. Naš heredoc proizvodi redove završene newline znakom.

## 6. Osnovna validacija i provera skripte

Pre analize loga korisno je proveriti da li je fajl regularan i dostupan za čitanje. Na početak `analyze_ips.sh` možemo dodati:

```bash
#!/bin/bash

LOG_FILE="auth.log"

if [ ! -f "$LOG_FILE" ] || [ ! -r "$LOG_FILE" ]
then
    echo "Log file is missing or cannot be read." >&2
    exit 1
fi
```

Nakon toga slede postojeće komande za analizu, uz korišćenje promenljive `"$LOG_FILE"` umesto ponavljanja naziva fajla.

Za naše testne logove očekujemo sedam polja u svakom redu. Provera strukture:

```bash
awk 'NF != 7 {print NR, $0}' auth.log
```

Ako nema ispisa, nijedan red nije imao drugačiji broj polja od sedam. Ovo ne garantuje da su vrednosti ispravne (npr. validna IP adresa ili status); proverava samo broj polja prema dogovorenom formatu.

Bash skriptu možemo sintaksički proveriti pre izvršavanja:

```bash
bash -n create_logs.sh
bash -n analyze_ips.sh
```

`bash -n` ne izvršava komande iz skripte. Otkriva sintaksičke greške, ali ne i sve logičke greške — na primer, AWK izraz `print $6,7` je sintaksički validan.

Nakon pokretanja komande možemo proveriti njen izlazni status:

```bash
./analyze_ips.sh
echo "$?"
```

`0` obično označava uspeh, a nenulta vrednost drugi ishod (često grešku). Kod skripte bez eksplicitnog `exit` ovo je status poslednje izvršene komande. Kod pipeline-a Bash podrazumevano vraća status poslednje komande u pipeline-u, tako da status `0` sam po sebi ne dokazuje da su sve prethodne komande bile uspešne. Naprednije rukovanje greškama ostavljamo za Bash Scripting modul.

## 7. Najvažnije za zapamtiti

- Prvo proveravamo značenje podataka koje brojimo, a tek onda sintaksu komande.
- `uniq` obrađuje uzastopne identične redove; `sort` ih dovodi jedan do drugog.
- U AWK-u svaka etapa pipeline-a ima svoj raspored polja.
- Numeričke konstante i reference na polja nisu isto.
- `cat > fajl` može sam kreirati fajl; poruka o uspehu treba da prati uspešan upis.
- `bash -n` proverava sintaksu, ali ne zamenjuje praktičnu proveru rezultata.
- Za sada ne širimo gradivo na Bash petlje, funkcije, napredne AWK nizove i kompletno rukovanje greškama. Njih ćemo sistematski raditi u LinuxMastery modulu 12 i kasnije.
