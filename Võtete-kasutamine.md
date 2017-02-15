Enne idee valimist saame me paika panna kriteeriumid, millele meie projekt peaks vastama ning millised võtted sinna alla kuuluvad.

[Võtted leiab siit.](https://courses.cs.ut.ee/2017/vl/spring/Main/Practices#votted)

Esimese etapiga on meil plaanis teha ära repositoorium, projektiplaan ja mingi lihtne visuaalne prototüüp erinevatest lehe funktsionaalsuse osadest.

Sellega saavad tehtud etapid (3/26):

* 1.10 - Rakenduse koodirepositooriumi üles seadmine (tähtajaline, 1. etapp)
* 2.10 - Prototüüp (tähtajaline, 1. etapp)
* 3.6 - Projektiplaan (tähtajaline, 1. etapp)


Suur enamus võtetest saab juba kasutajasüsteemiga tehtud, niiet põhimõtteliselt projekti idee ise võib olla väga lihtne, aga peaks olema kasutatav kasutajasüsteemiga, mis kasutab peale kõige muu ka erinevaid autentimisvahendeid nagu Facebook või ID kaart.

Kasutajasüsteemi tingimused (9/26):

* Võimalik sisse logida
 * 1.1 - Andmete salvestamine andmebaasi
 * 1.2 - Andmebaasi andmete esitamine (sh. JOIN lause)
* Erinevad autentimismeetodid
 * 2.2 - Pangalingi kasutamine
 * 2.3 - Autentimine (Facebook, Google Account, Live Id, OpenId, LDAP/Kerberos, ...)
 * 3.1 - Autentimine (ID-kaart)
* Kasutajaõiguste põhjal lehe sisu (nt. Admin Control Panel)
 * 2.9 - Autoriseerimine (st. ainult meldinutele kättesaadav funktsionaalsus ja sisu)
 * 1.8 - Meldimise (i.k. log in) järel näidatakse lehte, millele kasutaja soovis minna (st. millele viidati) - (a la lähed ACP lingile ja küsib sisselogimist kui juba pole sisse logitud)
* Kasutajaõiguste muutmine
 * 1.3 - Agregeeritud andmete esitamine
 * 2.6 - Võrguühenduseta kasutatav vähemalt osa funktsionaalsust - a la väljaspoole ühendus puudub mingisuguse asjaga, aga rakenduse siseselt saab kasutajaõiguste muudatusi ikka teha

Järgnev osa tuleb mugava frameworki valimisest, näiteks CodeIgniter ning selle kasutamine eraldiseisvate osadena (MVC ülesehitus). Siin muidugi on ainult 2 tingimust ning mõnel juhul võib olla mõistlikum mitte kasutusele võtta frameworki, kui meil selle jaoks otsest vajadust pole.

Antud frameworkiga peaks olema mugavam teha (2/26):

* Mitmekeelset funktsionaalsust, kus keeltefailid on näiteks XMLiga esitatud (keelte muutmine muudab sisu JS/AJAX abil?) - Siinkohal siis peaks kogu meie lehe sisu, mida me ei lae kuskilt mujalt mingi requestiga sisse olema defineeritud lihtsalt viitega milline string võtta keelefailist ning vastavalt keele valikule võetakse õigest failist samale viidale vastav string sisuks. I.e. meil on element `<p lang-id="hello-world"></p>` mis täidetakse eesti keele valiku puhul `<p lang-id="hello-world">Jou-jou.</p>` ja default/inglise keelse settingu puhul `<p lang-id="hello-world">Hello world!</p>`, XML failides (nt _lang-et.xml_ ja _lang-en.xml_) oleks vastavalt siis `<hello-world>Jou-jou.</hello-world>` ja `<hello-world>Hello world!</hello-world>`.
 * 2.8 - mitmekeelne kasutajaliides
 * 2.7 - XML-põhiste keelte kooskasutus (HTML laiendamine teiste keeltega kasutades nimeruume elementide, töötlusjuhiste ja atribuutide eristamiseks)

Valitud idee võiks näiteks kasutada mingit välist WebSocketi põhist APId, sest siis saaks kasutusele võtta ka järgmised võtted (5/26):

* WebSocketite kasutus
 * 2.1 - Andmete surumine (st. data push)
* Request-response kasutamine ja hilisem laadimine saades responsei
 * 1.5 - Leheosade hilisem laadimine
 * 1.4 - Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele (Soovitatud raamat: JavaScript: The Good Parts - võimalik laenutada ka kooli raamatukogust)
* Vastavalt responseile tekivad meil ka uued navigeerimisviisid dünaamiliselt, mida saame AJAXi abil näiteks esitada?
 * 1.7 - AJAX viited (bookmarks)
 * 2.4 - AJAX kasutamine - siin tekib küll küsimus, et mida need kriteeriumid antud AJAXi osa all täpsemalt tähendavad? kui me teeme request-response nt WebSocketi serveriga, siis antud XMLHTTPRequest asju me ei tee, aga responseis on meil JSON objektid (nt array Discordi messagetest) mida me siis vastavalt esitame), bookmarki genereerime me samuti vastavalt näiteks serveri nimele + channeli nimele vms (Discordi puhul)

Üldises pildis tasub meil lõpuks lihtsalt võtta kasutusele erinevaid häid development meetodeid ja optimiseerimisi, tänu millele saame me suht generic võtted ka kõik tehtud.

Antud võtted oleks (6/26):

* Tooltipid igast asjade puhul (mouse hover nt)
 * 1.6 - interaktiivne ehk rakendusesisene abiinfo
* Optimiseerime cacheimise ja asjadega
 * 3.2 - Päringute arvu ja mahu piiramine (st. veebirakenduse optimeerimine, sh. cache päiste kasutamine, Google PageSpeed?) (tähtajaline, 6. etapp)
* Hoiame igast JS ja CSS asju näiteks CDNis, aga hoiame ka mingeid local faile mida kasutada, kui me ei suuda CDNiga ühendust luua
 * 1.9 - CDN failide test: kui CDN serverile ligipääs puudub kasutatakse kohalikku faili
* Automaattestid (unittestid?) developmenti jooksul jooksvalt
 * 3.3 - Automaattestid (tähtajaline, 6. etapp)
* Jõudlustestid
 * 3.4 - Jõudlustestid (tähtajaline, 6. etapp)
* Esitamiseks, testimiseks kasutame mingit testkeskkonda
 * 3.5 - Rakenduse ülesseadmine testkeskkonda (tähtajaline, 2. etapp)


Peale kõige selle jääb alles ainult üks võte, mille me saame lihtsalt kuidagi sisse toppida (1/26):
* 2.6 - Veebilehel sisu esitamine kaardil (siin mõeldakse Google Mapsi nt)