# Specifikacija softverskih zahtjeva: Varaždin Tour Manager
   
**Autor:** Bruno Miličević  
**Datum izrade:** 21. ožujka 2026.  
**Nositelji kolegija:** Izv. prof. dr. sc. Zlatko Stapić, Prof. dr. sc. Vjeran Strahonja  
**Mentor:** Lea Masnec, mag. inf.

---

# 1. Uvod

### 1.1 Svrha
U ovome dokumnetu se započinje kao pisanje o specifikacijama softevrskih zahtjeva za tvrtku koja radi u turističkom sektoru u Varaždinu, točnije Varaždin Tour Manager-u. Na početku stoji upravitelj agencije koji više ne želi ručno obavljati zadatke koje računalo, odnosno softver može napraviti bolje. Umjesto toga, fokus je prebačen na alate koji sprječavaju pogreške i olakšavaju svakodnevnicu u radu. Svaki dio dokumenta nosi informacije koje programeri, odnosno razvojni tim mora razumjeti prije nego što krenu s radom. Cilj nije ostvariti nekakvu revoluciju ili nekakvo inovativno rješenje, već jasno reći što treba napraviti. Tehnički opisi služe kao most između zahtjeva naručitelja i razvojnog tima koji će jednog dana pokretati posao. Definiranje zahtjeva je najkritičniji dio jer šumovi u komunikaciji često započinju lošim formulama u dokumentima.
Ova specifikacija ima ključnu ulogu za razvojni tim, posebno za programe i inženjere, budući da postavlja jasne granice unutar kojih se odvija razvoj. Dokument je uređen tako da ga može pratiti i netehnička osoba, odnosno naručitelj u ovome kontekstu, dopuštajući joj vlastitu procjenu: slaže li se planirani rezultat s poslovnim uvjetima i ograničenjima koji postoje u danoj organizaciji. Dokument postaje polazna točka za timove koji provjeravaju kvalitetetu. Oni po njemu grade testne scenarije kako bi utvrdili poklapaju li se napravljeni dijelovi s prvobitnim smjernicama. 

Svrha ovog dokumenta je specifikacija softverskih zahtjeva za poduzeće Varaždin Tour Manager. Dokument definira funkcionalnosti sustava kako bi tehnički tim, odnosno tim programera i inženjera mogao bolje pristupiti dizajnu i implementaciji, a naručitelj provjeriti usklađenost njegovim s poslovnim potrebama i mogućnostima. Iako bi tehnički tim trebao bolje razumjeti sami dokument, njegova glavna funkcija je stavranje povezanosti između njih i naručitelja, stoga bi i naručitelj trebao donekle razumjeti sastav dokumenta te njegovo značenje.

### 1.2 Opseg
Sustav je desktop aplikacija namijenjena turističkoj agenciji u Varaždinu (Varaždin Tour Manager) za digitalizaciju i pomoć u upravljanju turama i rezervacijama. Rješenje zamjenjuje ručne tablice i sprječava logističke pogreške (npr. dvostruke rezervacije). Sustav će služiti zaposlenicima agencije, a neće uključivati javno web sučelje za klijente.

### 1.3 Definicije, akronimi i skraćenice
* **SRS**: Specifikacija softverskih zahtjeva (*Software Requirements Specification*).
* **Tura**: Pojedinačna usluga agencije s fiksnim terminom i kapacitetom.
* **Overbooking**: Prekoračenje maksimalnog broja dopuštenih mjesta po turi.

### 1.4 Reference
* Korisnički zahtjevi za Softver za upravljanje turističkim turama u okolici Varaždina (PDF).
* Smjernice za pisanje zahtjeva 2.2 (INCOSE standardi).

### 1.5 Struktura dokumenta
Dokument sadrži uvodni dio, opći opis arhitekture, detaljnu tablicu zahtjeva s prioritetima (1-3), nefunkcionalne zahtjeve te vizualne skice zaslona (wireframes).

---

# 2. Opći opis

### 2.1 Perspektiva proizvoda
Varaždin Tour Manager je samostalno softversko rješenje koje se izvodi na Windows platformi unutar lokalne mreže agencije.

### 2.2 Funkcije proizvoda
Glavne funkcije sustava su:
* Administracija kataloga tura i termina.
* Evidencija rezervacija klijenata uz automatsku provjeru kapaciteta.
* Financijsko i statističko izvještavanje o poslovanju.

### 2.3 Karakteristike korisnika
* **Organizatori tura**: Napredni korisnici koji upravljaju bazom izleta i financijama.
* **Agenti**: Operativni zaposlenici fokusirani na brzi unos rezervacija i rad s klijentima.

---

# 3. Funkcionalni zahtjevi

U tablici su navedeni zahtjevi koji strogo prate smjernice atomarnosti i mjerljivosti. Prioriteti su označeni brojevima: **1 (Najviši)**, **2 (Srednji)**, **3 (Nizak)**.

| ID | Zahtjev (Sustav će omogućiti...) | Obrazloženje | Prioritet |
| :--- | :--- | :--- | :---: |
| **F01** | **Unos nove ture** s nazivom, datumom, cijenom i maksimalnim kapacitetom. | Osnovni preduvjet za rad agencije. | 1 |
| **F02** | **Prikaz popisa tura** s trenutnim brojem slobodnih mjesta u realnom vremenu. | Sprječava pogreške pri prodaji. | 1 |
| **F03** | **Unos rezervacije** unosom imena klijenta, kontakta i broja osoba. | Glavna operativna funkcija. | 1 |
| **F04** | **Blokiranje rezervacije** ako broj osoba premašuje preostali kapacitet ture. | Eliminira "overbooking". | 1 |
| **F05** | **Izmjenu podataka** o postojećim turama (cijena, termin, opis). | Prilagodba promjenama na tržištu. | 2 |
| **F06** | **Izradu izvještaja o prihodima** za odabrano vremensko razdoblje. | Financijsko praćenje poslovanja. | 2 |
| **F07** | **Prikaz prihoda** po svakoj pojedinačnoj turi zasebno. | Analiza profitabilnosti izleta. | 2 |
| **F08** | **Statistički prikaz popunjenosti** svih tura u tekućem mjesecu. | Planiranje kapaciteta za budućnost. | 3 |

---

# 4. Nefunkcionalni zahtjevi

### 4.1 Izgled i sučelje
* **Zahtjev:** Sučelje mora biti prilagođeno brzom unosu podataka (podrška za tipkovničke prečace i tabulator).

### 4.2 Sigurnost i privatnost
* **Zahtjev:** Sustav mora podržavati različite razine pristupa; agenti ne smiju vidjeti ukupne prihode agencije.

### 4.3 Okruženje i izvođenje
* **Zahtjev:** Aplikacija se mora izvoditi stabilno na Windows 10/11 okruženju s minimalno 4GB RAM-a.

---

# 5. Skice zaslona

U skladu s uputama, skice (wireframe) prikazuju ključne interakcije korisnika s aplikacijom.

1. **Skica 5.1: Glavni prozor** - Prikaz liste tura i statusa slobodnih mjesta (Referenca na F02).
2. **Skica 5.2: Dijalog za rezervaciju** - Sučelje za unos podataka klijenta s validacijom (Referenca na F03 i F04).
3. **Skica 5.3: Izvještaji** - Grafički i tablični prikaz prihoda i statistike (Referenca na F06 i F08).

*(Napomena: Ovdje učitaj svoje slike koristeći: `![Opis](link_na_sliku)`)*