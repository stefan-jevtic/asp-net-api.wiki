# ASP.NET CORE PROJEKAT DOKUMENTACIJA
## Autor Stefan Jevtic 45/15 

### Tema projekta i opis
Tema projekta je kupovina knjiga iz online biblioteke, projekat sadrzi dve aplikacije: API i WebApp. Projekat podrzava dve uloge sa korisnike, uloga admina i customera, ove dve uloge omogucavaju razlicite privilegije. WebApp sluzi kao admin panel i preko njega se vrse CRUD operacije nad entitetima nad kojim je to moguce i neophodno. API aplikacija ima siri spektar mogucnosti. API omogucava registraciju korisnika, logovanje preko JWT tokena.

Customer ima sledece mogucnosti: uplata novca na racun, proveravanje bilansa racuna, izlistavanje transakcija koje je obavio(transakcija ukljucuje: uplata novca na racun - Input, i kupovina knjiga submitovanjem korpe - Output), dodavanje knjiga u korpu, izlistavanje korpe, updatovanje kolicine knjiga u korpi, brisanja knjiga iz korpe i obavaljanje kupovine(submitovanje korpe i na taj nacin se kreira porudzbina a korpa se prazni), takodje korisnik moze da updatuje svoje podatke preko apija ili da obrise svoj nalog i omoguceno mu je slanje mejla.

Admin ima sledece mogucnosti: Da izvrsava CRUD aplikacije nad entitetima nad kojim je to moguce i neophodno preko apija plus sve mogucnosti koje ima i korisnik. Sve rute koje imaju prefix "Admin" predstavljaju admin panel i obican korisnik im ne moze pristupiti.

WebApp nije zasticen autentifikacijom i moguce je da mu pristupi bilo ko i da obavlja CRUD operacija preko GUI-a.

## Postavljanje projekta
Projekat koristi mysql bazu. Nakon kloniranja projekta pokrenuti migracije a nakon toga pokrenuti konzolnu aplikaciju FakingData da bi se baza popunila inicijalnim podacima potrebnim za rad.

## Uputstvo za pregldanje
Rute koje ne zahtevaju slanje nikakvih parametara kao sto su npr: api/User, api/Wallet izvlace iz JWT tokena id usera i onda obavljaju akciju brisanja, listanja itd pa samim tim nije potrebno da se salje id usera. Prilikom logovanja u swaggeru neophodno je ukucati rec - Bearer i nakon toka zalepiti kljuc koji je server vratio, primer: Bearer aijsbdsoy772fh28gfeywuhg2e7. Parametri za email server se nalaze u appsettings.json u API projektu, podesiti odgovarajucu gmail adresu i password. Prilikom updatovanja nekih entiteta kao sto je informacije o korisniku, nije potrebno da se posalju svi podaci koji su izlistani u swaggeru ali se moraju obrisati oni koji se ne salju.

## Dijagram baze podataka
[Dijagram](https://imgur.com/7zyXMj9)

### Kredencijali za logovanje
admin - email: admin@admin.com, password: admin123

user - email: user@user.com, password: user123