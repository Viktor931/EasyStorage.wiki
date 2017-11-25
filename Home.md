# Projektna dokumentacija

Aplikacija EasyStorage namijenjena je zagrebačkom poduzeću koje se bavi uvozom i distribucijom voća i povrća u Hrvatsku. Aplikacija omogućava i osigurava vođenje evidencije o stanju artikala na skladištu, cilj aplikacije je moderniziranje i ubrzanje rada samog poduzeća, te osiguravanje dugotrajne evidencije poslovnih događaja.

Aplikacija razlikuje tri vrste korisnika: direktor, skladištar, te blagajnik. Prilikom prodaje proizvoda skladištar s kupcem dogovara količinu i cijenu svih artikala za koje je kupac zainteresiran, te na temelju tih informacija kreira račun. Tako kreiran račun proslijeđuje se blagajniku koji s kupcem dogovara način plaćanja, te naplaćuje robu. Nakon što je račun podmiren kupac preuzima i odvozi robu sa skladišta.

Direktor ima mogućnost uvida u sve dijelove aplikacije koje koriste blagajnik i skladištar, te u dodatne izvještaje koji govore o kretanju duga svakog pojedinog kupca, te prodanoj količini i cijeni svakog proizvoda. Direktor također ima mogućnost naplate dugovanja i ažuriranje stanja duga kupaca.

