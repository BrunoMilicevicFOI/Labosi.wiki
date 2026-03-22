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
"Varaždin Tour Manager" (VTM) je specijalizirano softversko rješenje za upravljanje turističkim kapacitetima i rezervacijama koje obuhvaća sve ključne aspekte operativnog poslovanja agencije u Varaždinu. Sustav zaposlenicima omogućuje potpunu kontrolu nad katalogom izleta, od barokne jezgre grada do izleta u okolicu poput Trakošćana. Svaki dan sve više poslova ovisi o preciznosti unosa podataka – zbog toga desktop aplikacija postaje oslonac umjesto papirnatih bilježnica. Umjesto previđanja termina, sada sustav u stvarnom vremenu prikazuje dostupnost. Greške nastale prepisivanjem izbjegavaju se automatskim sinkronizacijama među korisnicima. Kada netko zauzme mjesto, drugi odmah vide ažuriranje. Bez preklapanja dogovora, bez nesporazuma oko rasporeda. Takav pristup sprječava situacije kada je prostor ili usluga dodatno rezervirana. Prethodni način vođenja evidencije rukom naprosto ne može držati korak.

Kada sustav otkrije da nova prijava prelazi dopušteni kapacitet, automatski obaviještava službenika. Unutar platforme za upravljanje turama, korisnici mogu postaviti točne uvjete putovanja – kao što su vrijeme polaska, trošak po osobi, duljina programa ili najveći broj sudionika. Na temelju tih podataka kasnije se stvaraju pregledi koji pokazuju koliko je svaki događaj iskorišten i koliki je prihod ostvaren.

Pomoćnik za organizaciju posjeta Varaždina može se koristiti samo unutar ureda, na službenim uređajima. Pristup imaju jedino djelatnici turističke agencije. Alat nudi mogućnost brzeg planiranja tijekom radnog vremena. Funkcionalnosti uključuju ažuriranje rasporeda u stvarnom vremenu. Sustav podržava praćenje promjena koje donose vođe skupina. Na raspolaganju je cijeli dan, ali izvan radnog okruženja ne radi.

**"Varaždin Tour Manager" bit će dostupan isključivo zaposlenicima agencije putem uredskih računala i omogućit će:**

1. Pretragu i pregled aktivnih turističkih tura u ponudi.

2. Brzi unos rezervacija klijenata uz automatsku provjeru slobodnih kapaciteta.

3. Generiranje financijskih izvještaja i statistika prihoda po razdobljima.

**Administratorima sustava bit će omogućen pristup za:**

1. Definiranje novih turističkih programa i ažuriranje kataloga.

2. Upravljanje cjenicima i maksimalnim limitima sudionika.

3. Nadzor nad ulogama zaposlenika i dozvolama unutar sustava.

**Ono što softver NEĆE omogućiti:**

1. Sustav neće sadržavati javno web sučelje niti mogućnost da krajnji klijenti (turisti) sami rade online rezervacije.

2. Softver neće vršiti funkciju sustava za naplatu karticama.

3. Sustav neće automatski slati marketinške materijale klijentima.

### 1.3 Definicije, akronimi i skraćenice
* **SRS**: Specifikacija softverskih zahtjeva (*Software Requirements Specification*).
* **Varaždin Tour Manager (VTM)**: – naziv softverskog rješenja.
* **Tura**: Pojedinačna usluga agencije s fiksnim terminom i kapacitetom.
* **Prebukiranost**: Prekoračenje maksimalnog broja dopuštenih mjesta po turi.
* **Kapacitet**: Unaprijed definiran maksimalan broj sudionika koji se mogu prijaviti na pojedinu turu.
* **Financijski izvještaj**: Dokument koji sustav generira na temelju podataka iz baze, a prikazuje financijske rezultate za neko vremensko razdoblje.
* **Katalog tura**: Evidencija svih ponuđenih turističkih programa.

### 1.4 Reference
* Dodati linkove na figmu, i ostale kao u primjeru - **podsjetik**

