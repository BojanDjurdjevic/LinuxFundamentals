# Linux Practical Challenge #1 — Development Workspace Setup

**Projekat:** LinuxFundamentals  
**Datum evaluacije:** 16. decembar 2026.  
**Gradivo:** predavanja 1–3 (Installation, Basic Commands, Sudo, Groups & Permissions)  
**Težina:** 3/10  
**Predviđeno vreme:** 25–40 minuta  
**Status:** završen nakon korekcija  
**Rezultat:** 80/100 → 96/100 (+6 bonus poena)

Ovaj dokument rekonstruiše originalni praktični zadatak, prvi pokušaj, greške, evaluaciju i naknadne korekcije iz razgovora tokom učenja Linuxa. Priloženi screenshotovi su originalni dokazi iz Ubuntu virtuelne mašine. Istorija komandi pokazuje šta je ukucano, ali sama po sebi ne potvrđuje uspeh svake komande. Gde nedostaje izlaz iz terminala, to je naznačeno.

## Sadržaj

1. [Originalni zadatak](#1-originalni-zadatak)
2. [Prvi pokušaj — istorija komandi](#2-prvi-pokušaj--istorija-komandi)
3. [Evaluacija i tehničke korekcije](#3-evaluacija-i-tehničke-korekcije)
4. [Bonus pitanja](#4-bonus-pitanja)
5. [Korektivni mini-zadatak](#5-korektivni-mini-zadatak)
6. [Završna verifikacija](#6-završna-verifikacija)
7. [Konačna ocena](#7-konačna-ocena)
8. [Referentno rešenje](#8-referentno-rešenje)
9. [Najvažnije za zapamtiti](#9-najvažnije-za-zapamtiti)

---

## 1. Originalni zadatak

### Scenario

Zamisli da si zaposlen kao junior developer u IT kompaniji. Dobio si zadatak da pripremiš lokalno Linux okruženje za razvojni tim, organizuješ strukturu projekta i postaviš odgovarajuće dozvole za pristup.

Sve radiš isključivo preko terminala, bez korišćenja grafičkog file managera. Dozvoljeno je koristiti sopstvene Markdown beleške, `man`, `--help` i istoriju komandi. Ne koristiti AI za kompletno rešenje. Sve izmene fajlova i direktorijuma vršiti u novom direktorijumu `company` unutar virtuelne mašine; kreiranje grupe i promena članstva su zasebne sistemske operacije. Ne brisati projekat i grupu pre evaluacije.

### 1.1. Kreiranje strukture projekta — 15 poena

Na Desktopu kreirati sledeću strukturu, uz što manje komandi:

```text
company/
└── project/
    ├── public/
    │   └── index.php
    ├── src/
    │   └── config.php
    ├── logs/
    │   └── app.log
    ├── private/
    │   └── secrets.txt
    ├── team/
    │   └── tasks.txt
    └── backups/
```

### 1.2. Rad sa fajlovima — 15 poena

**`public/index.php`**

```php
<?php

echo "My first Linux project";
```

**`src/config.php`**

```php
<?php

$appName = "Linux Academy";
```

**`logs/app.log`**

```text
Application started
Database connected
User logged in
```

Svaki red u `app.log` upisati zasebnom komandom, tako da se prethodni sadržaj ne prepiše.

**`private/secrets.txt`**

```text
This file contains confidential information.
```

**`team/tasks.txt`**

```text
Task 1: Install PHP
Task 2: Configure web server
Task 3: Deploy application
```

### 1.3. Kopiranje, premeštanje i brisanje — 15 poena

- Kopirati `config.php` u `backups` direktorijum.
- Preimenovati kopirani fajl u `config_backup.php`.
- Kopirati kompletan `src` direktorijum u `backups` pod nazivom `src_backup`.
- Kreirati prazan direktorijum `temporary` unutar projekta i obrisati ga odgovarajućom komandom.
- Kreirati direktorijum `old_project` sa dva proizvoljna fajla, a zatim ga obrisati zajedno sa sadržajem.

### 1.4. Pretraga i pregled sadržaja — 10 poena

Pozicionirati se u `company` direktorijum.

| Zadatak | Poeni |
|---|---:|
| Prikazati apsolutnu putanju trenutnog direktorijuma | 1 |
| Prikazati kompletnu strukturu projekta u obliku stabla | 2 |
| Pronaći sve PHP fajlove unutar projekta i poddirektorijuma | 2 |
| Pronaći samo direktorijume unutar projekta | 2 |
| Prikazati poslednja dva reda fajla `app.log` | 1 |
| Prikazati broj redova u `tasks.txt` | 1 |
| Proveriti stvarni tip fajla `index.php` | 1 |

### 1.5. Grupe i korisnici — 15 poena

Kreirati grupu `project_developers`. Dodati trenutnog korisnika u nju uz očuvanje svih prethodnih članstava. Proveriti postojanje grupe, članstvo korisnika i da li je novo članstvo aktivno u trenutnoj sesiji. Ako nije, rešiti problem bez restartovanja virtuelne mašine.

### 1.6. Vlasništvo i permisije — 25 poena

Postaviti sledeće permisije direktorijuma:

| Direktorijum | Owner | Group | Others |
|---|:---:|:---:|:---:|
| `company` | `rwx` | `r-x` | `r-x` |
| `project` | `rwx` | `r-x` | `r-x` |
| `public` | `rwx` | `r-x` | `r-x` |
| `src` | `rwx` | `rwx` | `---` |
| `logs` | `rwx` | `r-x` | `---` |
| `private` | `rwx` | `---` | `---` |
| `team` | `---` | `rwx` | `---` |
| `backups` | `rwx` | `---` | `---` |

Dodatni zahtevi za vlasništvo:

| Direktorijum | Vlasnik | Grupa |
|---|---|---|
| `src` | trenutni korisnik | `project_developers` |
| `logs` | trenutni korisnik | `project_developers` |
| `team` | `root` | `project_developers` |

Postaviti sledeće permisije fajlova:

| Fajl | Owner | Group | Others |
|---|:---:|:---:|:---:|
| `index.php` | `rw-` | `r--` | `r--` |
| `config.php` | `rw-` | `rw-` | `---` |
| `app.log` | `rw-` | `r--` | `---` |
| `secrets.txt` | `rw-` | `---` | `---` |
| `tasks.txt` | `---` | `rw-` | `---` |

`config.php`, `app.log` i `tasks.txt` treba da pripadaju grupi `project_developers`. Vlasnik `tasks.txt` treba da bude `root`.

**Uslov:** koristiti numerički način postavljanja permisija za najmanje tri objekta i simbolički način za najmanje tri objekta.

### 1.7. Završna provera — 5 poena

- Prikazati permisije, vlasnike i grupe svih direktorijuma neposredno unutar projekta.
- Prikazati numeričke permisije direktorijuma `team`, `private` i `public` zajedno sa nazivima.
- Praktično proveriti da li običan korisnik može da uđe u `team` i dopiše red u `tasks.txt` bez `sudo`.

### Bonus pitanja — 10 dodatnih poena

1. Šta bi se dogodilo kada bi `team` imao iste permisije kao u zadatku, ali bi njegov vlasnik bio trenutni korisnik umesto `root`? Da li bi mogao da uđe kao član `project_developers`?
2. Šta bi se dogodilo sa grupnim vlasništvom `src`, `logs` i `team` kada bi obrisao grupu `project_developers`?
3. Zašto fajlu `index.php` nije neophodna `x` permisija da bi PHP izvršio njegov kod?

---

## 2. Prvi pokušaj — istorija komandi

Sledeća istorija je transkribovana sa četiri originalna screenshota (redovi 399–525). Greške su namerno zadržane. Ovo je zapis pokušaja, **ne skripta za izvršavanje**. Sadržaj unet u Nano nije deo Bash istorije.

<details>
<summary>History 399–430 — kreiranje strukture i rad sa fajlovima</summary>

```text
399  cd Desktop
400  clear
401  mkdir -p company/project
402  cd company/project
403  mkdir public src logs private team backups
404  ls -l
405  touch public/index.php
406  cd public
407  ls -l
408  nano index.php
409  cat index.php
410  cd ..
411  touch src/config.php
412  cd src
413  nano config.php
414  cat config.php
415  cd ..
416  cd logs
417  touch app.log
418  echo "Application started" > app.log
419  echo "Database connected" >> app.log
420  echo "User logged in" >> app.log
421  cat app.log
422  cd ..
423  cd private
424  touch secrets.txt
425  echo "This file contains confidential information." > secrets.txt
426  cat secrets.txt
427  cd ..
428  cd team
429  touch tasks.txt
430  nano tasks.txt
```

![History 399–430](./screenshots/01-history-399-430.webp)

</details>

<details>
<summary>History 431–462 — kopiranje, premeštanje i brisanje</summary>

```text
431  cat tasks.txt
432  cd ..
433  tree
434  cd src
435  cp config.php config_backup.php
436  ls -l
437  mv config_backup.php home/bojan/Desktop/company/project/backups
438  cd ..
439  mkdir backups
440  ls -l
441  cd src
442  ls -l
443  mv config_backup.php home/bojan/Desktop/company/project/backups/
444  cd ..
445  tree
446  cd project/backups
447  ls -l
448  pwd
449  cd ..
450  cd src
451  mv config_backup.php /home/bojan/Desktop/company/project/backups/
452  ls -l
453  cd..
454  cd ..
455  tree
456  cp -r src src_backups
457  ls -l
458  mv src_backups /home/bojan/Desktop/company/project/backups
459  tree
460  mkdir temporary
461  tree
462  rmdir temporary
```

![History 430–462](./screenshots/02-history-430-462.webp)

</details>

<details>
<summary>History 463–494 — pretraga, grupe i početak permisija</summary>

```text
463  tree
464  touch old_project/index.html
465  mkdir old_project
466  touch old_project/index.html old_project/test.txt
467  tree
468  rm -r old_project
469  tree
470  cd ..
471  pwd
472  tree
473  find . -name "*.php"
474  find . -type d
475  tail -n 2 app.log
476  tail -n 2 project/logs/app.log
477  wc -l project/team/tasks.txt
478  file project/public/index.php
479  sudo groupadd project_developers
480  groups
481  getent group
482  sudo usermod -aG peoject_developers bojan
483  newgrp project_developers
484  sudo apt install util-linux-extra
485  newgrp project_developers
486  cd ..
487  chmod 755 company
488  ls -l
489  cd company
490  chmod 755 project
491  ls -l
492  cd project
493  sudo chown :project_developers
494  sudo chown :project_developers src
```

![History 462–494](./screenshots/03-history-462-494.webp)

</details>

<details>
<summary>History 495–525 — vlasništvo, permisije i završna provera</summary>

```text
495  sudo chown :project_developers logs
496  sudo shown root:project_developers team
497  sudo chown root:project_developers team
498  ls -l
499  chmod u=rwx,go=rx
500  chmod u=rwx,go=rx public
501  ls -l
502  chmod 770
503  chmod 770 src
504  ls -l
505  chmod 750 logs
506  chmod 700 private
507  chmod 070 team
508  sudo chmod 070 team
509  chmod 700 backups
510  ls -l
511  tree
512  chmod 644 public/index.php
513  ls -l
514  cd public
515  ls -l
516  cd ..
517  chmod 660 src/config.php
518  chmod 640 logs/app.log
519  chmod 600 private/secrets.txt
520  sudo chmod 060 team/tasks.txt
521  cd team
522  sudo cd team
523  ls -l
524  stat -c "%a %n" team private public
525  history
```

![History 494–525](./screenshots/04-history-494-525.webp)

</details>

### Prvobitno završno stanje

```text
$ cd team
bash: cd: team: Permission denied
$ sudo cd team
sudo: 'cd': command not found
```

Direktorijumi neposredno unutar `project` imali su sledeće stanje (izlaz skraćen na relevantne kolone):

```text
drwx------ bojan bojan              backups
drwxr-x--- bojan project_developers logs
drwx------ bojan bojan              private
drwxr-xr-x bojan bojan              public
drwxrwx--- bojan project_developers src
d---rwx--- root  project_developers team
```

```bash
stat -c "%a %n" team private public
```

```text
70 team
700 private
755 public
```

`stat` ne prikazuje vodeću nulu: `70` ovde znači `070`.

![Prvobitna završna provera](./screenshots/05-initial-verification.webp)

---

## 3. Evaluacija i tehničke korekcije

### 3.1. Kreiranje strukture — 15/15

Dobro korišćenje `mkdir -p`, kreiranja više direktorijuma jednom komandom i relativnih putanja. Nije bilo potrebe za korekcijom.

### 3.2. Rad sa fajlovima — 13/15

Ispravno korišćenje `touch`, `nano`, `cat`, `>` i `>>`. Sadržaj loga i `secrets.txt` vidljiv je u istoriji komandi. Sadržaj upisan kroz Nano nije bio dostupan prilikom prve evaluacije. Kasnije je potvrđen sadržaj `tasks.txt`, pa je vraćen jedan poen.

`touch` pre `nano` ili `echo ... > fajl` nije neophodan kada fajl ne postoji; obe operacije mogu ga kreirati (uz odgovarajuće permisije).

### 3.3. Kopiranje, premeštanje i brisanje — 14/15

U redovima 437 i 443 nedostaje početni `/` u apsolutnoj putanji. Greška je ispravljena u redu 451.

| Putanja | Značenje |
|---|---|
| `home/bojan/Desktop` | Relativna putanja |
| `/home/bojan/Desktop` | Apsolutna putanja |
| `~/Desktop` | Putanja od home direktorijuma |
| `../backups/` | Susedni direktorijum, ako se nalazimo u `src` |

Iz `src` je dovoljno:

```bash
mv config_backup.php ../backups/
```

Iz korena projekta moguće je direktno kopirati pod novim nazivom:

```bash
cp src/config.php backups/config_backup.php
cp -r src backups/src_backup
```

U prvom pokušaju kopija direktorijuma nazvana je `src_backups`, umesto `src_backup`. U istoriji se takođe vide `cd..` (nedostaje razmak), pokušaj kreiranja fajla pre roditeljskog direktorijuma i nepotrebni ponovni pokušaj `mkdir backups`. Brisanje praznog direktorijuma sa `rmdir` i popunjenog sa `rm -r` bilo je ispravno.

### 3.4. Pretraga i pregled — 9/10

Sve tražene komande su korišćene. Preciznija pretraga PHP fajlova:

```bash
find . -type f -name "*.php"
```

Bez `-type f` mogu biti pronađeni i direktorijumi sa nastavkom `.php`. Za log je prvi put korišćena pogrešna putanja, a zatim ispravna `project/logs/app.log`.

### 3.5. Grupe i korisnici — 7/15

Glavni uzrok neuspeha je typo u redu 482:

```bash
# Pogrešno ime grupe — zabeležena greška
sudo usermod -aG peoject_developers bojan

# Ispravno
sudo usermod -aG project_developers bojan
```

`-aG` dodaje korisnika u dodatnu grupu bez uklanjanja prethodnih članstava. Samo `-G` zamenjuje listu dodatnih grupa; malo `-g` menja primarnu grupu naloga.

Instalacija `util-linux-extra` nije mogla da ispravi pogrešno ime grupe. Iz prvobitne istorije ne možemo utvrditi da li je paket bio potreban za dostupnost `newgrp`; nema izlaza tih komandi. Kasniji screenshot potvrđuje da je `newgrp` radio nakon ispravnog dodavanja korisnika.

| Komanda | Namena |
|---|---|
| `getent group project_developers` | Provera sistemske evidencije grupe |
| `groups bojan` | Članstva naloga prema sistemskoj evidenciji |
| `groups` | Grupe trenutnog procesa/sesije |
| `id bojan` | UID, GID i članstva prema evidenciji |
| `id` | UID, GID i aktivne grupe trenutnog procesa |
| `newgrp project_developers` | Novi shell sa aktivnom izabranom grupom |

### 3.6. Vlasništvo i permisije — 19/25

Sve tražene numeričke vrednosti za direktorijume bile su tačno izračunate. Unutrašnji direktorijumi potvrđeni su screenshotom, a za `company` i `project` u istoriji postoje odgovarajuće komande.

| Direktorijum | Numerički | Simbolički |
|---|---:|---|
| `company` | 755 | `drwxr-xr-x` |
| `project` | 755 | `drwxr-xr-x` |
| `public` | 755 | `drwxr-xr-x` |
| `src` | 770 | `drwxrwx---` |
| `logs` | 750 | `drwxr-x---` |
| `private` | 700 | `drwx------` |
| `team` | 070 | `d---rwx---` |
| `backups` | 700 | `drwx------` |

Sve tražene numeričke vrednosti fajlova takođe su tačno izračunate (`644`, `660`, `640`, `600`, `060`). Ali promena grupnog vlasništva direktorijuma ne menja automatski vlasništvo postojećih fajlova unutar njega. Zato su nedostajale sledeće izmene:

```bash
sudo chgrp project_developers src/config.php
sudo chgrp project_developers logs/app.log
sudo chown root:project_developers team/tasks.txt
```

Nakon promene vlasnika direktorijuma `team` u `root`, ispravno je upotrebljen `sudo chmod 070 team` jer običan korisnik više nije njegov vlasnik.

**Simbolički uslov:** tokom prvog pokušaja izvršena je jedna kompletna simbolička komanda (`chmod u=rwx,go=rx public`). Naknadno su ponuđene još dve:

```text
chmod ug=rwx src
chmod u=rwx,g=rx
```

Prva je validna, ali ne menja `others`; druga nema naziv objekta i takođe ne određuje `others`. Potpune varijante (za `src` i, kao primer, `logs`):

```bash
chmod ug=rwx,o= src
chmod u=rwx,g=rx,o= logs
```

One nisu potvrđene kao izvršene u originalnom pokušaju.

### 3.7. Završna provera — 3/5

`ls -l` i `stat -c "%a %n" team private public` pravilno su upotrebljeni, ali `cd team` nije uspeo jer novo članstvo nije bilo aktivno.

`sudo cd team` nije rešenje. `cd` je ugrađena komanda shell-a, a ne zaseban izvršni program koji `sudo` može pokrenuti da promeni radni direktorijum trenutnog shell-a.

```bash
type cd
type ls
```

Očekivano je da `cd` bude označen kao shell builtin. U zadatku je potrebno rešiti članstvo i permisije, ne zaobilaziti ih root privilegijama.

---

## 4. Bonus pitanja

### Pitanje 1 — 0/4

**Moj prvobitni odgovor:**

> Da, tada bih mogao da uđem kao član grupe jer sam vlasnik ustvari ja - bojan

**Korekcija:** ne. Za obične Unix permisije kategorije se ne sabiraju. Ako je korisnik vlasnik, primenjuju se owner bitovi. Ako nije, proverava se pripadnost grupi; u suprotnom se primenjuju others bitovi.

```text
d---rwx--- bojan project_developers team
```

Bojan je vlasnik, pa dobija `---`, iako je član grupe sa `rwx`. Zbog toga je u zadatku vlasnik postavljen na `root`. Root sa odgovarajućim privilegijama može zaobići standardnu DAC proveru. Ovo objašnjenje pretpostavlja standardne mode bitove, bez dodatnih ACL i drugih mehanizama kontrole pristupa.

### Pitanje 2 — 3/3

**Moj prvobitni odgovor:**

> Verovatno bi samo ostao ID grupe ali grupa faktički ne postoji a folderi bi ostali

**Tačno.** Filesystem čuva numerički GID. Brisanje grupe ne briše direktorijume niti automatski menja njihov GID. Ako se ime više ne može razrešiti, može se prikazati broj umesto naziva grupe. Pre brisanja grupe poželjno je promeniti grupno vlasništvo potrebnih objekata.

### Pitanje 3 — 3/3

**Moj prvobitni odgovor:**

> Ovo ne znam, ali pretpostavljam da je zato što se php tretira kao običan tekstualni fajl koji može biti proćitan od strane php interpretera

**Tačno.** Kod `php index.php` izvršava se PHP interpreter, koji čita PHP fajl. Običan korisnik mora imati `r` nad fajlom i `x` nad direktorijumima na putanji; interpreter je izvršni program. PHP fajl ne mora imati `x` u ovom načinu pokretanja. Direktno pokretanje skripte je drugačiji slučaj (odgovarajući shebang i izvršna permisija).

**Ukupno: 6/10 bonus poena.**

---

## 5. Korektivni mini-zadatak

Posle prve evaluacije trebalo je ispravno dodati korisnika u grupu, aktivirati članstvo bez restarta, ispraviti vlasništvo fajlova i demonstrirati pristup bez `sudo`.

### 5.1. Članstvo i aktiviranje grupe

Iz `~/Desktop/company/project` izvršeno je:

```bash
getent group project_developers
sudo usermod -aG project_developers bojan
groups bojan
groups
newgrp project_developers
id
groups
```

Pre dodavanja korisnika, grupa je postojala sa GID-om 1002, bez navedenih dodatnih članova:

```text
project_developers:x:1002:
```

`groups bojan` je nakon `usermod` prikazao novo članstvo, dok `groups` u staroj sesiji još nije. Posle `newgrp` komanda `id` pokazala je aktivan UID i GID:

```text
uid=1000(bojan) gid=1002(project_developers)
```

Ovo je izvod iz punog rezultata koji se nalazi na screenshotu. `newgrp` pokreće novi shell sa izabranom aktivnom grupom, ne menja trajno primarnu grupu korisničkog naloga. `exit` vraća prethodni shell.

Zatim su izvršene komande:

```bash
sudo chgrp project_developers src/config.php
sudo chgrp project_developers logs/app.log
sudo chgrp project_developers team/tasks.txt
```

![Ispravljanje članstva i grupnog vlasništva](./screenshots/06-group-correction.webp)

### 5.2. Pristup direktorijumu i promena vlasnika fajla

Sada je ulazak u `team` moguć bez `sudo`. Izvršeno je:

```bash
cd team
ls -l
sudo chown root:project_developers tasks.txt
ls -l
echo "Write Tests" >> tasks.txt
cat tasks.txt
```

Pre promene vlasnika:

```text
----rw---- 1 bojan project_developers 76 Dec 14 15:41 tasks.txt
```

Nakon promene vlasnika (pre dopisivanja):

```text
----rw---- 1 root project_developers 76 Dec 14 15:41 tasks.txt
```

Sadržaj nakon dopisivanja:

```text
Task 1: Install PHP
Task 2: Configure web server
Task 3: Deploy application
Write Tests
```

![Ulazak u team, promena vlasnika i dopisivanje bez sudo](./screenshots/07-team-access.webp)

Ovim je praktično potvrđeno da aktivni član grupe koji nije vlasnik fajla može da čita i piše u `tasks.txt` zahvaljujući grupnim permisijama `rw-`.

---

## 6. Završna verifikacija

Nakon povratka u `project`, samostalno je izvršena sledeća komanda:

```bash
stat -c "%a %A %U %G %n" public/index.php src/config.php logs/app.log private/secrets.txt team/tasks.txt
```

| Format | Značenje |
|---|---|
| `%a` | Numeričke permisije (oktalno) |
| `%A` | Tip i simboličke permisije |
| `%U` | Ime vlasnika |
| `%G` | Ime grupe |
| `%n` | Naziv objekta |

Stvarni rezultat:

```text
644 -rw-r--r-- bojan bojan public/index.php
660 -rw-rw---- bojan project_developers src/config.php
640 -rw-r----- bojan project_developers logs/app.log
600 -rw------- bojan bojan private/secrets.txt
60 ----rw---- root project_developers team/tasks.txt
```

![Konačna provera svih pet fajlova](./screenshots/08-final-stat.webp)

| Fajl | Permisije | Vlasnik | Grupa | Status |
|---|---:|---|---|:---:|
| `index.php` | 644 | bojan | bojan | ✅ |
| `config.php` | 660 | bojan | project_developers | ✅ |
| `app.log` | 640 | bojan | project_developers | ✅ |
| `secrets.txt` | 600 | bojan | bojan | ✅ |
| `tasks.txt` | 060 | root | project_developers | ✅ |

Korektivni zadatak:

- [x] Korisnik ispravno dodat u grupu.
- [x] Članstvo aktivirano bez restartovanja.
- [x] Ispravljeno grupno vlasništvo tri fajla.
- [x] Ispravljen vlasnik `tasks.txt`.
- [x] Ulazak u `team` bez `sudo`.
- [x] Dopisivanje u `tasks.txt` bez `sudo`.
- [x] Čitanje `tasks.txt` bez `sudo`.
- [x] Provera svih pet fajlova komandom `stat`.

---

## 7. Konačna ocena

Ovo je originalna raspodela poena iz razgovora, bez naknadnog preocenjivanja.

| Oblast | Maksimum | Prvi pokušaj | Nakon korekcija |
|---|---:|---:|---:|
| Kreiranje strukture | 15 | 15 | 15 |
| Rad sa fajlovima | 15 | 13 | 14 |
| Kopiranje, premeštanje i brisanje | 15 | 14 | 14 |
| Pretraga i pregled | 10 | 9 | 9 |
| Grupe i korisnici | 15 | 7 | 15 |
| Vlasništvo i permisije | 25 | 19 | 24 |
| Završna provera | 5 | 3 | 5 |
| **Ukupno osnovni poeni** | **100** | **80** | **96** |
| Bonus | 10 | 6 | 6 |
| **Zbir sa bonusom** | **110** | **86** | **102** |

**Prvi pokušaj:** 80/100 osnovnih poena, 86 sa bonusom (prvobitna ocena 8.6/10).  
**Posle korekcija:** 96/100 osnovnih poena + 6 bonus poena = 102 sirova poena. Prvobitna ocena uz bonus bila je 10/10 (bonus kao dodatak osnovnoj skali, ocena ograničena na 10). Ako bi se računalo prema ukupnom maksimumu od 110, rezultat bi bio 102/110; to nije bila prvobitna konvencija ocenjivanja.

Četiri preostala osnovna poena odnose se na nepotvrđeni sadržaj pojedinih fajlova, naziv backup direktorijuma, preciznost `find` pretrage i uslov tri simboličke `chmod` komande. Nije potvrđeno da su ova odstupanja naknadno ispravljena.

**Najveći napredak:** upravljanje grupama (7/15 → 15/15), odnos vlasništva i članstva, i praktična verifikacija pristupa fajlovima. Zadatak je položen i predavanje 3 je zaokruženo.

---

## 8. Referentno rešenje

Ovaj deo je naknadno sastavljen kao pregledna, ispravljena varijanta originalnog zadatka; nije transkript originalnog izvršavanja. Namenjen je novoj, čistoj vežbi u Ubuntu VM-u, sa korisnikom `bojan`, postojećim Desktop direktorijumom i dostupnim `tree`. Ne pokretati naslepo na postojećem projektu ili produkcijskom serveru. Ako već postoje `company` ili `project_developers`, prvo proveriti stanje ili koristiti odvojeno testno okruženje. Grupa i članstvo su sistemske izmene.

### 8.1. Struktura i sadržaj

```bash
cd ~/Desktop
mkdir -p company/project
cd company/project
mkdir public src logs private team backups

touch public/index.php src/config.php team/tasks.txt
nano public/index.php
nano src/config.php
nano team/tasks.txt
```

U Nano uneti sadržaj iz sekcije 1.2, sačuvati i izaći. Za log i tajni testni fajl:

```bash
echo "Application started" > logs/app.log
echo "Database connected" >> logs/app.log
echo "User logged in" >> logs/app.log
echo "This file contains confidential information." > private/secrets.txt
```

### 8.2. Kopiranje, premeštanje i brisanje

```bash
cp src/config.php backups/
mv backups/config.php backups/config_backup.php
cp -r src backups/src_backup

mkdir temporary
rmdir temporary
mkdir old_project
touch old_project/index.html old_project/test.txt
rm -r old_project
```

### 8.3. Pretraga

```bash
cd ..
pwd
tree project
find project -type f -name "*.php"
find project -type d
tail -n 2 project/logs/app.log
wc -l project/team/tasks.txt
file project/public/index.php
```

### 8.4. Grupe

```bash
sudo groupadd project_developers
sudo usermod -aG project_developers bojan
getent group project_developers
groups bojan
groups
newgrp project_developers
```

U novom shell-u proveriti `id` i `groups`. Sledeće komande izvršavati u tom shell-u. `newgrp` ne zahteva restart; alternativno se odjaviti i ponovo prijaviti.

### 8.5. Vlasništvo i permisije

Iz `company` direktorijuma:

```bash
chmod 755 . project
cd project

sudo chgrp project_developers src logs
sudo chgrp project_developers src/config.php logs/app.log
sudo chown root:project_developers team team/tasks.txt

# Simbolički način (najmanje tri objekta)
chmod u=rwx,go=rx public
chmod ug=rwx,o= src
chmod u=rwx,g=rx,o= logs

# Numerički način
chmod 700 private backups
sudo chmod 070 team
chmod 644 public/index.php
chmod 660 src/config.php
chmod 640 logs/app.log
chmod 600 private/secrets.txt
sudo chmod 060 team/tasks.txt
```

### 8.6. Provera i praktični test

```bash
ls -l
stat -c "%a %n" team private public
stat -c "%a %A %U %G %n" public/index.php src/config.php logs/app.log private/secrets.txt team/tasks.txt

cd team
echo "Write Tests" >> tasks.txt
cat tasks.txt
cd ..
```

Napomena: `060` i `070` predstavljaju namerno restriktivne permisije iz školske vežbe, a ne univerzalnu preporuku za produkcijske servere. Pristup zavisi i od `x` permisija svih roditeljskih direktorijuma.

---

## 9. Najvažnije za zapamtiti

- Relativna putanja zavisi od radnog direktorijuma; apsolutna počinje sa `/`.
- `>` prepisuje sadržaj, `>>` ga dopunjuje.
- `rmdir` briše prazan direktorijum; `rm -r` briše i sadržaj. Pre brisanja proveriti putanju.
- `find -type f` ograničava rezultate na obične fajlove.
- `chmod` menja permisije; `chown` menja vlasnika i/ili grupu; `chgrp` menja grupu.
- Za direktorijum `x` znači mogućnost prolaska/pristupa stavkama, ne pokretanje direktorijuma kao programa.
- Standardne owner, group i others permisije se ne sabiraju.
- Grupno vlasništvo direktorijuma i grupno vlasništvo postojećih fajlova nezavisni su.
- `usermod -aG` dodaje dodatno članstvo uz očuvanje starih grupa; `groups korisnik` i `groups` ne moraju odmah prikazivati isto.
- `newgrp` može aktivirati grupu u novom shell-u bez restarta.
- `cd` je shell builtin; `sudo cd` nije rešenje za problem pristupa.
- `stat` i `ls -l` omogućavaju proveru stvarnog stanja, a praktičan test bez `sudo` potvrđuje da permisije rade kako je predviđeno.

**Zaključak:** cilj nije naučiti sve komande napamet, već razumeti kako se povezuju korisnici, grupe, vlasništvo, permisije i putanje, prepoznati uzrok greške i verifikovati ispravljeno stanje.
