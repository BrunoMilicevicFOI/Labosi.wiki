# Specifikacija softverskih zahtjeva: Varaždin Tour Manager

**Kolegij:** Programsko inženjerstvo  
**Autor:** [Tvoje Ime i Prezime]  
**Akademska godina:** 2025./2026.  
**Datum:** 21. ožujka 2026.

---

# 1. Uvod

### 1.1 Svrha
Ovaj dokument definira specifikaciju softverskih zahtjeva (SRS) za sustav "Varaždin Tour Manager". Namijenjen je razvojnom timu za potrebe dizajna i implementacije te naručitelju (turističkoj agenciji) kao osnova za verifikaciju isporučenog rješenja.

### 1.2 Opseg
Sustav je desktop aplikacija namijenjena digitalizaciji upravljanja turističkim turama u okolici Varaždina. Rješenje eliminira probleme ručnog vođenja evidencije, sprječava prekoračenje kapaciteta i omogućuje analitičko praćenje prihoda. Sustav nije namijenjen krajnjim klijentima (web booking), već isključivo zaposlenicima agencije za interni rad.

### 1.3 Definicije, akronimi i skraćenice
* **SRS**: Specifikacija softverskih zahtjeva.
* **Tura**: Definirani turistički izlet s pripadajućim terminom i cijenom.
* **Kapacitet**: Maksimalno dopušten broj sudionika po turi.
* **Overbooking**: Situacija u kojoj broj rezervacija premašuje kapacitet (sustav ovo mora spriječiti).

### 1.4 Reference
* Korisnički zahtjevi za Softver za upravljanje turističkim turama (Projektni zadatak).
* INCOSE smjernice za pisanje zahtjeva.

### 1.5 Struktura dokumenta
Dokument prati standardnu strukturu: uvodni kontekst, opći opis arhitekture i korisnika, detaljna tablica funkcionalnih zahtjeva sa skicama, nefunkcionalni parametri te finalni wireframe prikazi.

---

# 2. Opći opis

### 2.1 Perspektiva proizvoda
Varaždin Tour Manager je samostalna desktop aplikacija. Sustav će se izvoditi na Windows operacijskom sustavu i komunicirati s lokalnom bazom podataka radi osiguranja brzine odziva u realnom vremenu.

### 2.2 Funkcije proizvoda
Glavne funkcionalne cjeline su:
1. **Administracija tura**: Definiranje kataloga i resursa.
2. **Operativno upravljanje**: Unos i validacija rezervacija.
3. **Analitika**: Generiranje financijskih izvještaja i statistika popunjenosti.

### 2.3 Karakteristike korisnika
* **Administratori (Organizatori)**: Upravljaju cijelim sustavom i vide financijske izvještaje.
* **Agenti**: Korisnici s ograničenim pravima, fokusirani na rad s klijentima i unos rezervacija.

---

# 3. Funkcionalni zahtjevi

U skladu sa smjernicama, zahtjevi su atomarni i koriste imperativni oblik "Sustav će omogućiti".

| ID | Zahtjev | Obrazloženje | Prioritet |
| :--- | :--- | :--- | :---: |
| **F01** | Sustav će omogućiti **unos nove ture** s nazivom, datumom, cijenom i kapacitetom. | Omogućuje kreiranje osnovne ponude. | Visok |
| **F02** | Sustav će omogućiti **izmjenu podataka** o terminima i cijenama aktivnih tura. | Osigurava ažurnost podataka u realnom vremenu. | Srednji |
| **F03** | Sustav će omogućiti **brisanje tura** koje nisu imale realizirane rezervacije. | Čišćenje baze od nepotrebnih podataka. | Nizak |
| **F04** | Sustav će omogućiti **prikaz liste slobodnih mjesta** za svaku turu. | Ključno za brzu informaciju agentu tijekom prodaje. | Visok |
| **F05** | Sustav će omogućiti **unos podataka o klijentu** i broju osoba pri rezervaciji. | Omogućuje evidenciju prodaje. | Visok |
| **F06** | Sustav će **onemogućiti unos rezervacije** ako bi ona premašila zadani kapacitet. | Sprječava logističke pogreške (overbooking). | Visok |
| **F07** | Sustav će omogućiti **generiranje izvještaja o prihodima** po razdobljima. | Omogućuje praćenje profitabilnosti agencije. | Srednji |
| **F08** | Sustav će omogućiti **prikaz postotka popunjenosti** po pojedinim turama. | Pomaže u strateškom planiranju budućih tura. | Srednji |

### 3.1 Skice zaslona uz zahtjeve
*(Upute s Moodle-a nalažu da skice budu i ovdje. Ispod svake skice ukratko opiši na koji se zahtjev odnosi.)*

![Skica_Glavni_Ekran](link_na_sliku_1)
*Slika 1. Prikaz slobodnih mjesta i lista tura (Povezano s F04)*

---

# 4. Nefunkcionalni zahtjevi

### 4.1 Izgled i upotrebljivost
* **Zahtjev:** Sučelje mora biti optimizirano za visoku frekvenciju unosa podataka (korištenje tabulatora za prebacivanje polja).

### 4.2 Sigurnost i razine pristupa
* **Zahtjev:** Sustav će zahtijevati prijavu korisničkim imenom i lozinkom. Funkcije izvještaja (F07) vidljive su samo razini "Organizator".

### 4.3 Izvođenje i okruženje
* **Zahtjev:** Aplikacija se mora izvoditi na Windows 10/11 operacijskim sustavima bez potrebe za stalnom internetskom vezom (lokalna baza).

---

# 5. Skice zaslona (Wireframe)

U ovom poglavlju prikazani su detaljni nacrti sučelja prema smjernicama za wireframe.

1. **Glavna nadzorna ploča**: Pregled svih tura u tekućem mjesecu.
2. **Dijaloški okvir za rezervaciju**: Forma s validacijom polja (ime, broj telefona, broj mjesta).
3. **Modul za statistiku**: Grafički prikaz popunjenosti najtraženijih tura (npr. Trakošćan, Špancirfest).

*(Umetni ovdje finalne wireframe slike koje si pripremio.)*