### 1.5 Struktura dokumenta
Dokument obuhvaća niz međusobno povezanih dijelova, pri čemu svaki slijedi logičan korak prema detaljnijem razumijevanju rješenja. Početak postavlja osnove te ovdje nalazimo jasnu svrhu, granice projekta te objašnjene pojmove koji će se kasnije upotrebljavati u nastavku.

U drugom poglavlju dana je osnovna prezentacija softverskog alata, s naglaskom na radno okruženje. Tu se ističe tko sve najčešće koristi sustav (npr. koordinatori izleta i zaposlenici odgovorni za prodaju). Pritom dolazi do izražaja koliko performanse računala u uredu mogu ograničiti funkcioniranje aplikacije. Bez redovnog pristupa bazi, sinkronizacija bi bila nestabilna što direktno remeti svaku rutinsku aktivnost unutar tvrtke.

U trećem dijelu pobliže se opisuju funkcionalni zahtjevi koje sustav mora zadovoljiti. Na ovom mjestu također nalazimo način na koji će se testirati točnost pojedinih elemenata nakon što budu dodani u sistem. Prioriteti izrade određeni su prema važnosti, primjerice modul za vođenje dostupnih kapaciteta dobiva prednost pri razvoju.

U četvrtoj cjelini definirani su nefunkcionalni zahtjevi koji postavljaju standarde kvalitete za VTM sustav. Fokus je stavljen na intuitivnost, odnosno jednostavnosti korisničkog sučelja, brzinu obrade podataka pri unosu rezervacija te sigurnosne aspekte zaštite informacija. 

Završna, peta cjelina, vizualno nadopunjuje specifikaciju kroz skice zaslona koje služe kao grafički predložak za budući dizajn, ilustrirajući ključne točke interakcije između zaposlenika i aplikacije.

---

# 2. Opći opis

### 2.1 Perspektiva proizvoda
Razvoj desktop aplikacije Varaždin Tour Manager (VTM) započinje kako bi zadovoljila potrebe male turističke agencije u Varaždinu, prvenstveno kroz prijenos papirnate dokumentacije u digitalni oblik. Umjesto da osoblje ovisi o fizičkim bilješkama ili jednostavnim tablicama, program nudi jedinstven prostor gdje se ažuriranje tura vrši trenutačno. Zbog toga suradnici lakše vide koje ponude tura imaju mjesta, bez neprestanog slanja poruka među sobom. Komunikacijsko se opterećenje između voditelja i radnika ovim softverskim rješenjem smanjuje, jer je sve vidljivo unutar sučelja. Učestale greške poput dviju rezervacija za isto mjesto se dugoročno uklanjaju.
Na stolnim računalima ga koriste suradnici u ulozi rezervacija i vođenja financijskih izvještaja. Upravljanje popisom ruta postaje jednostavnije zbog jednostavnog grafičkog sučelja. Stvaranje novih prijava omogućeno je intuitivnim tokom akcija.

**VTM će se oslanjati na sljedeće vanjske komponente:**

1. Računalo u uredu same agencije te operacijski sustav na njemu.
2. Baza podataka upravlja lokalnim spremanjem informacija o putovanjima te korisnicima. Pohrana se odvija izvan mreže, što smanjuje rizik od vanjskog pristupa. Podaci ostaju dostupni čak i bez internetske veze. Sustav omogućuje brzu pretragu i ažuriranje zapisa tijekom korištenja.

### 2.2 Funkcije proizvoda

**Pregled kataloga turističkih tura** - zaposlenici imaju pristup potpunom izboru tura koje nudi agencija, uz jasno definirane pojedinosti za svaku destinaciju. U katalogu su nevedeni i sadržaj puta, datum kreiranja, koliko traje te trošak po turistu.

