Welcome to the Tarkvara-arendamine-linnafooride-juhtimiseks wiki!
# Projekti Ülevaade

## Projekti eesmärk
Arendada tarkvara, mis optimeerib linnafooride juhtimist, kasutades reaalajas liiklusandmeid ja analüüsides neid, et vähendada ummikuid.

## Probleemi kirjeldus
Linnafooride aeglane ja ebaefektiivne juhtimine võib põhjustada liiklusummikuid, suurendades saasteainete heidet ja raisates aega.

## Lahenduse kirjeldus
Arendame süsteemi, mis muudab valgustussignaalide vahetamist reaalajas, tuginedes liiklusandmete analüüsile. Kasutame andureid, kaameraid ja masinõppe algoritme.

## Arhitektuur
- **Frontend**: Kasutame Reacti või Vue.js-i, et luua kasutajasõbralik liides, mis kuvab liiklusvooge ja fooride olekuid.
- **Backend**: Kasutame Python Flaski või Node.js-i API loomiseks, mis töötleb liiklusandmeid ja haldab fooride muutmist.
- **Andmebaas**: PostgreSQL salvestab kogu liiklusandmed ja fooride ajaloo.
- **Riistvaraline integreerimine**: Kasutame MQTT protokolli ja kaameraid/andureid liiklusvoo jälgimiseks.

# Arhitektuur

## Frontend
- Kasutatakse **React** või **Vue.js** raamistikku kasutajaliidese loomiseks.
- Andmed liikuva foori olekute kohta kuvatakse kaartide ja graafikutena.

## Backend
- **API**: Kasutame **Flask** või **Node.js** API-de loomiseks, mis tegelevad liiklusandmete töötlemisega.
- **Liiklusandmete töötlemine**: Kõik liiklusandmed saadetakse API kaudu ning neid töödeldakse reaalses ajas.

## Andmebaas
- **PostgreSQL** on valitud andmebaas, mis talletab liiklusandmed.
- Andmebaas sisaldab tabeleid fooride ajaloo ja liiklusvoogude kohta.

## Riistvaraline integratsioon
- Kasutame **MQTT** protokolli, et edastada anduridelt ja kaameratelt saadud andmed API-le.
- Andurid ja kaamerad paigaldatakse linna erinevatesse kohtadesse liiklusvoo mõõtmiseks.

# Riskianalüüs

- **Vale API seadistus**: Kui API ei suuda õigesti töödelda liiklusandmeid, võivad tekkida tõrked.
    - *Lahendus*: Täiendavad testimis- ja arendusetapid, et tagada API täpsus.
- **Anduri rike**: Kui andur ei tööta õigesti, ei saa süsteem õigeid andmeid.
    - *Lahendus*: Kasutame varusüsteeme ja hädaolukorra haldust.
- **Koodihaldus**: Keeruline kood võib muuta arenduse keeruliseks.
    - *Lahendus*: Kasutame puhtaid koodihaldamise tavasid ja refaktoreerimist.

