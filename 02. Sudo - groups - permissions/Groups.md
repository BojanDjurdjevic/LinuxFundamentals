# Groups

Možemo da napravimo grupe korisnika i da im preko grupnih permisija omogućimo zajednički pristup određenim fajlovima i folderima.

Na primer, u jednom DevOps okruženju možemo imati sledeću situaciju:

```text
DevOps:
  frontend (grupa):
    10 frontend developera
    run_frontend.sh -> group: frontend -> r-x
```

Članovi grupe `frontend` imaju dozvolu za čitanje i izvršavanje skripte, pod uslovom da mogu da pristupe folderu u kojem se ona nalazi i da se na njih primenjuju grupne permisije.

Svaki fajl i folder ima vlasnika (user) i grupu kojoj pripada (group). Svaki korisnik ima primarnu grupu (primary group), a može biti član i dodatnih grupa (supplementary groups).

Kada pozovemo:

```bash
ls -l
```

Primer ispisa:

```text
drwxr-x--x 3 bojan bojan 4096 Dec 14 12:00 moj_prvi_folder
```

| Deo ispisa | Značenje |
|------------|----------|
| `drwxr-x--x` | Tip objekta (`d` = folder) i permisije |
| `3` | Broj hard linkova |
| Prvi `bojan` | Vlasnik foldera |
| Drugi `bojan` | Grupa kojoj folder pripada |
| `4096` | Prijavljena veličina samog direktorijuma u bajtovima, ne zbir veličina njegovih fajlova |
| `Dec 14 12:00` | Vreme poslednje izmene (mtime) |
| `moj_prvi_folder` | Naziv foldera |

Drugi `bojan` nije ponovljeno ime vlasnika, već naziv grupe. Na Ubuntu-u se pri kreiranju običnog korisnika često kreira i njegova istoimena primarna grupa. To ne znači da drugih grupa nema.

## Sudo

Ako kao običan korisnik pokušamo da kreiramo novu sistemsku grupu:

```bash
groupadd developers
```

Dobićemo grešku poput:

```text
Permission denied
```

Ova operacija zahteva odgovarajuće administratorske privilegije. Tu koristimo `sudo` (često se pamti kao Super User Do).

`sudo` omogućava ovlašćenom korisniku da izvrši komandu kao drugi korisnik, podrazumevano kao `root`.

```bash
sudo groupadd developers
```

Ubuntu će obično tražiti lozinku našeg korisnika (ne root lozinku). Dok je kucamo, karakteri se ne prikazuju u terminalu. Ako je autentifikacija još važeća, `sudo` možda neće ponovo tražiti lozinku.

VAŽNO: Ne zahtevaju sve izmene na Linux-u `sudo`. Na primer, svoje fajlove možemo kreirati, menjati i brisati bez administratorskih privilegija ako imamo odgovarajuće dozvole. `sudo` koristimo samo kada je zaista potreban.

### Kako znamo da smo dodali grupu?

```bash
getent group
```

Linux će izlistati grupe dostupne sistemu. Ako nas zanima samo naša nova grupa:

```bash
getent group developers
```

Primer rezultata:

```text
developers:x:1001:
```

Format zapisa:

| Deo | Značenje |
|-----|----------|
| `developers` | Naziv grupe |
| `x` | Oznaka da se podaci o grupnoj lozinci čuvaju odvojeno (npr. `/etc/gshadow`) |
| `1001` | GID (Group ID) — numerički identifikator grupe |
| Prazno poslednje polje | Nema eksplicitno navedenih članova u ovom zapisu |

GID može biti drugačiji na drugom računaru. Primarno članstvo korisnika u grupi ne mora biti navedeno u poslednjem polju.

## Dodavanje grupe na folder - chown i chgrp

Komanda `chown` (Change Owner) omogućava promenu vlasnika i/ili grupe fajla ili foldera.

Pretpostavljamo da se nalazimo u direktorijumu koji sadrži `moj_prvi_folder`.

Ako uradimo samo:

```bash
sudo chown developers moj_prvi_folder
```