**Upravljanje rezervacijama klijenata** - kada se pojavi nova rezervacija, sustav prima informacije o putnicima te ih automatski pridružuje odabranoj ponudi. Umjesto ručnog traženja, djelatnici mogu pregledati prethodne narudžbe što ubrzava suradnju s klijentima. Na taj način svaki upis ostaje povezan s konkretnom turističkom ponudom.

**Provjera i kontrola kapaciteta** - kada netko doda novu rezervaciju, program odmah pregleda koliko mjesta još ostaje. Ako želi zauzeti više nego što je dopušteno, sustav reagira te obavještava o tome. Takav pristup isključuje mogućnost da bude previše gostiju na istoj ruti.

**Izrada izvještaja o poslovanju** - prikupljanje informacija o popunjenosti kapaciteta na pojedinoj ruti provodi sustav automatski te se time prihodi koje agencija ostvari bilježe redovito. Na temelju tih zapisa stvaraju se pregledi aktivnosti. U njima je vidljiva dinamika tržišta, odnosno ponude i potražnje kroz razdoblje. Periodičnost izvještavanja osigurava kontinuiran pristup podacima.

### 2.3 Karakteristike korisnika

Softver Varaždin Tour Manager (VTM) isključivo je namjenjen za zaposlenike agencije koji su podijeljeni u dvije primarne uloge prema njihovim svakodnevnim zadacima te razinama odgovornosti navedenim u zahtjevu naručitelja.

**Zaposlenici za organizaciju i planiranje** - traže stabilnu desktop aplikaciju unutar koje mogu samostalno dodavati nove aranžmane. Izmjene trenutnih programa provode bez poteškoća, a one ture koje više nisu aktivne jednostavno brišu iz prodajne ponude. Cilj im je pratiti zaradu po pojedinoj turističkoj ponudi te također redovito provjeravaju podatke o prihodima u nekome vremenskom razdoblju da bi ocijenili performanse cjelokupnog tima.

**Zaposlenici za komunikaciju i rezervacije** - određeni zaposlenici izvode poslove koji uključuju direktan kontakt s gostima, istovremeno unoseći informacije u program. Različite osobe među njima imaju nejednaku razinu iskustva s tehnologijom zbog čega mora postojati alat koji podržava lakši tijek posla i manje grešaka. Upravo oni vode evidenciju o dogovorenim dolascima, upisuju osnovne podatke gostiju kao što su imena i broj sudionika. Kada obavljaju svoj posao, najčešće koriste funkciju koja pokazuje koliko ima slobodnih mjesta te time sprječavaju prepopunjavanje. Zbog intenzivnog ritma rada, posebno u vrhuncima turističke godine, važno je da sve bude jasno i pouzdano, inače se pojavljuju situacije poput duplih zabilježenih termina.

### 2.4 Ograničenja

**Hardverska i mrežna ograničenja** - izvedba programa ovisi o dostupnoj opremi te se program pokreće isključivo na stolnim računalima koja se već koriste u uredskom prostoru. Unatoč tome, važno je da sustav pouzdano funkcionira kroz internu mrežu, jer svaki djelatnik treba imati omogućen trenutni pristup informacijama o rezerviranim i otvorenim terminima.

**Zakonska ograničenja i zaštita podataka** - svaki dio razvoja sustava mora poštovati propise iz GDPR-a. Samo određeni djelatnici imaju dopuštenje do takvih informacija. Naime, sigurnosni mehanizmi sprječavaju neovlašteni pristup te se podaci čuvaju na način koji osigurava privatnost korisnika.

**Operativna i funkcionalna ograničenja** - aplikacija je strogo namijenjena internoj upotrebi i ne nudi javno sučelje za klijente niti mogućnost online naplate. Sustav postavlja fiksno ograničenje na unos rezervacija koje bi dovele do prekoračenja maksimalnog broja sudionika definiranog za svaku pojedinu turu.

**Sigurnosna ograničenja pristupa** - umjesto jedinstvenog ulaza, zaposlenici, odnosno korisnici sustava dobivaju uloge koje određuju što mogu mijenjati. Osobe zadužene za organizaciju i planiranje ne dijele iste mogućnosti kao one koji su zaduženi za komunikaciju i rezervacije.

