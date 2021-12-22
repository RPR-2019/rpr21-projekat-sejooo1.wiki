# Sistem za upravljanje klijentima kompanije (CRM)
### Generalna pitanja o temi
1. Šta je tačno svrha ove aplikacije?
2. Da li ona treba biti implementirana za jednu kompaniju konkretno (npr. kompanija za game development), tj. da li treba da postoji osoba koja kontaktira klijente i u ovisnosti o njihovim željama, te podatke prosljeđuje ostalim zaposlenim u kompaniji koji prave to što klijent traži (u slučaju kompanije za game development zaposleni prave igru na osnovu želja klijenta)?
3. Ako treba biti implementirana za više kompanija, kojim biznisima se mogu baviti te kompanije?
4. Da li možete dati real-life primjer ovakvog sistema?

### Pitanja o izgledu i funkcionalnostima aplikacije
1. Da li ova aplikacija treba imati različit login, izgled i same funkcionalnosti za administratora sistema, zaposlene u određenim odjelima, klijente, itd i čemu tačno koja rola može da pristupa i koje akcije da izvršava?
2. Koliko odjela kompanija treba da ima i koji su to odjeli (da li uopšte ima posebne odjele, npr. menadžment, odjel za prodaju, itd.) i koje su tačno njihove nadležnosti?
3. Ako postoji prikaz i za klijente, šta oni mogu vidjeti na aplikaciji?
4. Da li treba postojati neka vrsta statistike na aplikaciji, npr. koliki je profit donio određeni zaposlenik, koliko je "isplativ" koji posao, itd?
5. Da li administrator ima mogućnost da otpušta/prima zaposlene u kompaniju?
6. Da li aplikacija treba imati mogućnost mijenjanja jezika i koji su to jezici koje treba da ima?
7. Da li postoji maksimalan i/ili minimalan broj zaposlenika/klijenata?
8. Da li jedan klijent može imati više zahtjeva za kompaniju?
9. Da li jedan uposlenik može obrađivati više zahtjeva?
10. Treba li omogućiti pretragu zaposlenih po imenu, prezimenu i nekim drugim karakteristikama?

### Ostalo
1. Da li postoji nešto što posebno želite da naglasite što bi ova aplikacija trebala da nudi?

### Odgovori - Generalna pitanja o temi:
1. Svrha ove aplikacije je da olakšate jednoj softverskoj firmi komunikaciju i vođenje evidencije o klijentima. Sve potrebne informacije koje su vezane rad na klijentskim projektima će se nalaziti na jednom mjestu.
2. Postoji jedan admin koji dodaje klijente i sve potrebne informacije, evidentira moguće sastanke, dodjeljuje taskove uposlenicima i sl.
3. Aplikacija se kreira za jednu softversku kompaniju.
4. https://www.youtube.com/watch?v=8dgb_z0q3ds

### Odgovori - Pitanja o izgledu i funkcionalnostima aplikacije
1. Mogući korisnici aplikacije su admin, uposlenik i klijent. Svi imaju posebno određene funkcionalnosti koje mogu koristiti u aplikaciji. Prilikom registracije birate opciju da li ste uposlenik ili klijent. Admin je samo jedan i za njega nije potrebna registracija. On će dobiti samo svoje pristupne podatke.
2. Kompanija ne treba imati posebne odjele.
3. Klijenti trebaju vidjeti u kojoj fazi je njihov projekat, koji postotak projekta je završen, da li imaju sastanak sa kompanijom i mogu ostavljati određene poruke i komentare, te vidjeti odgovore na iste.
4. Statistika je poželjna. Možete u vidu dijagrama prikazati koji postotak projekta je završen i to tako za svaki projekat. Ako imate neke bolje ideje za statistiku, budite slobodni da ih dodate.
5. Ne, administrator je tu da dodaje klijente, da zakazuje sastanke i slično. Nema nikakve veze sa uposlenicima, osim da im eventualno dodijeli neki zadatak.
6. Da, engleski i bosanski jezik.
7. Ne.
8. Da, jedan klijent može imati više projekata sa kompanijom.
9. Da, jedan uposlenik može istovremeno raditi više zadataka.
10. Potrebno je omogućiti pretragu po klijentima ili projektima.  