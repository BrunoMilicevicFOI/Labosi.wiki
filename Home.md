# Specifikacija softverskih zahtjeva za Varaždin Tour Manager

**Kolegij:** Programsko inženjerstvo  
**Akademska godina:** 2025./2026.  
**Autor:** [Tvoje Ime i Prezime]  
**Datum:** [Današnji datum]

---

# 1. Uvod

### 1.1 Svrha
[cite_start]Svrha ovog dokumenta je detaljna specifikacija softverskih zahtjeva (SRS) za razvoj desktop aplikacije namijenjene turističkoj agenciji u Varaždinu[cite: 34, 43]. [cite_start]Dokument je namijenjen razvojnom timu za implementaciju te naručitelju radi potvrde funkcionalnosti[cite: 43].

### 1.2 Opseg
[cite_start]Softversko rješenje **"Varaždin Tour Manager"** bavi se digitalizacijom evidencije tura i rezervacija[cite: 9, 46]. [cite_start]Sustav zamjenjuje ručno vođenje evidencije kako bi se spriječile dvostruke rezervacije i prekoračenje kapaciteta[cite: 7, 47]. [cite_start]Glavna dobrobit je bolji pregled poslovanja i prihoda agencije[cite: 8, 48].

### 1.3 Definicije, akronimi i skraćenice
* [cite_start]**SRS**: Specifikacija softverskih zahtjeva[cite: 50].
* [cite_start]**Tura**: Pojedinačni turistički izlet (npr. Trakošćan, Špancirfest tura)[cite: 5, 50].
* [cite_start]**Kapacitet**: Maksimalan broj sudionika po turi[cite: 12, 50].

### 1.4 Reference
* [cite_start]Korisnički zahtjevi za Softver za upravljanje turističkim turama u okolici Varaždina (PDF)[cite: 52].
* [cite_start]Specifikacija softverskih zahtjeva - Predložak (DOCX)[cite: 52].

### 1.5 Struktura dokumenta
[cite_start]Dokument sadrži uvod, opći opis sustava, detaljne funkcionalne i nefunkcionalne zahtjeve te vizualne skice zaslona[cite: 54].

---

# 2. Opći opis

### 2.1 Perspektiva proizvoda
[cite_start]Aplikacija je samostalno desktop rješenje namijenjeno radu na računalima u uredu agencije[cite: 10, 58]. [cite_start]Sustav je neovisan i služi za svakodnevni rad zaposlenika[cite: 58].

### 2.2 Funkcije proizvoda
[cite_start]Glavne funkcije uključuju[cite: 63, 64]:
* [cite_start]**Evidencija tura**: Unos, izmjena i brisanje turističkih izleta[cite: 11, 13].
* [cite_start]**Upravljanje rezervacijama**: Unos klijenata i kontrola slobodnih mjesta[cite: 14, 15].
* [cite_start]**Izvještavanje**: Pregled prihoda i statistika popunjenosti[cite: 18, 29].

### 2.3 Karakteristike korisnika
[cite_start]Korisnici su zaposlenici agencije podijeljeni u dvije uloge[cite: 19, 68]:
1. [cite_start]**Organizatori tura**: Upravljaju ponudom i planiranjem[cite: 20, 69].
2. [cite_start]**Agenti za prodaju**: Fokusirani na klijente i rezervacije[cite: 20, 70].

### 2.4 Ograničenja
[cite_start]Sustav mora raditi na uredskim računalima i osigurati privatnost podataka klijenata u skladu s propisima[cite: 22, 73].

---

# 3. FUNKCIONALNI ZAHTJEVI

| Identifikator | Zahtjev | Obrazloženje | Prioritet |
| :--- | :--- | :--- | :---: |
| **F01** | Sustav će omogućiti **unos nove ture** (naziv, datum, cijena, kapacitet). | [cite_start]Potrebno za kreiranje ponude izleta[cite: 12]. | 1 |
| **F02** | Sustav će omogućiti **izmjenu podataka** o postojećim turama. | [cite_start]Ažuriranje informacija o izletima[cite: 13]. | 2 |
| **F03** | Sustav će omogućiti **brisanje tura** iz ponude. | [cite_start]Uklanjanje neaktivnih izleta[cite: 13]. | 3 |
| **F04** | Sustav će omogućiti **prikaz popisa tura** i slobodnih mjesta. | [cite_start]Pregled dostupnosti u realnom vremenu[cite: 16]. | 1 |
| **F05** | Sustav će omogućiti **unos rezervacije** s podacima o klijentu. | [cite_start]Osnovna prodajna funkcionalnost[cite: 14]. | 1 |
| **F06** | Sustav će omogućiti **izradu izvještaja o ukupnim prihodima**. | [cite_start]Praćenje financijskog poslovanja[cite: 18]. | 2 |
| **F07** | Sustav će omogućiti **prikaz statistike popunjenosti tura**. | [cite_start]Analiza uspješnosti sezone[cite: 8]. | 3 |
| **F08** | Sustav će omogućiti **prikaz prihoda po pojedinačnoj turi**. | [cite_start]Identifikacija profitabilnih tura[cite: 18]. | 2 |

---

# 4. NEFUNKCIONALNI ZAHTJEVI

### 4.1 Izgled softvera
* [cite_start]**Zahtjev:** Korisničko sučelje mora biti pregledno i optimizirano za brz unos podataka na desktopu[cite: 32, 97].

### 4.2 Sigurnost i privatnost
* [cite_start]**Zahtjev:** Sustav mora podržavati različite razine pristupa ovisno o ulozi zaposlenika (npr. administrator vs. agent)[cite: 21, 110].

---

# 5. SKICE ZASLONA

[cite_start]*(Ovdje umetni svoje slike skica/wireframe-a koristeći GitHub sintaksu: `![Opis slike](link_na_sliku)`)*[cite: 115, 118].