# Tehnička dokumentacija
Aplikacija EasyStorage sastoji se od 5 tabova: Skladište, Kupci, Kreiranje računa, Naplata računa, Izvještaji o artiklima.
## Tab Skladište:
 ![](https://github.com/Viktor931/EasyStorage/blob/master/tab%20skladiste.png)

Tab Skladište prikazuje stanje artikala na skladištu. Artikli se jedinstveno identificiraju prema nazivu i datumu zaprimanja na skladište, tako se prikaz stanja skladišta sastoji od 3 kolone; naziva i datuma potrebnih za jednozanačno identificiranje artikla, te količine koja govori o preostaloj količini artikla na skladištu (mjerna jedinica količine je kilogram). Tab Skladište omogućava 3 vrste akcija nad stanjem skladišta: dodavanje novog artikla, ažuriranje postojećeg artikla, te brisanje artikla.

Dodavanje novog artikla koristi se u trenutku dolaska novog artikla na skladište, a omogućeno je na način da korisnik u polje ispod labele naziv artikla unese sami naziv artikla, a u polje ispod labele količina unese zapremljenu količinu. Nakon unesenih podataka korisnik potvrđuje kreiranje artikla pritiskom na gumb „Dodaj“, te se zatim u bazu spremaju uneseni podatci s trenutnim datumon i vremenom. Nakon uspješnog zapisa artikla u bazu prikaz stanja skladišta se osvježava kako bi prikazao novododani artikl.

Ažuriranje postojećeg artikla koristi se u trenutku promjene naziva artikla, a omogućeno je na način da korisnik lijevim klikom miša selektira neki od postojećih artikala prikazanih u stanju skladišta, te se zatim naziv i količina tog artikla prikazuju u odgovarajućim poljima ispod labela naziv artikla i količina, gdje korisnik ima mogućnost izmjena samih podataka. U trenutku kada je korisnik zadovoljan izmjenjenim podatcima pritiskom na tipku „Ažuriraj“ novouneseni podatci se ažuriraju u bazi podataka, te se potom osvježava prikaz stanja skladišta kako bi se prikazala izvršena promjena. Bitno je napomenuti da nije moguće ažurirati vrijednost u polju količina, te se to ostvaruje kreiranjem računa ili brisanjem artikla.

Brisanje postojećeg artikla koristi se u trenutku kada artikl više ne postoji na skladištu, a omogućeno je na način da korisnik lijevim klikom miša selektira neki od postojećih artikala prikazanih u stanju skladišta, te klikom miša na gumb „Obriši“ potvrđuje svoj odabir, nakon čega se podatci u bazi brišu, te se osvježava stanje skladišta kako bi se prikazala izvršena promjena.

Korisniku je zabranjen unos negativne vrijednosti količine. Ukoliko korisnik pritisne lijevu tipku miša nad već selektiranim artiklom, selekcija se uklanja i polja se prazne.
## Tab Kupci: 
 ![](https://github.com/Viktor931/EasyStorage/blob/master/tab%20kupci.png)

Tab Kupci koristi se za prikaz svih kupaca (i njihovih dugovanja) s kojima poduzeće posluje. Svaki kupac jednoznačno se određuje uz pomoć OIB-a, međutim aplikacija omogućuje i unos naziva kupca kako bi se olakšalo pronalaženje svakog pojedinog kupca. Tab Kupci podržava kreiranje novog kupca, te ažuriranje podataka postojećeg kupca.

Kreiranje novog kupca podržano je na način da korisnik u polja ispod labela naziv kupca, OIB kupca, te dugovanje unese odgovarajuće podatke, te unos potvrdi pritiskom na gumb „Dodaj“. Zatim se uneseni podatci zapisuju u bazu, te se prikaz kupaca osvježava kako bi se prikazali uneseni podatci.

Ažuriranje postojećeg kupca podržano je na način da korisnik lijevim klikom miša odabere kupca čije podatke želi ažurirati, te se zatim podatci odabranog kupca upisuju u odgovarajuća polja ispod labela naziv kupca, OIB kupca, dugovanje gdje korisnik vrši izmjene nad podatcima, te klikom na gumb „Ažuriraj“ potvrđuje promjene koje se zapisuju u bazu, te se zatim ažurira popis kupaca kako bi se prikazale promjene.

Prilikom kreiranja novog kupca i ažuriranja postojećeg korisniku se ne smije omogućiti unos OIBa koji nema 11 znakova ili sadrži znakove koji nisu brojevi. Ukoliko korisnik pritisne lijevu tipku miša nad već selektiranim kupcem, selekcija se uklanja i polja se prazne. Dvoklikom na svakog pojedinog kupca otvara se novi prozor s izvješćem stanja duga svakog pojedinog kupca.
## Tab Kreiranje računa: 
 ![](https://github.com/Viktor931/EasyStorage/blob/master/tab%20kreiranje.png)

Tab Kreiranje računa koristi se za kreiranje novog računa u trenutku kada skladištar dogovori cijenu i količinu artikala s kupcem. 

Za unos svakog pojedinog artikla koriste se polja ispod labela artikl, količina i cijena; korisnik odabire artikl iz padajuće liste artikala koji se nalaze na skladištu, te unosi dogovorenu količinu i cijenu. Kada je korisnik završio unos podataka pritiskom na gumb „Dodaj stavku“ potvrđuje unos, te se isti zapisuje u bazu nakon čega se popis stavki računa osvježava kako bi se prikazale unešene promjene.

Ukoliko je korisnik unio pogrešnu stavku ima mogućnost poništenja stavke na način da lijevim klikom miša selektira istu, te pritisne gumb „Poništi stavku“ čime se zapis u bazi uklanja, te se prikaz stavki računa osvježava kako bi se prikazala promjena.

Kada su unesene sve stavke računa korisnik pritiskom na gumb „Kreiraj račun“ potvrđuje unos, te se isti račun proslijeđuje blagajniku koji vrši naplatu računa. Padajuća lista ispod labele kupac može a i nemora biti prazna; ukoliko je prazna kupac nije u mogućnosti izvršiti plaćanje odgodom plaćanja. Padajuća lista prikazuje sve poznate kupce.

Gumb „Osvježi“ koristi se kako bi se osvježile padajuće liste artikala i kupaca nakon što je dodan novi kupac ili novi artikl na skladištu. Količina i cijena ne smiju biti negativni brojevi, te nije moguće dodati dvije ili više stavki koje se odnose na isti artikl.
## Tab Naplata računa:
 ![](https://github.com/Viktor931/EasyStorage/blob/master/tab%20naplata.png)

Tab Naplata računa koristi se prilikom naplate računa od strane blagajnika. Blagajnik u gornjem dijelu prozora vidi popis svih računa kreiranih od strane skladištara, te nakon što lijevim klikom miša odabere račun, u donjem dijelu ekrana vidi sve stavke tog računa.

Gumb „Poništi račun“ koristi se u trenutku kada kupac odustane od kupovine robe (ili ako je došlo do greške prilikom kreiranja računa), a koristi se na način da korisnik lijevim klikom miša odabere željeni račun, te pritisne gumb „Poništi račun“, te se iz baze uklanja račun i tab se osvježava kako bi se prikazale promjene.

Gumbi „Račun plaćen“ i „Odgoda plaćanja“ koriste se kada je kupac podmirio račun, a koriste se na način da blagajnik lijevim klikom miša odabere željeni račun, te klikne gumb. Potom se podatci u bazi ažuriraju na način da se artikli na skladištu smanje za prodanu količinu. Glavna razlika između gumba „Račun plaćen“ i „Odgoda plaćanja“ je to što se prvi koristi u slučaju kada kupac odmah plaća račun, a drugi u slučaju kada kupac uzima robu na dug. Gumb „Odgoda plaćanja“ dozvoljava plaćanje isključivo kada je kupac dodan na račun, te ujedno i ažurira stanje duga odabranog kupca.
Gumb „Osvježi“ koristi se kako bi se osvježio popis kreiranih računa.
## Tab Izvještaji o artikima: 
 ![](https://github.com/Viktor931/EasyStorage/blob/master/tab%20izvjestaji.png)

Tab Izvještaji o artiklima prikazuje sve artikle koji su bili zaprimljeni na skladište, sortirane silazno s obzirom na vrijeme dodavanja na skladište. Dvoklikom na svaki pojedini artikl otvara se prozor s Izvješćem o odabranom artiklu.

Uz prethodno objašnjene tabove aplikacija sadrži i dvije vrste izvještaja: Izvještaj o kupcu i Izvještaj o artiklu.
## Izvještaj o artiklu:
 ![](https://github.com/Viktor931/EasyStorage/blob/master/izvjestaj%20artikl.png)

Izvještaj o artiklu grafički prikazuje prodanu količinu za svaku pojedinu cijenu u obliku stupičastog grafa. Ispod svakog pojedinog stupca nalazi se cijena po kojoj je artikal prodan za količinu koja je naznačna na vrhu stupca. Izvještaju se pristupa dvoklikom na artikl koji se nalazi na tabu Izvještaji o artiklima.
## Izvještaj o kupcu:
 ![](https://github.com/Viktor931/EasyStorage/blob/master/izvjestaj%20kupac%20graf.png)

 ![](https://github.com/Viktor931/EasyStorage/blob/master/izvjestaj%20kupac%20tabela.png)

Izvještaj o kupcu sastoji se od dva taba: Graf i Tabela. Na tabu Graf nalazi se grafički prikaz dugovanja odabranog kupca kroz vrijeme; x os prikazuje vrijeme postojanja duga, dok os y prikazuje iznos duga.

Na tabu Tabela nalazi se tablični prikaz promjena dugovanja odabranog kupca. Na lijevoj strani ekrana nalazi se prikaz promjene dugovanja, u kojemu se prikazuje iznos promjene (negativan broj predstavlja slučaj kada je kupac otplatio dio duga, a pozitivan slučaj kada se kupčev dug poveća), ukupno dugovanje u trenutku promjene, vrijeme promjene, i razlog promjene (odgoda plaćanja predstavlja slučaj kada je kupac račun platio odgodom plaćanja, a ažurirano stanje predstavlja slučaj kada je kupčevo stanje duga bilo ažurirano u tabu Kupci). 

Odabirom promjene dugovanja koja je nastala odgodom plaćanja s desne strane prikazuju se stavke računa zbog kojeg je nastala promjena dugovanja. Stavke računa sastoje se od kolumni naziv i datum (potrebne za jednoznačno određivanje prodanog artikla), količine i cijene.

## Korisnici
Aplikacija razlikuje tri vrste korisnika: direktor, skladištar, blagajnik. Direktor ima pristup svim djelovima aplikacije. Skladištar ima pristup tabovima: Skladište, Kupci, Kreiranje računa ali nema mogućnost otvaranja izvještaja o kupcu na tabu Kupci. Blagajnik ima pristup samo tabu Naplata računa.

### Pomoć pri korištenju aplikacije
![](https://github.com/Viktor931/EasyStorage/blob/master/help.png)

Ukoliko korisnik nije siguran kako koristiti aplikaciju pomoć može potražiti pritiskom na tipku f1
 
Ukoliko objašnjenja koja su dostupna pritiskom na tipku f1 nisu dovoljno jasna, korisnik može kontaktirati kreatora aplikacije na mailu: vmalab@foi.hr.
