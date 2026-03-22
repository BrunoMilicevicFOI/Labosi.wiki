# Specifikacija softverskih zahtjeva za _Softver za upravljanje turističkim turama u okolici Varaždina_
   
**Autor:** Bruno Miličević  
**Datum izrade:** 17. ožujka 2026.  
**Nositelji kolegija:** Izv. prof. dr. sc. Zlatko Stapić, Prof. dr. sc. Vjeran Strahonja  
**Mentor:** Lea Masnec, mag. inf.

---

# 1. Uvod

### 1.1 Svrha
U ovome dokumentu se započinje kao pisanje o specifikacijama softverskih zahtjeva za tvrtku koja radi u turističkom sektoru u Varaždinu, točnije Varaždin Tour Manager-u. Na početku stoji upravitelj agencije koji više ne želi ručno obavljati zadatke koje računalo, odnosno softver može napraviti bolje. Umjesto toga, fokus je prebačen na alate koji sprječavaju pogreške i olakšavaju svakodnevnicu u radu. Svaki dio dokumenta nosi informacije koje programeri, odnosno razvojni tim mora razumjeti prije nego što krenu s radom. Cilj nije ostvariti nekakvu revoluciju ili nekakvo inovativno rješenje, već jasno reći što treba napraviti. Tehnički opisi služe kao most između zahtjeva naručitelja i razvojnog tima koji će jednog dana pokretati posao. Definiranje zahtjeva je najkritičniji dio jer šumovi u komunikaciji često započinju lošim formulama u dokumentima.
Ova specifikacija ima ključnu ulogu za razvojni tim, posebno za programe i inženjere, budući da postavlja jasne granice unutar kojih se odvija razvoj. Dokument je uređen tako da ga može pratiti i netehnička osoba, odnosno naručitelj u ovome kontekstu, dopuštajući joj vlastitu procjenu: slaže li se planirani rezultat s poslovnim uvjetima i ograničenjima koji postoje u danoj organizaciji. Dokument postaje polazna točka za timove koji provjeravaju kvalitetetu. Oni po njemu grade testne scenarije kako bi utvrdili poklapaju li se napravljeni dijelovi s prvobitnim smjernicama. 

Svrha ovog dokumenta je specifikacija softverskih zahtjeva za poduzeće Varaždin Tour Manager. Dokument definira funkcionalnosti sustava kako bi tehnički tim, odnosno tim programera i inženjera mogao bolje pristupiti dizajnu i implementaciji, a naručitelj provjeriti usklađenost njegovim s poslovnim potrebama i mogućnostima. Iako bi tehnički tim trebao bolje razumjeti sami dokument, njegova glavna funkcija je stavranje povezanosti između njih i naručitelja, stoga bi i naručitelj trebao donekle razumjeti sastav dokumenta te njegovo značenje.

### 1.2 Opseg
"Varaždin Tour Manager" (VTM) je specijalizirano softversko rješenje za upravljanje turističkim kapacitetima i rezervacijama koje obuhvaća sve ključne aspekte operativnog poslovanja agencije u Varaždinu. Sustav zaposlenicima omogućuje potpunu kontrolu nad katalogom izleta, od barokne jezgre grada do izleta u okolicu poput Trakošćana. Svaki dan sve više poslova ovisi o preciznosti unosa podataka – zbog toga desktop aplikacija postaje oslonac umjesto papirnatih bilježnica. Umjesto previđanja termina, sada sustav u stvarnom vremenu prikazuje dostupnost. Greške nastale prepisivanjem izbjegavaju se automatskim sinkronizacijama među korisnicima. Kada netko zauzme mjesto, drugi odmah vide ažuriranje. Bez preklapanja dogovora, bez nesporazuma oko rasporeda. Takav pristup sprječava situacije kada je prostor ili usluga dodatno rezervirana. Prethodni način vođenja evidencije rukom naprosto ne može držati korak.

Kada sustav otkrije da nova prijava prelazi dopušteni kapacitet, automatski obavještava službenika. Unutar platforme za upravljanje turama, korisnici mogu postaviti točne uvjete putovanja – kao što su vrijeme polaska, trošak po osobi, duljina programa ili najveći broj sudionika. Na temelju tih podataka kasnije se stvaraju pregledi koji pokazuju koliko je svaki događaj iskorišten i koliki je prihod ostvaren.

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
* **Varaždin Tour Manager (VTM)** – naziv softverskog rješenja.
* **Tura**: Pojedinačna usluga agencije s fiksnim terminom i kapacitetom.
* **Prebukiranost**: Prekoračenje maksimalnog broja dopuštenih mjesta po turi.
* **Kapacitet**: Unaprijed definiran maksimalan broj sudionika koji se mogu prijaviti na pojedinu turu.
* **Financijski izvještaj**: Dokument koji sustav generira na temelju podataka iz baze, a prikazuje financijske rezultate za neko vremensko razdoblje.
* **Katalog tura**: Evidencija svih ponuđenih turističkih programa.