Linux će `developers` protumačiti kao ime korisnika, a ne kao ime grupe. Ako korisnik sa tim imenom ne postoji, dobićemo grešku poput:

```text
chown: invalid user: 'developers'
```

Zato, ukoliko želimo da promenimo samo grupu, koristimo `:developers`:

```bash
sudo chown :developers moj_prvi_folder
```

Alternativa je komanda `chgrp` (Change Group):

```bash
sudo chgrp developers moj_prvi_folder
```

Obe komande menjaju samo grupu. Vlasnik ostaje isti, a osnovne `rwx` permisije ne podešavamo ovim komandama.

Pregled sintakse:

| Komanda | Namena |
|---------|--------|
| `chown bojan folder` | Promena samo vlasnika |
| `chown :developers folder` | Promena samo grupe |
| `chown root:developers folder` | Promena vlasnika i grupe |
| `chgrp developers folder` | Promena samo grupe |

Za promenu vlasnika obično je potreban `sudo`. Vlasnik fajla može bez `sudo` promeniti grupu na neku kojoj već pripada.

Proveravamo rezultat:

```bash
ls -ld moj_prvi_folder
```

![Groups Linux Commands - chown](./screenshots/chown.png)

## Dodavanje korisnika u grupu - usermod

Postavićemo privremeno `root` za vlasnika, a `developers` za grupu foldera:

```bash
sudo chown root:developers moj_prvi_folder
```

Zatim dodajemo korisnika `bojan` u grupu `developers`:

```bash
sudo usermod -aG developers bojan
```

| Deo komande | Značenje |
|-------------|----------|
| `usermod` | Modifikovanje postojećeg korisničkog naloga |
| `-a` | Append — zadržavanje postojećih dodatnih grupa |
| `-G` | Supplementary groups — dodatne grupe |
| `developers` | Grupa u koju dodajemo korisnika |
| `bojan` | Korisnik kojeg modifikujemo |

Jako je važno da ne zaboravimo `-a`. Linux razlikuje veliko `G` i malo `g`.

| Opcija | Ponašanje |
|--------|-----------|
| `-aG developers` | Dodaje grupu uz očuvanje prethodnih dodatnih grupa |
| `-G developers` | Zamenjuje listu dodatnih grupa; uklanja članstva koja nisu navedena |
| `-g developers` | Menja primarnu grupu korisnika |

Ako greškom koristimo samo veliko `-G`, možemo korisnika izbaciti i iz grupe `sudo` ako je njeno članstvo bilo dodatno. Zbog toga za obično dodavanje u novu grupu koristimo `-aG`.

![Groups Linux Commands - usermod](./screenshots/usermod.png)

## Provera članstva u grupama - groups i id

Međutim, šta se sada dešava?

Ako pokušamo:

```bash
groups
```

Možda još nećemo videti novu grupu, iako smo je uspešno dodali. Razlog je to što postojeća sesija i njeni procesi i dalje imaju prethodnu listu grupa.

![Groups Linux Commands - groups](./screenshots/groups.png)

Možemo odmah proveriti da li je promena zabeležena za korisnika:

```bash
groups bojan
id bojan
getent group developers
```

| Komanda | Namena |
|---------|--------|
| `groups` | Grupe trenutnog procesa odnosno shell sesije |
| `groups bojan` | Članstvo korisnika `bojan` prema sistemskoj evidenciji |
| `id` | UID, GID i grupe trenutnog procesa |
| `id bojan` | UID, GID i grupe navedenog korisnika |

Da bi se nove grupe primenile na našu sesiju, dovoljno je da se odjavimo iz Ubuntu-a (Log Out) i ponovo prijavimo (Log In). Otvaranje još jednog terminala unutar iste stare GUI sesije nije nužno dovoljno.

Postoji i alternativa za trenutni rad u terminalu:

```bash
newgrp developers
```

Ovo pokreće novi shell u kojem je `developers` aktivna grupa. Iz njega izlazimo komandom `exit`.

