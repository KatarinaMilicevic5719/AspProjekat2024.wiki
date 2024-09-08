# Autorizacija i autentifikacija
Sam proces logovanja u ovoj aplikaciji je omogucen preko kreiranja JWT Tokena, koji ima svoj vremenski interval od 30min. Kod registracije korisnika, korisnik unosi svoje podatke koji se validiraju. Kada se korisnik registruje dobice email i potvrdi da je se uspesno registrovao.
# Dohvatanje podataka i paginacija
Dohvatanje podataka u aplikaciji se odvija preko paginacije, odnosno sa default prikazom ako nije drugacije zahtevano. Mozemo takodje i da za svako dohvatanje prosledimo odredjene parametre kao sto su za post(ime kreatora,naslov) i automatski ce aplikacija da vrati postove i jos na to da odradi paginaciju u skladu sa dobrom praksom. Razlikiju se pretrage za odredjene tabele.
# CRUD za sve tabele
Za svaku tabelu u bazi podataka mozemo da vrsimo punu manipulaciju sa podacima u vidu dodavanje, brisanje i menjanje zapisa.
# Globalni middleware
Aplikacija ima globalni midleware koji prati kada se desi neka greska aplikacija ce znati to da prepozna i na osnovu toga vratiti ispravan statusni kod uz naravno opis i razlog zbog cega je se problem desio.
# Logovanje aktivnosti u bazu podataka
Svaka aktivnost koja se desi u aplikaciji se prati. Kad su u pitanju aktivnosti koje korisnici rade imamo mogucnost i da pretrazi te logove po datumu(od,do) po korisniku, i po slucaju koriscenja koje je korisnik odradio. Takodje se loguju greske i u tabelu ErrorLog kako bi imali podatke o problemima i greskama koje se u nasem sistemu pojave.
#UseCase
Administrator ove aplikacije moze da dodaje i brise odredjene use-casove(prava pristupa na odredjene funkcionalnosti) za korisnike i tako moze da korisniku zabrani i omoguci da moze da izvrsava odredjene funkcionalnosti.
# Upload slike i slanje email-a
Pored upload slike koji je omogucen kod dodavanja posta takodje omogucen je pored za sad slanja email-a pri registracija, u buducnosti lako moze da se implementira slanje email-a i za ostale aktivnosti.