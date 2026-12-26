# DroneInspect — Navigacija i sistemske poruke

## 1. Svrha i polazna osnova

Ovaj prijedlog povezuje ekrane od podnošenja zahtjeva do preuzimanja odobrenog izvještaja. Središte rada je zapis inspekcije. Korisnik vidi samo podatke i radnje za koje ima ovlaštenje. Navigacija ne upravlja letom drona.

## 2. Struktura navigacije

Stalni okvir nakon prijave sadrži naziv DroneInspect, glavni meni prema ulozi, obavještenja i korisnički meni. Naslov ekrana i putanja nalaze se iznad sadržaja. Radnje vezane za pojedinačnu inspekciju nalaze se u njenom zapisu.

### 2.1. Glavni meni prema ulozi

| Uloga | Glavne stavke | Pomoćne stavke i namjena |
|---|---|---|
| Klijent | Pregled zahtjeva, Objekti, Izvještaji | Novi zahtjev iz pregleda; detalji zahtjeva prikazuju status, termin i potrebnu dopunu. Izvještaji sadrže samo odobrene izvještaje tog klijenta. |
| Koordinator inspekcija | Pregled inspekcija, Zahtjevi, Raspored inspekcija | Grupe Na čekanju, U realizaciji i Izvještaj dostupan; detalji zahtjeva vode na dopunu ili planiranje. Raspored prikazuje kalendar i raspoloživost resursa. |
| Operater drona | Moji zadaci, Raspored inspekcija | Iz dodijeljenog zadatka otvaraju se detalji, evidencija realizacije i Inspekcijski materijal. |
| Tehnički inspektor | Pregled inspekcija, Stručna provjera, Izvještaji | Iz zapisa inspekcije otvaraju se materijal, AI prijedlozi, nalazi i nacrt izvještaja. Stavka Izvještaji vodi do nacrta, odobrenih verzija i ispravki u okviru ovlaštenja. |
| Administrator | Korisnički računi, Evidencija aktivnosti, Sigurnosne kopije | Računi i uloge, pretraga evidencije i pregled informacija o kopijama. Poslovne odluke inspektora nisu dostupne kroz administraciju. |

Pomoćni meni za sve uloge sadrži Obavještenja i Korisnički račun s odjavom. Obavještenje vodi na povezani zapis tek nakon provjere pristupa. Pretraga i filteri su lokalni za odgovarajući pregled. Brzi filteri ne mijenjaju prava pristupa.

### 2.2. Zapis inspekcije

Zaglavlje prikazuje oznaku, objekat, vrstu pregleda, status, termin i odgovorne osobe prema ovlaštenju. Za DI-024 naslov je „Inspekcija DI-024 — Fasada objekta“. Kartice se prikazuju prema ulozi i stanju.

| Kartica | Sadržaj i prelaz |
|---|---|
| Pregled | Podaci o objektu i zahtjevu, termin, status i naredna dozvoljena radnja. |
| Raspored | Termin i dodijeljeni resursi; koordinator može otvoriti izmjenu i provjeru preklapanja. |
| Inspekcijski materijal | Fotografije i videozapisi, stanje učitavanja i veza s inspekcijom; operater može učitati i predati materijal. |
| Stručna provjera | Fotografija, označeno područje, kontekst i preliminarna kategorija; inspektor bira Prihvati, Ispravi, Odbij ili Odgodi. |
| Nalazi | Kategorija, opis i povezani materijal; inspektor može ručno dodati nalaz i posebno ga potvrditi. |
| Izvještaj | Pregled nacrta, odobravanje i historija verzija; klijent vidi samo odobreni PDF. |

Kartice su unutar istog zapisa, a prelazak ne mijenja status. Za klijenta se prikazuju samo pregled zahtjeva, termin i odobreni izvještaj. Historija inspekcija objekta dostupna je ovlaštenom koordinatoru i inspektoru iz pregleda objekta.

## 3. Navigacijski tok

Strelice označavaju prelaz na ekran ili narednu radnju. Odluke i promjene statusa nastaju tek nakon uspješnog spremanja. Isprekidane strelice označavaju alternativni put.

