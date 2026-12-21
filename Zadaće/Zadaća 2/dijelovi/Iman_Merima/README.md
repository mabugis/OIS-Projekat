# Zadaća 2 – Iman i Merima

## Zajednički poslovni scenarij

- Informacioni sistem: DroneInspect.
- Poslovni zadatak: preliminarna AI analiza fotografija fasade poslovnog objekta.
- Primarni korisnik: tehnički inspektor.
- Ulazni podaci: fotografije i dostupni podaci o snimanju.
- AI rezultat: označeno područje potencijalnog oštećenja, predložena klasifikacija i procjena pouzdanosti, ukoliko je dostupna.
- Oblik ljudskog nadzora: Human-in-the-Loop (HITL).

## Praktični primjeri za daljnju razradu

|       AI rezultat      |    Stvarno stanje    |  Odluka inspektora  |
|------------------------|----------------------|---------------------|
| Pukotina na fasadi     | Pukotina             | Prihvatanje         |
| Pukotina               | Površinsko ljuštenje | Ispravka            |
| Pukotina između panela | Građevinski spoj     | Odbijanje           |
| Nema AI oznake         | Postoji oštećenje    | Ručno evidentiranje |

## Smjernice za ostale članove

- Inspektor može prihvatiti, ispraviti ili odbiti AI preporuku.
- Inspektor može samostalno evidentirati neprepoznato oštećenje.
- U slučaju nedovoljno informacija moguće je odgoditi odluku i zahtijevati dodatne snimke.
- Originalna AI preporuka i odluka inspektora evidentiraju se odvojeno.
- Odbijene preporuke ostaju u evidenciji, ali ne ulaze u konačni stručni nalaz.
- Konačni nalaz odobrava ovlašteni inspektor.
- U slučaju nedostupnosti AI funkcionalnosti potrebno je omogućiti ručni rad.

Scenarij predstavlja predloženo projektno rješenje, a ne rezultate implementiranog AI modela.
