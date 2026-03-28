# fizika

## katapultos feladatok szögben eldobos

 talajszintről v0 = 18 m/s sebességgel hajítunk el egy követ a vízszinteshez
képest α = 30◦-os szögben. Az eldobás után mennyi idővel éri el a kő a talajt? (A légellenállást hanyagoljuk el!)

Az előző feladatban az eldobás helyétől számítva milyen távol éri el a kő a talajt?

Egy kosárlabdázó a kosártól vízszintesen 10 m távolságra áll. A labdát 2,5 m magasságból dobja el v_0 = 12 m/s kezdősebességgel, a vízszintessel bezárt 45-os szögben. Milyen magasan lesz a labda, amikor eléri a kosár síkját (vagyis 10 méter megtétele után)?


F1. Egy h = 45 m magas épület tetejéről egy követ
dobunk el a vízszinteshez képest α = 30◦
-os szögben
ferdén felfelé, v0 = 20,0 m/s kezdősebességgel. (A légellenállást hanyagoljuk el, g = 9,8 m/s2
.)
a) Az indítást követően mennyi idővel éri el a kő
a talajt?
b) A mozgás során mekkora a kő talajtól mért legnagyobb távolsága?
c) Mekkora sebességgel éri el a kő a talajt?

## rugos feladatok párhuzamos VS soros rugó

. Ismeretlen erősségű rugót egy 6 N/cm rugóállandójú rugóval sorba kapcsolunk.
Az így kapott rendszer 4 N erő hatására 1 cm-rel nyúlik meg. Mekkora az ismeretlen
rugó rugóállandója?

Ugyanezt a két rugót k1= 6 N/cm és k2= 12 N/cm most párhuzamosan kapcsoljuk össze. Mekkora erő kell ahhoz, hogy a rendszert 1 cm rel megnyújtsuk?


## prefixumok

1. Egy emberi hajszál hossza 1/25 hüvelykkel növekszik naponta. Körülbelül hány
nanométerrel nő a hajszál másodpercenként? (1 hüvelyk egyenlő 2,54 cm-rel.)

## leesős feladatok

Egy szabadon eső test az útja utolsó másodpercében kétszer akkora utat tesz meg, mint az első két másodpercben összesen. Milyen magasról esett le?

Egy szabadon eső test az útja utolsó 30 méterét 1 másodperc alatt teszi meg. Mekkora sebességgel csapódik a földbe?

F4. Milyen magasról esett le az a kezdősebesség
nélkül elengedett test, amely mozgásának utolsó másodpercében 50 m utat tett meg? (A légellenállást hanyagoljuk el, g = 9,8 m/s2
.)


## surlodas


8. Egy vízszintes síkú versenypályán a kanyar ívének görbületi sugara r = 25 m.
Egy egyenletesen haladó versenyautó v = 45 km/h sebességgel még éppen megcsúszás nélkül be tudja venni a kanyart. Mekkora a kerekek és a pálya közötti tapadási
súrlódási együttható?

Egy mű repülő r = 250m sugarú függőleges körpályán (hurokban) repül. Mekkora sebességgel kell haladnia a hurok legfelső pontján, hogy a pilóta "súlytalannak" érezze magát (vagyis az ülés ne nyomja őt)?

Egy láncos körhintán az L = 5 m hosszú láncon függő ülés a függőlegessel 30os szöget zár be forgás közben. Mekkora az ülés kerületi sebessége?

## inga

. L = 80 cm hosszúságú fonálra pontszerű testet rögzítünk, a fonalat
pedig a mennyezethez erősítjük. A testet úgy indítjuk el, hogy vízszintes
síkú körpályán mozogjon (kúpinga). Az inga függőlegessel bezárt szöge
α = 30◦. Mekkora az inga periódusideje


Ugyanezt a testet és fonalat ($L=80 \text{ cm}$) sima matematikai ingaként használjuk (egy síkban leng). Mekkora lesz ekkor a lengésideje?


## csuszás

Vízszintes asztalon egy m = 2 kg tömegű téglát húzunk vízszintes irányban
F = 10 N nagyságú erővel. Mekkora gyorsulással mozog a tégla, ha a csúszási súrlódási
együttható az asztal és a tégla között µ = 0,3?

Egy $\alpha = 30-os hajlásszögű lejtőre helyezzük ugyanezt a 2kg-os téglát mu = 0,3. Mekkora gyorsulással indul el lefelé, ha magára hagyjuk?



```yaml
version: '3'

services:
  websrv:
    image: nginx
    networks:
      - internal
    volumes:
      - ./webroot:/usr/share/nginx/html

  db:
    image: mariadb
    restart: always
    environment:
      - MARIADB_ROOT_PASSWORD=${MY_PASSWORD}
    networks:
      - internal

  adminer:
    image: adminer
    restart: always
    networks:
      - internal

  terminal:
    image: wettyoss/wetty
    ports:
      - "3000:3000"
    environment:
      - REMOTE_SSH_SERVER=127.0.0.1
    networks:
      - internal

  traefik:
    image: "traefik:v2.9"
    container_name: "traefik"
    command:
      - "--api.insecure=true"
      - "--providers.docker=true"
    ports:
      - "80:80"
      - "8080:8080"
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock:ro"
    networks:
      - "bridge"
      - "internal"

networks:
  bridge:
  internal:
```