```mermaid
flowchart TD
  A[Prijava] --> B[Pregled prema ulozi]
  B --> C[Klijent: Novi zahtjev]
  C --> D[Potvrda predaje / Zaprimljen]
  D --> E[Koordinator: Zahtjevi]
  E --> F{Potpun zahtjev?}
  F -->|Ne| G[Čeka dopunu]
  G --> G1[Klijent: Dopuni postojeći zahtjev]
  G1 --> E
  F -->|Da| H[Raspored inspekcija]
  H --> I[Potvrda termina i resursa / Zakazana]
  I --> J[Operater: Moji zadaci]
  J --> K[Evidencija realizacije i materijal]
  K --> L[Predaja materijala]
  L --> M[Inspektor: Pregled inspekcija]
  M --> N[Započni stručnu obradu]
  N --> O[Fotografija F-118]
  O --> P[Pokreni AI analizu]
  P --> Q[AI-018 / Neprovjereno]
  Q --> R[Stručna provjera i spremanje odluke]
  R --> S[Nalazi / posebna potvrda nalaza]
  O -.->|Ručno dodaj oštećenje| S
  R -.->|Odbijeno ili odgođeno| O
  S --> T[Generiši nacrt izvještaja]
  T --> U[Pregled nacrta]
  U -.->|Potrebna izmjena| S
  U --> V[Odobri izvještaj]
  V --> W[Završena / PDF dostupan klijentu]
  W --> X[Klijent: Izvještaji / Preuzmi izvještaj]
```

U scenariju DI-024 koordinator provjerava zahtjev i raspoloživost prije potvrde termina. Operater predaje materijal. Inspektor otvara F-118 i po potrebi pokreće analizu; AI-018 ostaje „Neprovjereno“ do spremljene odluke. Prihvaćena ili ispravljena kategorija može se koristiti pri izradi nalaza. Inspektor posebno potvrđuje nalaz, pregleda nacrt i odobrava izvještaj. Klijent dobija pristup tek kada je PDF uspješno pohranjen i odobren.

### 3.1. Ključni prelazi i povratak

| Iz ekrana | Radnja | Odredište / rezultat |
|---|---|---|
| Pregled zahtjeva | Novi zahtjev → Predaj zahtjev | Potvrda predaje i detalji zahtjeva; povratak na pregled. |
| Zahtjevi | Zatraži dopunu | Status Čeka dopunu; klijent otvara zahtjev i dopunjava podatke. |
| Detalji zahtjeva | Planiraj inspekciju | Raspored; potvrda samo ako su termin i resursi raspoloživi. |
| Moji zadaci | Otvori zadatak → Učitaj materijal | Materijal pridružen istoj inspekciji; Predaj materijal nakon provjere. |
| Pregled inspekcija | Započni stručnu obradu | Status U stručnoj obradi; otvara se stručni pregled. Sam pregled detalja ne mijenja status. |
| Stručna provjera | Prihvati / Ispravi / Odbij / Odgodi | Spremljena odluka i prikazan status; kod odgode prijedlog ostaje izvan nalaza do završene provjere. |
| Nalazi | Potvrdi nalaz | Potvrđen nalaz ostaje vezan za inspekciju; slijedi priprema nacrta kada je stručna obrada završena. |
| Pregled nacrta | Odobri izvještaj | Potvrda odobravanja; nakon uspješne pohrane status Završena i pristup klijentu. |
| Odobreni izvještaj | Pokreni ispravku | Nova verzija prolazi pregled i odobravanje; prethodna verzija ostaje sačuvana. |

### 3.2. Status u navigaciji

| Interni status | Prikaz klijentu | Sljedeća radnja / odgovornost |
|---|---|---|
| Zaprimljen | Zaprimljen | Koordinator pregleda zahtjev. |
| Čeka dopunu | Potrebna dopuna | Klijent dopunjava postojeći zahtjev. |
| U planiranju | Zaprimljen | Koordinator planira termin i resurse. |
| Zakazana | Zakazana | Operater otvara dodijeljeni zadatak. |
| Pregled obavljen | Pregled obavljen | Operater predaje materijal. |
| Materijal predan | Pregled obavljen | Inspektor započinje stručnu obradu. |
| U stručnoj obradi | Pregled obavljen | Inspektor provjerava materijal i nalaze. |
| Izvještaj u pripremi | Pregled obavljen | Inspektor pregleda nacrt i odobrava izvještaj. |
| Završena | Izvještaj dostupan | Klijent preuzima odobreni izvještaj. |

## 4. Sistemske poruke

