# AWK

## Pipe operator |

Na ovaj način možemo proslediti pretragu ili bilo šta drugo:

```bash
ls | grep results.txt

ls | grep r
```

![Pipe Linux Commands - pipes](./screenshots/pipes.png)

Jako korisno kada recimo hoćemo da pretražimo folder sa slikama i da li određena slika postoji u projektu.

### Vežba - napiši komandu koja će vratiti sve txt fajlove:

```bash
ls | grep '\.txt$'
```

PS. mada sam uspeo i bez regex sa:

```bash
ls | grep .txt
```

### XARGS

Ako želimo da pretražimo da li u pretraženim fajlovima imamo određenu reč ili slovo, koristimop xargs

```bash
ls | grep '\.txt$' | xargs grep "a"
```

![Xargs Linux Commands - xargs](./screenshots/xargs.png)

| Komanda               | Znaćenje
|-----------------------|-------------------------------|
ls ->                   | Izlistaj sve fajlove
grep '\.txt$' ->        | Pretraži sve fajlove koji se završavaju na .txt
xargs grep "a" ->       | Iz tih pronađenih fajlova izdvoji sve redove koji sadrže slovo a.

### awk komanda

Napravili smo fajl data.txt u koji smo u vidu table upisali:

| Ime       | Ocena     | Datum
|-----------|-----------|-----------|
| Bojan     | 10        | 09.05.2027 
| Jelena    | 8         | 05.05.2027
| Marko     | 9         | 02.05.2027

Ako želimo da ispišemo jednu kolonu na primer, želimo samo imena, koristićemo awk

```bash
awk '{print $1}' data.txt
```

![Awk Linux Commands - awk](./screenshots/awk.png)

ALI:

Šta ako želimo da ispišemo samo određene rezultate određene kolone?

Na primer želimo da vidimo samo redove gde su ocene veće od 8:

```bash
awk '$2 > 8 {print $1, $2, $3}'
```

| Komanda       | Značenje
|---------------|---------------------------------------------------|
| $2 > 8        |  Nađi mi sve gde je u koloni 2 vrednost veća od 8
| print         | ispiši -> očekuje format
| $1, $2, $3    | Kolona 1, kolona 2, kolona 3

### Vežba:

>
>Naći sve kojima je datum ispita 05.05.2027 i da samo ispišemo ime te osobe.
>

```bash
awk '$3 == 05.05.2027 {print $1} data.txt'
```

Izbacio je ništa :)

Zato što ovaj datum nije klasičan br i kao i u programiranju, treba ga staviti pod navodnike:

```bash
awk '$3 == "05.05.2027" {print $1} data.txt'
```

![Awk Linux Commands - awk2](./screenshots/awk2.png)

### Jedan realan primer AWK-a

Postoji komanda df:

```bash 
df
```

Koja služi da prikaže naš fajl system:

![Df Linux Commands - df](./screenshots/df.png)

Koliko šta uzima, šta sve ima itd.

Ako želimo u čitljivijem formatu:

```bash
df -h
```

Pokazaće tačno koliko šta zauzima u MB - GB. Korisno da proverimo koliko imamo prostora na serveru.

Ali

Pošto nam ne treba sve mi možemo da kažemo:

```bash
df -h | awk '{print $1, $4}'
```

![Awk Linux Commands - awk3](./screenshots/awk3.png)

Međutim, ako bismo hteli da ispišemo bukvalno samo Size i to bez oznaka M i G, dakle samo brojke:

```bash
df -h | awk '{print $2+0}'
```

S ovim +0 mi smo mu rekli: "Zaokruži mi sve na broj - izbaci slova". On zapravo doda 0 broju i izbaci slovo tako da ostane ispis samo brojki.

E sad, možemo i da tražimo samo pozitivne brojeve i čak da tražimo samo GB, ništa manje.

```bash
df -h | awk '$2+0 > 1 && $2 ~ /G/ {print $2+0}'
```

Ovim smo tražili da nam ispiše kolonu 2 sa samo brojkama ($2+0) i da kolona 2 sadrži Gigabajte ($2 ~ /G/).

![Awk Linux Commands - awk4](./screenshots/awk4.png)

### Vežba: Pronaći i ispisati svekod kojih je Available manji od 5 G

>
> Hint: lakše je uraditi samo sa df umesto df -h. Proveriti šta tačno vraća Available
>

```bash
df | awk '$4 > 5242880 {print $1, $4}'

df | awk '$4 > 5*1024*1024'
```

![Awk Linux Commands - awk5](./screenshots/awk5.png)

### Vežba: Sada ovaj rezultat koji smo dobili ispisati sa GB:

```bash
df | awk '$4 > 5*1024*1024 {print $4/1024/1024 "G"}'
```

![Awk Linux Commands - awk6](./screenshots/awk6.png)

## Printf

```bash
df | awk '$4 > 5*1024*1024 {printf "%f" $4/1024/1024 "G"}'
```

Sa ovim "%f" rekli smo da nam ispiše sve kao float. Možemo i dalje formatirati:

```bash
df | awk '$4 > 5*1024*1024 {printf "%.2f GB\n", $4/1024/1024}'
```

![Awk Linux Commands - awk7](./screenshots/awk7.png)

Printf služi da bolje formatiramo ispis.

### Domaći

>