### 2.5 Pretpostavke i ovisnosti

**Pretpostavke:**

* **Točnost unosa podataka** – pretpostavlja se da će zaposlenici agencije redovno i ispravno ažurirati katalog dostupnih i popunjenih tura, uključujući termine i maksimalne kapacitete. Sustav se oslanja na ove podatke kako bi ispravno spriječio prekoračenje mjesta.

* **Tehnička obučenost osoblja** – podrazumijeva se da će svi zaposlenici proći osnovnu obuku za rad u desktop aplikaciji kako bi se osiguralo ispravno evidentiranje podataka o klijentima, rutama te rezervacijama.

* **Stabilnost uredske infrastrukture** – pretpostavlja se da su računala u uredu agencije hardverski adekvatna za pokretanje aplikacije te da će lokalna mreža biti stabilna radi usklađivanja podataka između različitih radnih mjesta.

**Ovisnosi:**

* **Usklađenost s pravnom regulativom** – budući da se obrađuju podaci o klijentima, rad sustava ovisi o usklađenosti s trenutnim zakonima o zaštiti osobnih podataka (GDPR).

* **Konzistentnost podataka** - ispravno funkcioniranje zaštite od dvostrukih rezervacija izravno ovisi o tome da se svaka rezervacija unese u sustav odmah po primitku.


### 2.6 Ostalo

Daljnja specifikacija spomenutih aspekata nije potrebna.

---

# 3. Funkcionalni zahtjevi

U tablici su navedeni zahtjevi koji strogo prate smjernice atomarnosti i mjerljivosti. Prioriteti su označeni brojevima od 1 do 3.

LOGIN

### F01 Pregled kataloga tura
| Identifikator | FZ01 |
| :--- | :--- |
| **Zahtjev** | **Desktop aplikacija mora omogućiti prikazivanje tablice svih trenutno dostupnih tura.** |
| **Obrazloženje** | Pregled kataloga ključan je za brz rad pri informiranju gostiju o ponudi trenutnih ruta te ovakav prikaz omogućuje zaposlenicima agencije da vide sve ključne parametre izleta bez potrebe za ručnim evidencijama. |
| **Način provjere** | testiranje validacijom popisa tura iz baze podataka u kojoj su zapisane ture. Testiranje uključuje provjeru učitavaju li se ispravno svi nazivi, trajanja te cijene testnih tura te provjera kapaciteta te njegova popunjenost. |
| **Prioritet** | 1 |
| **Izvor** | Korisnički zahtjevi za Softver za upravljanje turističkim turama u okolici Varaždina |
| **Porijeklo** | Tim (projektant) |

---

### FZ02 Unos nove turističke ture
| Identifikator | FZ02 |
| :--- | :--- |
| **Zahtjev** | **Sustav mora omogućiti zaposleniku za organizaciju i planiranje unos nove turističke ture.** |
| **Obrazloženje** | Dio posla turističke agencije je redovito dodavanje te ažuriranje ruta što uključuje sezonske izlete poput Špancirfesta ili posjeta Trakošćanu uz mnoge druge. Desktop aplikacija mora podržavati unos specifičnih detalja kao što su maksimalan broj sudionika rute te cijena po osobi kako bi se izbjegle organizacijske nejasnoće u poslovanju te kako bi se na kraju dobio financijski izvještaj za navedenu turu. |
| **Način provjere** | Unos nove ture putem administrativnog sučelja te provjera njezina pojavljenja u ažuriranoj bazi podataka. Potrebno je provjeriti da sustav ispravno sprema sve podatke u bazu bez gubitka podataka. |
| **Prioritet** | 1 |
| **Izvor** | Korisnički zahtjevi za Softver za upravljanje turističkim turama u okolici Varaždina |
| **Porijeklo** | Tim (projektant) |

---