Poruke navode ishod i narednu radnju. Prikaz greške uz polje ostaje vidljiv do ispravke. Potvrda uspjeha prikazuje se tek nakon potvrđene pohrane. Kritične poruke ostaju vidljive dok ih korisnik ne razriješi.

### 4.1. Greške i oporavak

| Situacija | Tekst poruke | Kontrola / ponašanje |
|---|---|---|
| Nedostaje lokacija | Unesite lokaciju objekta. | Fokus na polje Lokacija; zadržati ostali unos. |
| Neispravan e-mail | Unesite ispravnu e-mail adresu, npr. ime@domena.ba. | Fokus na polje Kontakt. |
| Preklapanje termina | Odabrani resurs je zauzet u ovom terminu. Odaberite drugi termin ili resurs. | Prikaži raspoloživost; ne potvrđuj raspored. |
| Neuspjelo učitavanje | Fotografija F-118 nije učitana. Pokušajte ponovo. | Pokušaj ponovo; zadržati ostale uspješno učitane datoteke. |
| Pogrešan materijal | Odabrani materijal ne pripada inspekciji DI-024. Odaberite materijal ove inspekcije. | Vrati na izbor materijala. |
| AI servis nedostupan | AI analiza trenutno nije dostupna. Pokušajte ponovo ili nastavite ručni pregled. | Pokušaj ponovo · Ručno dodaj oštećenje. |
| Spremanje odluke nije uspjelo | Odluka za AI-018 nije spremljena. Prijedlog ostaje neprovjeren. Pokušajte ponovo. | Pokušaj ponovo; ne nuditi prijedlog za nalaz. |
| Nedostaju podaci za nacrt | Nacrt nije generisan. Dopunite opis označenog nalaza pa pokušajte ponovo. | Otvori nalaz. |
| Pohrana PDF-a nije uspjela | Izvještaj nije objavljen jer PDF nije pohranjen. Pokušajte ponovo. | Provjeriti stanje prije ponavljanja; klijentu ne prikazivati nacrt. |
| Nema pristupa | Nemate ovlaštenje za ovaj zapis. Vratite se na pregled dostupnih inspekcija. | Nazad na pregled; ne otkrivati sadržaj zapisa. |
| Istekla sesija | Sesija je istekla. Prijavite se ponovo za nastavak rada. | Prijavi se; nespremljena odluka ostaje neprovjerena. |
| Zastarjeli prikaz | Status inspekcije je u međuvremenu promijenjen. Osvježite prikaz prije nastavka. | Osvježi; ne prepisivati novije podatke. |

### 4.2. Uspješne radnje

| Radnja | Tekst poruke | Sljedeći korak |
|---|---|---|
| Predaja zahtjeva | Zahtjev je zaprimljen. Status možete pratiti u Pregledu zahtjeva. | Pogledaj zahtjev. |
| Potvrda termina | Termin za DI-024 je potvrđen i resursi su dodijeljeni. | Otvori raspored. |
| Predaja materijala | Materijal za DI-024 je predan na stručni pregled. | Pogledaj inspekciju. |
| Spremanje odluke | Odluka za AI-018 je spremljena. Nastavite evidentiranje nalaza. | Otvori nalaze; za odbijanje ponuditi ručni pregled. |
| Potvrda nalaza | Nalaz je potvrđen. Nastavite pregled preostalih nalaza. | Pregledaj nalaze. |
| Generisanje nacrta | Nacrt izvještaja je spreman za pregled. | Pregledaj nacrt. |
| Odobravanje | Izvještaj za DI-024 je odobren i dostupan klijentu. | Pogledaj izvještaj. |

### 4.3. Potvrde prije radnje

| Radnja | Tekst dijaloga | Dugmad |
|---|---|---|
| Odobravanje izvještaja | Odobriti izvještaj za DI-024? Odobrena verzija bit će dostupna klijentu. Provjerite nalaze i fotografije prije odobravanja. | Odobri izvještaj · Otkaži |
| Uklanjanje nalaza | Ukloniti ovaj nalaz iz inspekcije? Radnja će biti zabilježena u evidenciji. | Ukloni nalaz · Otkaži |
| Napuštanje obrasca | Imate nespremljene izmjene. Želite li ostati na obrascu ili ih odbaciti? | Nastavi uređivanje · Odbaci izmjene |
| Ispravka izvještaja | Pokrenuti ispravku odobrenog izvještaja? Prethodna verzija ostaje sačuvana. Nova verzija zahtijeva odobrenje. | Pokreni ispravku · Otkaži |