Restart mašine takođe će napraviti novu sesiju, ali nije neophodan samo zbog promene članstva u grupama. Isto tako, promene permisija pomoću `chmod` ili vlasništva pomoću `chown` primenjuju se odmah.

## Domaći zadatak

> Napravi folder `public` — sve permisije za sve korisnike.
>
> Unutar `public/` kreiraj tri foldera:
>
> - `team/` — samo grupa `developers` ima pun pristup.
> - `secret/` — samo vlasnik ima permisije.
> - `owner/` — vlasnik ima sve permisije, grupa može da čita i menja, a ostali samo da čitaju.

Očekivana struktura:

```text
public/
├── team/
├── secret/
└── owner/
```

### Rešenje — priprema foldera

Pretpostavljamo da grupa `developers` već postoji, da je `bojan` njen član i da vežbu pokrećemo iz odgovarajućeg radnog foldera, kao `bojan`. Ako grupa ne postoji, prvo izvršavamo `sudo groupadd developers`, zatim `sudo usermod -aG developers bojan` i ponovo se prijavljujemo.

```bash
mkdir public
chmod 777 public
cd public
mkdir team secret owner
```

Komanda `chmod` mora da ima i naziv fajla ili foldera nad kojim menjamo permisije. Samo `chmod 777` nije dovoljno.

### team — samo grupa developers ima sve permisije

```bash
sudo chown root:developers team
sudo chmod 070 team
```

Simbolička alternativa za `chmod` (izabrati jedan od dva načina):

```bash
sudo chmod u=,g=rwx,o= team
```

Očekivane permisije:

```text
d---rwx---
```

`070` je numerički ispravno. Međutim, moramo i da dodelimo grupu `developers`, jer `chmod` ne menja grupu foldera.

Zašto smo promenili vlasnika u `root`? Ako bi `bojan` ostao vlasnik, njegove owner permisije (`---`) imale bi prednost nad grupnim permisijama čak i ako je član `developers`. Linux ne sabira owner i group permisije.

Kada je vlasnik `root`, obični korisnik `bojan` koji je član grupe `developers` pristupa folderu preko grupnih permisija. `root` uz svoje administratorske privilegije može zaobići standardne `rwx` dozvole.

### secret — samo vlasnik ima sve permisije

```bash
chmod 700 secret
```

Simbolička alternativa:

```bash
chmod u=rwx,g=,o= secret
```

Očekivane permisije:

```text
drwx------
```

Vlasnik može da čita, ulazi u direktorijum i menja njegove stavke. Grupa i ostali obični korisnici nemaju pristup sadržaju.

### owner — vlasnik sve, grupa čita i menja, ostali čitaju

Ovo je najvažnija razlika između permisija nad fajlovima i folderima.

Kod direktorijuma `x` ne znači pokretanje programa. Omogućava prolazak kroz direktorijum i pristup njegovim stavkama. Da bi grupa mogla da kreira, briše ili preimenuje stavke, potrebni su joj `w` i `x`. Za normalno izlistavanje i pristup sadržaju potrebni su `r` i `x`.

Zato biramo funkcionalno rešenje u kojem grupa može normalno da čita i menja stavke direktorijuma, dok ostali mogu da ih pregledaju, ali ne i da menjaju sam direktorijum. Kao grupu i ovde biramo `developers` radi praktičnog primera.

```bash
sudo chgrp developers owner
chmod 775 owner
```

Simbolička alternativa:

```bash
chmod u=rwx,g=rwx,o=rx owner
```

Očekivane permisije:

```text
drwxrwxr-x
```

VAŽNO: Permisije foldera ne znače automatski da korisnik sme da čita ili menja sadržaj svakog fajla u njemu. I svaki fajl ima sopstvene permisije. Da bi ostali bili zaista ograničeni na čitanje postojećih fajlova, i ti fajlovi moraju imati odgovarajuće dozvole, npr. `664` za običan tekstualni fajl koji grupa sme da menja.

Ako zadatak doslovno traži samo bitove `rwx`, `rw-`, `r--`, numerički odgovor je `764`:

