# Domen
Web API aplikacija Liquor Store obrađuje temu prodaje alkoholnih pića, inspiracija je bio Beogradski Duty Free Shop.
Korisnik ima mogućnost da iz liste alkoholnih pića izabere koje želi i da ga poruči. Prilikom logovanja za svakog korisnika se kreira poseban JWT autorizacioni token. Admin ima pristup svim komandama za upravljanje tipovima pića, brendovima, količinama, samim pićima i korisnicima.
# Dizajn baze podataka
Baza podataka je kreirana code first pristupom, dizajn iste možete videti u nastavku

![Database design](https://user-images.githubusercontent.com/47404994/122638320-c7a45c80-d0f3-11eb-8554-3326db6ed2b8.PNG)# 

# Funkcionalnosti aplikacije
* Registracija korisnika
* Logovanje korisnika
* Prikaz pića
* Prikaz pojedinačnog pića
* Filtriranje pića po nazivu, ceni, brendu i tipu
* Prikaz, kreiranje, ažuriranje i brisanje pića, korisnika, tipova pića, brendova i zapremine
* Poručivanje pića
* Slanje maila korisniku prilikom registracije
* Logovanje korisničkih aktivnosti
* Paginacija je omogućena kod svih entiteta
* Validacija podataka prilikom kreiranja i ažuriranja