### 4.4. Čekanje i prazna stanja

| Situacija | Tekst poruke | Prikaz / radnja |
|---|---|---|
| Učitavanje datoteke | Učitavanje F-118… 65%. | Pokazatelj napretka kada je postotak poznat; inače prikaz aktivnosti. |
| AI analiza | AI analiza fotografije F-118 je u toku. | Prikaz aktivnosti bez izmišljenog postotka. |
| Duža AI analiza | Analiza traje duže od očekivanog. Možete nastaviti čekati ili otkazati analizu. | Nastavi čekati · Otkaži analizu; obavijest nakon 30 sekundi prema UC-22. |
| Generisanje nacrta | Generisanje nacrta izvještaja je u toku. | Privremeno onemogućiti ponovno pokretanje iste radnje. |
| Nema zadataka | Trenutno nemate dodijeljenih zadataka. | Otvori raspored ili osvježi pregled. |
| Filter bez rezultata | Nema inspekcija za odabrane filtere. | Ukloni filtere; zadržati kontekst pregleda. |

## 5. Orijentacija i naredni korak

- **Lokacija.** Iznad sadržaja prikazati putanju „Pregled inspekcija > DI-024 > Stručna provjera“. Aktivna stavka menija ima tekstualnu i vizuelnu oznaku. Naslov i oznaka inspekcije ostaju vidljivi pri promjeni kartice.
- **Stanje.** Uz status prikazati tekst i po potrebi ikonu. Boja je dodatni signal. Klijent vidi pojednostavljeni status iz tabele 29, a interni korisnici vide operativni status prema ovlaštenju.
- **Naredni korak.** Istaknuti jednu glavnu dozvoljenu radnju, npr. „Započni stručnu obradu“. Ako radnja nije dostupna, navesti razlog i šta treba dopuniti. Za čekanje prikazati ko ili šta je sljedeće na redu kada je taj podatak poznat.
- **Povratak.** „Nazad na pregled“ vraća prethodne filtere i poziciju liste. Odustajanje od obrasca s izmjenama traži potvrdu. Prečice vode na iste provjerene ekrane.
- **Pristupačnost.** Koristiti jasne nazive kontrola, vidljiv fokus, dovoljan kontrast i rad tastaturom. Poruke greške povezati s poljima, a promjene statusa najaviti čitaču ekrana. U dijalogu zadržati fokus i vratiti ga na pokretač nakon zatvaranja.
- **Stručna kontrola.** Uz AI-018 prikazati „Preliminarni AI prijedlog — Neprovjereno“, originalnu fotografiju i označeno područje. Pouzdanost, ako postoji, služi kao pomoćni indikator. Odluka inspektora i izvorni prijedlog čuvaju se odvojeno s korisnikom i vremenom. Odgođeni, odbijeni i neprovjereni prijedlozi ne ulaze u završni izvještaj.

## 6. Pravila za prototip i provjeru

1. Provjeriti svih pet uloga prijavom i direktnim otvaranjem nedozvoljene putanje. Pristup se provjerava na serveru pri svakom zahtjevu.
2. Proći DI-024 od zahtjeva do preuzimanja PDF-a. Provjeriti da se pri pregledu kartice status ne mijenja i da se potvrđivanje nalaza razlikuje od odobravanja izvještaja.
3. Simulirati grešku učitavanja F-118, nedostupan AI servis, neuspjelo spremanje AI-018 i grešku pohrane PDF-a. Provjeriti oporavak i odsustvo neodobrenog sadržaja kod klijenta.
4. Provjeriti izmjenu kategorije, odbijanje i odgodu AI prijedloga te ručni unos. Pri odobrenoj verziji provjeriti da ispravka čuva historiju.
5. Provjeriti navigaciju tastaturom, fokus u dijalozima, najavu poruka i razumljivost statusa bez oslanjanja na boju.

Prijedlog treba uskladiti s prototipom, specifikacijom ulaza i izvještaja te testnim scenarijima. Status „Odgođeno“ koristi se prema zajedničkim UI/UX smjernicama kao stanje čekanja nove provjere; potrebno ga je uskladiti s enumeracijom i pravilima pohrane pri implementaciji.
