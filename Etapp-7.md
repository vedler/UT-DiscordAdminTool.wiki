## 7. Etapp

Uue testkeskkonna leiab siit:
[http://84.50.170.57:8080/](http://84.50.170.57:8080/) 

Etapi commiti leiab siit: [e143cd3](e143cd32348d4bb9499d79de68b8847b565d5db6)

***

### Täidetud etapid ning seletused

* 1.2 Andmebaasi andmete esitamine
  * Profile page ning ka super-admin kasutaja all kõigi kasutajate vaade
  * Kõrvalmärkuseks see, et läksime üle MongoDB peale
* 1.3 Agregeeritud andmete esitamine
  * Server data tab, kus näidatakse kõigi serverite kasutajaid, mis sellele ligi pääsevad ning lisaks nende kasutajate endi andmeid ka
* 2.4 AJAX
  * Esitasime selle juba uuesti korra ning näitasime, et tagastatakse ainult JSON data. Lehtede osade laadimisel saadetakse ainult templatei põhi, mis on minimaalse suurusega. Templatei linki ennast ei ole võimalik lisada, sest front-endil ei ole ligipääsu failisüsteemile ning template failid ei tohiks samuti olla avalikud meie arvates.
  * Lisaks sellele on mõningad muud asjad lahendatud nüüd AJAXiga, nagu näiteks serveritele messagei'te saatmine ning ka kasutajatele õiguste lisamine.
* 2.5 Veebilehel sisu esitamine kaardil
  * Lisatud eraldi tab kaardi jaoks
* 2.7 XML-põhiste keelte kooskasutus
  * Tehniliselt on meil mõned configid XMLiga lahendatud kui ka template engine kasutab custom tag'e lihtsalt. Probleemiks selle ülesande juures on see, et Node.js on väga tugevalt JSON põhine ning XML'i põhiseid asju praktiliselt üldse ei kasutata.
* 2.9 Audentinutele sisu
  * Kasutajad ei näe kõigi serverite infot ega ka kõiki kasutajaid, kui nad pole super-admin kasutaja
  * Lisaks sellele on kõigil teistel kasutajatel peale super-admini tarvis lisada spetsiifilised õigused, et neid servereid näha. (Edit users alt on võimalik seda muuta)
  * Kõrvalmärkuseks see, et super-admin kasutaja on kõige esimene kasutaja kes regab lehele, ehk siis süsteemi admin reaalsetes stsenaariumites.