### FZ03 Ažuriranje i brisanje tura
| Identifikator | FZ03 |
| :--- | :--- |
| **Zahtjev** | **Sustav mora omogućiti izmjenu podataka postojećih tura ili njihovo uklanjanje.** |
| **Obrazloženje** | Podaci poput cijena, trajanja ili termina održavanja tura podložni su čestim promjenama zbog vanjskih faktora. Mogućnost brisanja osigurava da se zastarjeli izleti koji više nisu u ponudi agencije ne prikazuju agentima tijekom svakodnevnog rada s klijentima. |
| **Način provjere** | Izmjena cijene postojeće testne ture i potvrda da je promjena odmah vidljiva u katalogu. Također je potrebno provjeriti briše li se tura trajno iz vidljivog popisa nakon odabira opcije za uklanjanje iz ponude. |
| **Prioritet** | 2 |
| **Izvor** | Korisnički zahtjevi (str. 2) |
| **Porijeklo** | Tim (projektant) |

---

### FZ04 Evidencija rezervacije klijenta
| Identifikator | FZ04 |
| :--- | :--- |
| **Zahtjev** | **Sustav mora omogućiti unos rezervacije uz povezivanje klijenta s odabranom turom.** |
| **Obrazloženje** | Digitalizacija procesa rezervacije rješava problem nepreglednog ručnog praćenja prijava u agenciji. Ovom funkcijom agenti izravno vežu kontakt podatke klijenta s brojem rezerviranih mjesta, što značajno olakšava kasniju komunikaciju i evidenciju. |
| **Način provjere** | Unos nove rezervacije putem korisničkog sučelja i provjera ispravnog povezivanja s odabranom turom. Provjera se vrši uvidom u bazu rezervacija gdje se mora vidjeti točna veza između imena klijenta i jedinstvenog ID-a ture. |
| **Prioritet** | 1 |
| **Izvor** | Korisnički zahtjevi (str. 2) |
| **Porijeklo** | Tim (projektant) |

---

### FZ05 Automatska provjera kapaciteta
| Identifikator | FZ05 |
| :--- | :--- |
| **Zahtjev** | **Sustav mora onemogućiti unos rezervacije ako ona premašuje maksimalni kapacitet ture.** |
| **Obrazloženje** | Ovo je ključno za sprječavanje prebukiranosti tura i logističkih problema koji su se događali pri dosadašnjem ručnom radu. Sustav mora djelovati kao zaštitni mehanizam koji automatski blokira svaku transakciju koja bi dovela do prekoračenja dopuštenog limita sudionika. |
| **Način provjere** | Pokušaj rezervacije većeg broja mjesta od definiranog limita za testnu turu i provjera reakcije sustava. Test je uspješan ako sustav prikaže jasno upozorenje i odbije spremiti rezervaciju koja krši pravilo kapaciteta. |
| **Prioritet** | Visok |
| **Izvor** | Korisnički zahtjevi (str. 2) |
| **Porijeklo** | Tim (projektant) |

---

### FZ06 Prikaz dostupnosti mjesta
| Identifikator | FZ06 |
| :--- | :--- |
| **Zahtjev** | **Sustav mora prikazati broj preostalih slobodnih mjesta za svaku pojedinu turu.** |
| **Obrazloženje** | Agentima je u svakom trenutku potrebna brza informacija o stanju popunjenosti pri izravnom radu s klijentom. Ovaj podatak mora biti dinamičan i ažurirati se u realnom vremenu nakon svake uspješno unesene ili otkazane rezervacije u sustavu. |
| **Način provjere** | Usporedba prikazanog broja slobodnih mjesta s matematičkom razlikom definiranog kapaciteta i broja unesenih rezervacija. Potrebno je izvršiti jednu testnu rezervaciju i potvrditi da se broj slobodnih mjesta automatski umanjio za točan broj osoba. |
| **Prioritet** | 1 |
| **Izvor** | Korisnički zahtjevi (str. 2) |
| **Porijeklo** | Tim (projektant) |

---

