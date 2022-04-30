**Etapp 1:**

Alustasin põhi funktsionaalsusse saamisega. Kuna polnud varem vue-ga väljaspool ühte ainet kokku puutunud, tuli kõike üpriski nullist õppida. Alustasin uue projektiga ja töötasin selle kallal, et kasutaja saaks sisestada asukoha kordinaate ning muuta kuupäeva. Kui see tööle saadud, andis kiire google search, et leidub selline npm package nagu suncalc, mida saab kasutada päikese erinevate faaside arvutamiseks. Proovitöö dokumentatsioonis oli kirjas, et tuleks arvutada astronoomiline koidik ja loojang (ehk kui päike 18 kraadi vaataja jaoks horisondist allapoole) kasutasin ära suncalc'i nauticalDusk ja nauticalDawn meetodeid. Nende meetodite kaudu sain ka arvutada öö pikkuse.

**Etapp 2:**

Arvutamine tööle saadud ja vastused kuvatud, hakkasin töötama asukoha kaardile kuvamise ja sealt kordinaatide kätte saamisele. Otsustasin vue-google-maps kasuks, mis on vue 3 jaoks mõeldud google maps komponent. Kasutama pidi EPSG:4326 kordinaatide süsteemi ja google kasutab WGS84, mis on sama asi, lihtsalt teise nimega. Valisin just google maps'i, sest see on enamus inimestele tuttav.

Kõige raskem oli kordinaatide komponentide vahelise suhtluse tööle saamine ja ka kaardi vaate muutmine käsitsi sisestatud kordinaatide kaudu. Natukene googeldamist ja sain selle lahendatud $emit ja $refs kaudu. Kui see tehtud mõtlesin, et väga tüütu on, kui iga kord kui markerit liigutada, liigub kaasa ka ekraan, selle jaoks tuli koodi natukene ümber muuta, aga sai ka see tööle.


**Etapp 3:**

Öö piirjoone visuaalne kuvamine oli üks raskemaid osasid sellest projektist. Mitte just keerukuse, vaid töötava(või tööle saadava) package'i leidmise tõttu. Seda ülesannet lahendas päris mitu erinevat moodulit, aga see mille ma lõpuks tööle sain, oli leaflet'i kaardi overlay, mis arvutas ja kuvas terminaator joone kaardile. Kui oleks kohe alustanud otsimist terminator mõistega, oleks vast lahendus kiiremini tulnud. Kuupäeva ja kellaaja valiku tegemine oli juba eelnevalt tehtud ja üks meetod hiljem töötas ka see.


**Etapp 4:**

Eelnevad valmis, siis tegelesin natukene loetavuse ja kasutajasõbralikkusega. Erinevate vaikeväärtuste tõttu nägi programm suhteliselt rõve välja ja joondades elemendid ühele joonele sain lehe palju loetavamaks. Lisasin ka router'i ning teise lehe, kus kirjutasin lahti osad programmiga seonduvad mõisted, lisasin router'ile erinevad värvid olenevalt, mida nendega tehakse(kas on aktiivne leht või hiir peal). Lisasin ka teise nupu, mis arvutab päikse tõusu ja öö pikkust horisondi suhtes.

Avastasin ka, et github laseb projekte hostida, misjärel proovisin ja sain ka tööle GitHub Pages: https://viibur.github.io/cgi_2022_internshipHW/

Ma ei jäänud leaflet mapiga väga rahule. Terminaator joon kuvatakse ainult osa kaardil ja kui proovisin panna kaarti kindlate piirjoonte vahele, kadus terminator overlay ära. Kindlasti ei ole projekt ka visuaalselt väga ilus. Proovisin teha selle kergesti loetavaks ja kasutatavaks.


Ajakuluks kõik kokku tuli kuskil ~16-17h.



