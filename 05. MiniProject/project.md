# Nastavak Mini Projekta

Kasnije ćemo učiti moderniji način za izvršavanje bash skripta.

Za sada preporuka da otvorimo dva terminala, jedan za ispis a drugi za pokretanje skripti.

![Terminal Linux Commands - terminals](./screenshots/terminals.png)

Sada ćemo sa auth.log fajlom koji skripta kreira dodati i neki ispis u njega pomoću here document - heredoc:

```bash
cat > "$LOG_FILE" << EOF
neki text
EOF
```

| Operator	|   Namena
|-----------|--------------------|
| <<        |   EOF	Prosleđuje višelinijski tekst komandi cat
| >	        |   Preusmerava rezultat komande u fajl

Napomena: NE SME nikako biti razmaka nakon EOF-a!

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
    EOF
    else
        echo "Failed to create log file."
    fi
else
    echo "File already exists."
fi
```

EOF znači -> End Of File

![Terminal Linux Commands - pro](./screenshots/pro.png)
------
![Terminal Linux Commands - pro2](./screenshots/pro2.png)

### Za potrebe vežbe, upisaćemo u auth.log sledeće logove:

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


-----

![Terminal Linux Commands - pro3](./screenshots/pro3.png)

U analyze fajl dodajem:

![Terminal Linux Commands - pro4](./screenshots/pro4.png)
----
![Terminal Linux Commands - pro5](./screenshots/pro5.png)

Ako bismo želeli broj uspešnih login-a:

```bash
grep "SUCCESS" auth.log | wc -l
```

Ispis:

```text
8
```

wc metoda -> korisna je za brojanje nečega u ovom slučaju linija.

| Komanda   | Značenje
|-----------|--------------|
|  WC ->    | word count
|  -l ->    | lines
|  -w ->    | words
|  -c ->    | bytes
|  -m ->    | characters

----

### Recimo da želimo sada da isprintamo, sortiramo logove:

```bash
awk '{print $5}' auth.log | sort | uniq -c | awk '$1 > 1'
```

Šta sm ovde rekli?

| Komanda                   | Značenje  |
|-----------                |-----------|
| awk '{print $5}' auth.log | Ispisujemo kolonu 5 iz auth.log - ip |
| sort                      | sortiramo
| uniq                      | jedinstveni ip - odnosno ne ispisuje 2 puta isti
| -c                        | count - uniq -c -> vrati samo jednom uz broj ponavljanja
| awk '$1 > 1'              | tamo gde je kolona 1 veće od 1 -> dakle gde imamo više od jednog ponavljanja

Zašto u poslednjoj komandi imamo $1 > 1 ?

Zato što nam je nakon prethodnih komandi sada kolona 1 -> broj ponavljanja a kolona 2 -> ip adresa.

-----
![Terminal Linux Commands - print](./screenshots/print.png)
----
![Terminal Linux Commands - print](./screenshots/print2.png)
----

### Vežba:

> Kao što smo prikazali ip adrese
>
> Ispisati komandu koja će prikazati:
>
> Ponavljajuće akcije sa statusima
>
> Primer: 5 LOGIN SUCCESS ili 6 RATE_LIMIT_EXCEEDED DROPPED

### Moje rešenje:

```bash
awk '{print $6, $7}' auth.log | sort | uniq -c | awk '$1 > 1'
```
----
Ispis:

![Terminal Linux Commands - print](./screenshots/print3.png)
----
![Terminal Linux Commands - print](./screenshots/print4.png)


Greška prilikom prvog pokušaja

```bash
awk '{print $6,7}' auth.log | sort | uniq -c | awk '$6 > 1'
```

Prvo, zaboravio sam $ znak ispred kolone 7 pa ubuntu nije ni prepoznao, a drugo
poslednja komanda awk -> ostavio sam $6 a kao što smo rekli gore, to sada više nije kolona 6 nego u novom ispisu postaje $1

Ispravno:

```bash
awk '{print $6, $7}' auth.log | sort | uniq -c | awk '$1 > 1'
```
----

### Mentorovo rešenje:

```bash
awk '{print $6, $7}' auth.log | sort | uniq -c 
```
----

Obrazloženje: 

U zadatku nije traženo da se prikazuju samo oni koji su se više puta ponavljali.

### Domaći zadatak:

> Ispisati koliko ukupno linija imamo u auth log.
>
> Koji je ip koji se najviše puta ponavlja.

Moje rešenje:

```bash
wc -l auth.log

awk '{print $5}' auth.log | sort | uniq -c | sort -nr | head -n 1
```

Mentorovo rešenje:

```bash
wc -l auth.log

echo "Most used IP:"
awk '{print $5}' auth.log | sort | uniq -c | sort -nr | head -1
```

Mentor je dao malo ulepšanje sa echo-vanjem tj ispisom iznad rezultata i umesto head -n 1 koristio je samo -1 