### FZ07 Izračun prihoda po turi
| Identifikator | FZ07 |
| :--- | :--- |
| **Zahtjev** | **Sustav mora omogućiti prikaz ukupno ostvarenog prihoda za svaku pojedinačnu turu.** |
| **Obrazloženje** | Ova funkcija omogućuje upravi agencije jasan uvid u financijsku isplativost specifičnih izleta u ponudi. Automatizacijom ovog izračuna eliminira se potreba za dugotrajnim ručnim zbrajanjem prometa na kraju svakog radnog dana ili sezone. |
| **Način provjere** | Ručni izračun umnoška cijene i broja putnika za testnu turu te usporedba dobivene vrijednosti s rezultatom u sustavu. Potrebno je provjeriti točnost izračuna za ture s različitim cijenama i varijabilnim brojem prijavljenih putnika. |
| **Prioritet** | 2 |
| **Izvor** | Korisnički zahtjevi (str. 2) |
| **Porijeklo** | Tim (projektant) |

---

### FZ08 Generiranje izvještaja o ukupnom prihodu
| Identifikator | FZ08 |
| :--- | :--- |
| **Zahtjev** | **Sustav mora generirati zbirni financijski izvještaj za zadano vremensko razdoblje.** |
| **Obrazloženje** | Potrebno za analizu cjelokupnog poslovanja, osobito tijekom vrhunca turističke sezone u Varaždinu kada je opseg rezervacija najveći. Izvještaj omogućuje vlasniku uvid u ukupnu financijsku sliku bez potrebe za pregledavanjem svake pojedinačne transakcije. |
| **Način provjere** | Generiranje zbirnog izvještaja za odabrani testni mjesec i potvrda točnosti iskazanog ukupnog iznosa. Provjera uključuje usporedbu zbroja prihoda svih pojedinačnih tura s ukupnom sumom navedenom u generiranom dokumentu. |
| **Prioritet** | 2 |
| **Izvor** | Korisnički zahtjevi (str. 2) |
| **Porijeklo** | Tim (projektant) |

---

### FZ09 Statistički prikaz najpopularnijih tura
| Identifikator | FZ09 |
| :--- | :--- |
| **Zahtjev** | **Sustav mora omogućiti statistički pregled tura prema razini njihove popunjenosti.** |
| **Obrazloženje** | Pomaže organizatorima u preciznom prepoznavanju tura s najvećim interesom klijenata radi boljeg planiranja buduće ponude i resursa. Ovakva statistika vizualno ističe najtraženije izlete, što je ključno za donošenje strateških poslovnih odluka. |
| **Način provjere** | Vizualna provjera ispravnosti rangiranja tura prema ukupnom broju rezervacija. Testiranje uključuje provjeru generira li sustav ispravne postotke popunjenosti na temelju stvarno unesenih podataka iz baze tura. |
| **Prioritet** | 3 |
| **Izvor** | Korisnički zahtjevi (str. 2) |
| **Porijeklo** | Tim (projektant) |

---

### FZ10 Upravljanje razinama pristupa
| Identifikator | FZ10 |
| :--- | :--- |
| **Zahtjev** | **Sustav mora ograničiti funkcionalnosti ovisno o ulozi zaposlenika (agent/organizator).** |
| **Obrazloženje** | Svaki zaposlenik smije pristupiti samo onim modulima koji su mu nužni za rad kako bi se očuvao integritet i sigurnost podataka. Ovime se sprječava da agenti prodaje slučajno ili namjerno mijenjaju postavke cijena ili brišu važne financijske izvještaje. |
| **Način provjere** | Prijava u sustav s korisničkim računom koji ima ulogu agenta i pokušaj pristupa administrativnim ili financijskim dijelovima aplikacije. Test je uspješan ako sustav blokira pristup i prikaže obavijest o nedostatku ovlasti. |
| **Prioritet** | 2 |
| **Izvor** | Korisnički zahtjevi (str. 2) |
| **Porijeklo** | Tim (projektant) |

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