### 1.4 Reference
* Korisnički zahtjevi za softver za upravljanje turističkim turama u okolici (dokument u sustavu Moodle).
* 830-1998 - IEEE Recommended Practice for Software Requirements Specifications.
* INCOSE karakteristike zahtjeva (dokument u sustavu Moodle).
* Online alat Figma (https://www.figma.com/, pristupano 19.3.2026.).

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

### FZ01 - Pregled kataloga tura
| Identifikator | FZ01 |
| :--- | :--- |
| **Zahtjev** | **Desktop aplikacija mora omogućiti prikazivanje tablice svih trenutno dostupnih tura.** |
| **Obrazloženje** | Pregled kataloga ključan je za brz rad pri informiranju gostiju o ponudi trenutnih ruta te ovakav prikaz omogućuje zaposlenicima agencije da vide sve ključne parametre izleta bez potrebe za ručnim evidencijama. |
| **Način provjere** | testiranje validacijom popisa tura iz baze podataka u kojoj su zapisane ture. Testiranje uključuje provjeru učitavaju li se ispravno svi nazivi, trajanja te cijene testnih tura te provjera kapaciteta te njegova popunjenost. |
| **Prioritet** | 1 |
| **Izvor/Porijeklo** | Korisnički zahtjevi za softver za upravljanje turističkim turama u okolici Varaždina |

---

### FZ02 - Unos nove turističke ture
| Identifikator | FZ02 |
| :--- | :--- |
| **Zahtjev** | **Sustav mora omogućiti zaposleniku za organizaciju i planiranje unos nove turističke ture.** |
| **Obrazloženje** | Dio posla turističke agencije je redovito dodavanje te ažuriranje ruta što uključuje sezonske izlete poput Špancirfesta ili posjeta Trakošćanu uz mnoge druge. Desktop aplikacija mora podržavati unos specifičnih detalja kao što su maksimalan broj sudionika rute te cijena po osobi kako bi se izbjegle organizacijske nejasnoće u poslovanju te kako bi se na kraju dobio financijski izvještaj za navedenu turu. |
| **Način provjere** | Unos nove ture putem administrativnog sučelja te provjera njezina pojavljenja u ažuriranoj bazi podataka. Potrebno je provjeriti da sustav ispravno sprema sve podatke u bazu bez gubitka podataka. |
| **Prioritet** | 1 |
| **Izvor/Porijeklo** | Korisnički zahtjevi za softver za upravljanje turističkim turama u okolici Varaždina |

---

### FZ03 - Ažuriranje i brisanje tura
| Identifikator | FZ03 |
| :-- | :-- |
| **Zahtjev** | **Desktop aplikacija je obavezan omogućiti izmjene podataka svih postojećih tura te isto tako njihovo uklanjanje.**|
| **Obrazloženje** | Podaci s kojima agencija radi, kao što su cijene ruta, njihovo trajanje te samo održavanje tura su vrlo promjenjivi, što zbog valjskih čimbenika, što zbog samih odluka agencije. Također, postojanje mogućnosti brisanja omogućuje te osigurava da se izlete (ture) koje više nisu dostupne te su odrađene ili odgođene mogu obrisati iz sustava trajno.
| **Prioritet** | 1 |
| **Izvor/Porijeklo** | Korisnički zahtjevi za softver za upravljanje turističkim turama u okolici Varaždina |

---

### FZ04 - Evidencija rezervacije klijenata
| Identifikator | FZ04 |
| :-- | :-- |
| **Zahtjev** | **Desktop aplikacija mora imati omogućenu opciju unosa rezervacije gosta, podrazumijevajući da je gost u sustavu povezan sa samom rezervacijom te odabranom turom koju je odabrao.** |
| **Obrazloženje** | Rješenje digitalne evidencije rezervacije klijenata bi rješavao problem ručnog praćenja i vođenja prijava te problema koji nastaju uz njega. Navedenom funkcijom bi zaposlenici za komunikacije i rezervacije bi jednostavnije vodili podatke o gostima te rutama kojima pripadaju što značajno olakšava daljni rad |
| **Način provjere** | Unos nove rezervacije putem desktop aplikacije i provjera ispravnog povezivanja gosta s odabranom turom. Provjera se vidi u bazi padataka u povezanosti vanjskim ključem u bazi podataka između određene rute te određenog gosta. |
| **Prioritet** | 1 |
| **Izvor/Porijeklo** | Korisnički zahtjevi za softver za upravljanje turističkim turama u okolici Varaždina |

---

### FZ05 - Automatska provjera kapaciteta
|Identifikator | FZ05 |
| :-- | :-- |
| **Zahtjev** | **Desktop aplikacija mora restrektirati unošenje rezervacije ako ona premašuje maskimalni kapacitet turističke ture** |
| **Obrazloženje** | Ova funkcija je ključna za sprječavanje prebukiranosti tura te svih logističkih problema koji se događaju prilikom ručnog vođenja. Sustav mora djelovati te se ponašati kao zaštitni mehanizam koji automatski sprječava svaku akciju koja bi dovela do prekoračenja kapaciteta za bilo koju turu |
| **Način provjere** | Testiranje rezervacijom većeg broja mjesta od definiranog limita, odnosno kapaciteta te provjeravanje povratne informacije sustava. Testiranje se prikazuje uspješnim ukoliko sustav dobro reagira te vrati povrtnu informaciju te samim time i grešku. |
| **Prioritet** | 1 |
| **Izvor/Porijeklo** | Korisnički zahtjevi za softver za upravljanje turističkim turama u okolici Varaždina |
---

### FZ06 - Prikaz dostupnosti mjesta
|Identifikator | FZ06 |
| :-- | :-- |
| **Zahtjev** | **Sustav mora prikazivati preostali broj slobodnih mjesta za svaku pojedinu turu.** |
| **Obrazloženje** | Zaposlenicima koji rade s gostima je uvijek potrebna brza informacija o preostalom stanju mjesta na pojedinoj ruti zbog davanja ažurnih podataka samome gostu. |
| **Način provjere** | Potrebno je testirati sustav na način da se unese nova rezervacija te se provjeri je li podatak o stanju kapaciteta za određenu rutu promijenio, odnosno smanjio za točan broj osoba. Također, matematički se može provjeriti radi li sustav (Broj slobodnih mjesta = definirani kapacitet - broj unesenih razlika). |
| **Prioritet** | 1 |
| **Izvor/Porijeklo** | Korisnički zahtjevi za softver za upravljanje turističkim turama u okolici Varaždina |
---

### FZ07 - Generiranje izvještaja prihoda po turi
|Identifikator | FZ07 |
| :-- | :-- |
| **Zahtjev** | **Desktop aplikacija je obavezna omogućiti prikaz ukupno ostavrenog prihoda te profita za svaku određenu rutu.** |
| **Obrazloženje** | Ovom funkcijom agenciji se omogućuje jasan uvid u financije te isplativost ulaganja u pojedine ture koje imaju u ponudi. Uvođenjem ove funkcije uklanja se potreba za dugotrajnim svakodnevnim računanjem prometa na kraju svakog radnog dana i kraja sezone. |
| **Način provjere** | Usporedba ručnog izračuna prihoda (prihod = umnožak cijene i broja putnika za danu rutu) sa dobivenim rezultatom, odnosno izvješajem od strane aplikacije za različite rute te količinu turista. |
| **Prioritet** | 2 |
| **Izvor/Porijeklo** | Korisnički zahtjevi za softver za upravljanje turističkim turama u okolici Varaždina |
---

### FZ08 - Prikaz statističkih podataka o ukupnom prihodu
|Identifikator | FZ08 |
| :-- | :-- |
| **Zahtjev** | **Desktop aplikacija mora generirati financijski izvještaj za zadano vremensko razdoblje** |
| **Obrazloženje** | Financijski izvještaji temeljeni na izračunima prihoda po turi su potrebni za analizu cjelokupnog poslovanja te olakšava daljnje odlučivanje u njemu. Omogućuje uvid u ukupne financije agencije bez potrebe za pregledom svake pojedinačne rezervacije. |
| **Način provjere** | Generiranje financijskog izvještaja za odabrano vremensko razdoblje te potvrda točnosti iskazanog ukupnog iznosa. Mogućnost usporedbe ručno izrađenog izvještaja te generiranog financijskog izvještaja. |
| **Prioritet** | 2 |
| **Izvor/Porijeklo** | Korisnički zahtjevi za softver za upravljanje turističkim turama u okolici Varaždina |
---

### FZ09 - Statistički prikaz najpopularnijih tura
| Identifikator | FZ09 |
| :-- | :-- |
| **Zahtjev** | **Sustav mora omogućiti opcionalan pregled tura prema popularnosti među turistima, odnosno prema njihovoj popunjenosti.** |
| **Obrazloženje** | Od velike je pomoći zaposlenicima u preciznom prepoznavanju tura s najvećim interesom turista radi lakšeg budućeg planiranja ponuda i resursa. Ovom se statistikom vizualno ističu najtraženiji izleti, što pomaže u donošenju poslovnih odluka. |
| **Način provjere** | Vizualna provjera ispravnosti rangiranja svih tura prema rezervacijama. Testiranje se temelji na ispravnom radu s bazom koja daje ažurne i ispravne podatke. |
| **Prioritet** | 3 |
| **Izvor/Porijeklo** | Korisnički zahtjevi za softver za upravljanje turističkim turama u okolici Varaždina |

---
### FZ10 - Upravljanje razinama pristupa i registracija u sustav
| Identifikator | FZ10 |
| :-- | :-- |
| **Zahtjev** | **Desktop aplikacija mora pružiti sigurnu registraciju i prijavu u sustav za svakoga zaposlenika te samim time sustav mora ograničiti funkcionalnosti ovisno o tome iz kojeg se sektora zaposlenik prijavio.** |
| **Obrazloženje** | Svaki zaposlenik ima mogućnost pristupiti onim funkcionalnostima koje su predodređene za njegovo područje. Ovime se osigurava paralelnost odvijanja procesa bez ikakve kolizije ili smetanja jednih drugima. Također svaki zaposlenik dobiva svoju šifru i korisničko ime kojim ulazi u sustav.|
| **Način provjere** | Prijava u sustav s korisničkim računom zaposlenika koji radi u odjelu organizacije te pokušaj pristupa modulima i funkcijama koje pripadaju zaposleniku koji radi u odjelu komunikacije i rezervacije. Ukoliko sustav ne dozvoljava pristup tim modulimama, tada sustav javlja grešku. Ukoliko na početku već korisničko ime ili lozinka nisu točni, tada korsinik ni ne može ući u sustav. |
| **Prioritet** | 1 |
| **Izvor/Porijeklo** | Korisnički zahtjevi za softver za upravljanje turističkim turama u okolici Varaždina |
---

## 3.1 Dinamika realizacije zahtjeva (engl. Apportioning of requirements)

U početnoj verziji desktop aplikacije Varaždin Tour Manager (VTM) prioritet je stavljen na rješavanje svih problema agencije, poput rješavanja problema dvostrukih rezervacija. Prva faza imeplementacije obuhvaća zahtjeve s najvećim prioritetom, a to su:

* F01 – Pregled kataloga tura (omogućuje osnovni uvid u ponudu)

* F02 – Unos nove turističke ture (neophodno za formiranje baze)

* F04 – Evidencija rezervacije klijenta (osnovni operativni proces)

* F05 – Automatska provjera kapaciteta (ključna zaštita od prebukiranosti)

* F06 – Prikaz dostupnosti mjesta (osigurava točnost informacija agentima)

Nakon uvođenja i testiranja svih funkcionalnosti, odnosno navedenih zahtjeva, u sljedećoj, odnosno drugoj verziji zahtjeva omogućuje se bolje kontrola poslovanja te podataka, te u tu fazu spadaju:

* F03 – Ažuriranje i brisanje tura (održavanje ažurnosti baze)

* F07 – Izračun prihoda po turi (početna financijska analitika)

* F08 – Generiranje izvještaja o ukupnom prihodu (zbirni izvještaji za upravu)

* F10 – Upravljanje razinama pristupa (sigurnosna podjela ovlasti)

U završnim fazama razvoja desktop aplikacije, dodaju se napredni i vizualni alati koji služe za analizu i glađe izvođenje poslovanja te olakšavaju planiranje. U tu rubriku spada:

* F09 – Statistički prikaz najpopularnijih tura (grafički prikazi za analizu tržišta)

U budućnosti se planira razvoj funkcije za automatsko slanje potvrda o rezervaciji klijentima putem e-maila i sms poruke na broj mobilnog uređaja, što nije obuhvaćeno početnom specifikacijom.

---
# 4. Nefunkcionalni zahtjevi

### 4.1 Izgled softvera

* **NZ-01** - _Vizualni stil i brendiranje_.

Korisničko sučelje aplikacije (GUI) mora biti izvedeno u profesionalnom i minimalističkom stilu koji koristi službenu paletu boja agencije (opcionalno). Potrebno je osigurati dobar kontrast teksta i pozadine kako bi tekst bio jasno vidljiv te kako bi zaposlenici mogli raditi normalno. Razlog zašto softver mora biti minimalistički dizajniran za početak je upravo zato što osigurava jednostavnost, za razliku od sustava koji nisu minimalistički dizajnirani. Brendiranje je bitno radi osjećaja autentičnosti same desktop aplikacije.

### 4.2 Upotrebljivost softvera
* **NZ-02** - _Jednostavnost korištenja i intuitivnost_.

Desktop aplikacija mora biti dizajnirana i napravljena na način da je jednostavna te da zaposlenici koji se upoznavaju sustav savladaju njegovo korištenje u najkraćem mogućem roku. Sučelje mora koristiti standardne i intuitivne UI kontrole te padajuće izbornike kako bi se maksimalno smanjila mogućnost pogrešnog unosa podataka od strane korisnika aplikacije. Iako je ovo opcionalna mogućnost (padajući izbornik), najbolji je način odražavanja baze podataka najtočnijom.

### 4.3 Performanse softvera

* **NZ03** - _Brzina odziva i procesiranja_

Desktop aplikacija mora biti respozivna te mora osiguravati da vrijeme odziva pri provjeri dostupnosti slobodnih mjesta za odabranu turu ne prelazi 1 sekundu. Aplikacija mora stablino raditi bez ikakvih problema s najmanje 7 različitih radnih stanica unutar lokalne mreže agencije te bez ikakvog pada u performasama. Iako aplikacija nije sama po sebi zahtjevna, performase softvera uvelike ovise o samome hardverskom sučelju koje agencija posjeduje, zato je bitno da se aplikacija maksimalno optimizira za bolji rad na svakom sustavu. 

### 4.4 Izvođenje softvera i okruženje

* **NZ-04** - _Tehničko okruženje i kompatibilnost_

Aplikacija mora biti u potpunosti kompatibilna s operacijskim sustavom Windows 10 i novijim verzijama s obzirom da je u pitanju desktop rješenje. Isto tako bitno je da agencija ima minimalne hardverske zahtjeve kako bi nesmetano radio na svim uredskim računalima u agenciji uz paralelno korištenje aplikacije od strane više računala.

### 4.5 Sigurnost i privatnost

* **NZ-05** - _Zaštita podataka i autentifikacija_

Pristup svim financijskim podacima mora biti maksimalno strogo ograničen korisničkim imenima te lozinkama. Svi osobni podaci svih turista moraju biti obrađeni te pohranjeni u skladu s važećim GDPR uredbama kako bi sve zakonske regulative bile adekvatno pokrivene.

### 4.6 Ostalo

* **NZ-06** - _Sigurnosna pohrana i oporavak_

Desktop aplikacija mora podržavati sustav koji automatski kreira sigurnosnu kopiju (engl. backup) baze podataka svaki određeni vremenski period. U slučaju greške ili kvara sustava, sustav mora omogućiti vraćanje podataka prije kvara, točnije zadnje kopije koja je napravljena. Kopije se rade ciklički, kontinuirano, svaki 3 dan.

---

# 5. Skice zaslona

Skice zaslona su vlastoručno izrađene u online alatu Figma, alatu za dizajn korisničkog sučelja (GUI-a). Svaka skica zaslona je napravljena na način da funkcionalno, logički i fizički odgovara svim zahtjevima naručitelja.

### 5.1 **Slika autentifikacije**
<img width="703" height="657" alt="image" src="https://github.com/user-attachments/assets/d0629568-1315-4b2d-9433-fb6b1a82396d" />

### 5.2 **Skica glavnog prozora**
* Prikaz liste tura i statusa slobodnih mjesta
<img width="1111" height="834" alt="image" src="https://github.com/user-attachments/assets/737588dc-4409-4b56-bfdb-8e9789673de7" />

### 5.3 **Skica dijaloga za rezervaciju**.
* Sučelje za unos podataka klijenta s validacijom
<img width="513" height="452" alt="image" src="https://github.com/user-attachments/assets/35503170-8a87-4738-a496-de9aae3f45b0" />


### 5.4 **Skica financijskog izvještaja**
* Grafički i tablični prikaz prihoda i statistike
<img width="776" height="811" alt="image" src="https://github.com/user-attachments/assets/69f63829-ab29-4ce0-909a-3e40149ebc4c" />