```bash
chmod 764 owner
```

Odnosno:

```bash
chmod u=rwx,g=rw,o=r owner
```

Međutim, grupa i ostali tada nemaju `x` i ne mogu normalno da pristupe stavkama direktorijuma; `r` im može omogućiti izlistavanje imena. Zato je `775` bolji izbor za praktičnu namenu opisanu u zadatku.

Prvobitno rešenje `754` znači `rwx`, `r-x`, `r--`: grupa nema `w`, pa ne ispunjava zahtev da može da menja direktorijum. Simbolički zapis `u=rwx,g=rx,o=r` zaista odgovara broju `754`, ali opis zahteva nije isti.

### Konačna provera domaćeg

Dok se nalazimo u `public/`:

```bash
ls -ld . team secret owner
stat -c '%a %U %G %n' . team secret owner
```

Očekivani osnovni režimi za funkcionalno rešenje (uz pretpostavku običnih novokreiranih direktorijuma):

| Folder | Numerički | Simbolički | Vlasnik | Grupa |
|--------|-----------|------------|---------|-------|
| `public/` | `777` | `drwxrwxrwx` | bojan | primarna ili nasleđena grupa |
| `team/` | `070` | `d---rwx---` | root | developers |
| `secret/` | `700` | `drwx------` | bojan | primarna ili nasleđena grupa |
| `owner/` | `775` | `drwxrwxr-x` | bojan | developers |

`stat` može prikazati `70` umesto `070` — to je ista vrednost u ovom kontekstu.

Ovo su očekivani rezultati, ne ispis dobijen na tvojoj virtuelnoj mašini.

**Bezbednosna napomena:** `777` na folderu `public` je izričit zahtev ove vežbe, ne preporuka za produkciju. Korisnik koji može da piše i prolazi kroz `public` može, između ostalog, preimenovati ili pokušati da ukloni njegove neposredne stavke, čak i kada nema pravo pristupa njihovom sadržaju. Pristup takođe zavisi od permisija svih roditeljskih direktorijuma (npr. home foldera). Za stvarno deljeni direktorijum kasnije ćemo učiti sticky bit, SGID i druge mehanizme za kontrolu pristupa.

## Najvažnije za zapamtiti

- `chmod` menja permisije; `chown` menja vlasnika i/ili grupu; `chgrp` menja samo grupu.
- `sudo` koristimo samo kada su potrebne dodatne privilegije.
- `groupadd` kreira grupu, a `usermod -aG` dodaje korisnika u dodatnu grupu.
- `-g` i `-G` nisu isto. Ne zaboravljamo `-a` prilikom dodavanja dodatne grupe.
- `groups` i `id` bez imena korisnika prikazuju podatke trenutnog procesa; sa imenom proveravaju sistemsku evidenciju za tog korisnika.
- Restart nije potreban za svaku izmenu konfiguracije. Za novo članstvo u grupi obično je dovoljna nova login sesija.
- Owner, Group i Others predstavljaju odvojene kategorije; dozvole se ne sabiraju.
- Kod foldera je `x` važan za pristup sadržaju, dok pojedinačni fajlovi imaju i svoje permisije.

Nije poenta naučiti sve komande napamet. Zato ih izdvajamo u podsetnik i koristimo dokumentaciju kada zapne. Najvažnije je razumeti mogućnosti, proces i posledice svake komande.

Za samostalno ponavljanje:

```bash
man sudo
man groupadd
man chown
man chgrp
man usermod
man groups
man id
man chmod
```

Referentna dokumentacija: [usermod(8)](https://man7.org/linux/man-pages/man8/usermod.8.html), [groups(1)](https://man7.org/linux/man-pages/man1/groups.1.html), [group(5)](https://man7.org/linux/man-pages/man5/group.5.html), [chown(1)](https://man7.org/linux/man-pages/man1/chown.1.html), [sudo(8)](https://man7.org/linux/man-pages/man8/sudo.8.html) i [Ubuntu FilePermissions](https://help.ubuntu.com/community/FilePermissions).
