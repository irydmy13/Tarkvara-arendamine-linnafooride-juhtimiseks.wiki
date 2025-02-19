# 1. Projekti Ülevaade

## Projekti eesmärk
Projekti eesmärgiks on arendada tarkvara, mis aitab optimeerida linnas toimuvat liiklusvoogu, vähendades ummikute tekkimist ja kiirendades liikluse liikumist. Süsteem jälgib reaalajas liiklusandmeid, kasutades andureid ja kaameraid, ning muudab valgustussignaalide vahetamise aega vastavalt liikluse tihedusele.

## Probleemi kirjeldus
Tänapäeval on paljudes linnades liiklusummikud sagedased ja võivad põhjustada suurepärase aja raiskamise, õhusaaste kasvu ja isegi õnnetusi. Traditsioonilised valgustusfoorid ei pruugi alati arvestada tõhusalt liikluse koormusega, mis toob kaasa tarbetu seisaku ja suurendab ummikute tõenäosust. 

## Lahenduse kirjeldus
Projekti lahendus seisneb tarkvara arendamises, mis analüüsib reaalajas liiklusvoo andmeid, et reguleerida valgusfooride signaalide vahetamist. Kasutatakse erinevaid tehnoloogiaid:
- **Liiklusandurid ja kaamerad**, et koguda andmeid liikluse kohta.
- **Tehisintellekti ja masinõppe algoritmid**, et prognoosida liiklusummikut ja optimeerida valgustusfooride juhtimist.
- **Reaalajas analüüs**: Süsteem muudab fooride tööaega vastavalt reaalajas kogutud andmetele.

## Arhitektuur
Projekti arhitektuur sisaldab mitmeid komponente, mis töötavad üheskoos:
- **Frontend**: Kasutaja liides, mis kuvab liiklusvoogude ja valgustusfooride olekuid reaalajas. Liides on loodud kasutades **React** või **Vue.js** raamistikku, et pakkuda intuitiivset ja vastupidavat kogemust.
- **Backend**: Süsteemi serveri- ja logikaosa, mis töötab liiklusandmete töötlemiseks ja fooride juhtimiseks. **Flask** või **Node.js** kasutamine API-de jaoks võimaldab kiiret andmevahetust.
- **Andmebaas**: Kõik kogutud andmed, sealhulgas liiklusvoo ajalugu ja fooride ajakava, salvestatakse andmebaasis nagu **PostgreSQL**, et need oleksid kergesti juurdepääsetavad ja analüüsitavad.
- **Riistvaraline integratsioon**: Süsteem integreerib kaamerad ja andurid linna eri osadesse. **MQTT** protokoll aitab andmeid edastada API-le, mis võimaldab süsteemi reaalajas jälgimist ja juhtimist.

Arhitektuur võimaldab paindlikku, turvalist ja skaleeritavat lahendust, et sobituda igasuguste linnakeskkondade ja erinevate liiklusvoogude vajadustega.

[Tagasi paelehele](https://github.com/irydmy13/Tarkvara-arendamine-linnafooride-juhtimiseks/wiki)