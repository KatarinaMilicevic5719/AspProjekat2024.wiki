![Untitled](https://github.com/user-attachments/assets/92360d3d-15c1-4eee-9709-1a33a8519bd0)
Ovo je jedan od nacina izgleda baze podataka za jednu blog drustvenu mrezu.

-Korisnik: Ovde je korisnik definisan prema use case (slucajevi_koriscenja) ima mogucnost da radi odredjene stvari na sajtu. Sve njegove mogucnosti su se nalaze u tabeli UserUseCases.

-Post: Post je vezan za iskljucivo jednog korisnika koji je kreator. Post mora da sadrzi Naslov, kontext i kategoriju, ali ne i sliku. Post moze biti komentarisan i lajkovan.

-Messages: Korisnici mogu da razmenjuju poruke izmedju svojih prijatelja

-UserFriends: Korisnici medjusobno mogu da salju zahteve za pracenje prijatelja

U ovoj aplikaciji se takodje i cuvaju odredjene aktivnosti korisnika, kao sto su:

Pracenje svih aktivnosti korisnika na sajtu - UserUseCaseLog tabela
Svaka greska koja se desi u aplikaciji bice uocena i upisana u bazu podataka - ErrorLog tabela
Sve tabele su napravljene kroz Code First pristup, tako da imamo svaku migrafiju i konfiguraciju za svaku tabelu u kodu.
