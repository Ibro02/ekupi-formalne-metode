# eKupi.ba Automatizovani Testovi

## Seminarski rad iz predmeta: Formalne Metode

**Fakultet informacijskih tehnologija - Univerzitet "Džemal Bijedić"**

### Članovi grupe:

- Enida Baljić (IB250257)
- Ibrahim Hodžić (IB210082)
- Tarik Ganić (IB210116)

### Asistent:

mr. Ahmet Mulalić

---

## Opis projekta

Ovaj projekat sadrži automatizovane testove za web aplikaciju **eKupi.ba** korištenjem:

- **Selenium WebDriver** - za automatizaciju browser-a
- **JavaScript** - programski jezik
- **Mocha** - testing framework

## Struktura projekta

```
ekupi-tests/
├── helpers/
│   └── testSetup.js          # Zajednički setup/teardown modul
├── tests/
│   ├── TC01_pretragaProizvoda.spec.js
│   ├── TC02_filtriranjeRezultata.spec.js
│   ├── TC03_pregledDetaljaProizvoda.spec.js
│   ├── TC04_dodavanjeUKorpu.spec.js
│   ├── TC05_promjenaKolicineKorpa.spec.js      # BVA testovi
│   ├── TC06_uklanjanjeIzKorpe.spec.js
│   ├── TC07_prijavaKorisnika.spec.js
│   ├── TC08_dodavanjeUWishlist.spec.js
│   ├── TC09_uklanjanjeIzWishliste.spec.js
│   └── TC10_navigacijaKategorije.spec.js
├── screenshots/              # Screenshotovi grešaka
├── package.json
└── README.md
```

## Testni slučajevi

| TC#  | Naziv                   | Opis                                                               |
| ---- | ----------------------- | ------------------------------------------------------------------ |
| TC01 | Pretraga proizvoda      | Testira funkcionalnost pretrage sa validnim i nevalidnim pojmovima |
| TC02 | Filtriranje rezultata   | Testira sortiranje po cijeni i filtriranje po brendu               |
| TC03 | Pregled detalja         | Testira prikaz informacija, specifikacija i slika proizvoda        |
| TC04 | Dodavanje u korpu       | Testira dodavanje proizvoda u korpu                                |
| TC05 | Promjena količine (BVA) | Boundary Value Analysis testovi za količinu u korpi                |
| TC06 | Uklanjanje iz korpe     | Testira uklanjanje pojedinačnih i svih proizvoda                   |
| TC07 | Prijava korisnika       | Testira login sa validnim i nevalidnim kredencijalima              |
| TC08 | Dodavanje u wishlist    | Testira dodavanje proizvoda u listu želja                          |
| TC09 | Uklanjanje iz wishliste | Testira uklanjanje proizvoda iz liste želja                        |
| TC10 | Navigacija              | Testira navigaciju po kategorijama i breadcrumb                    |

## Preduvjeti

1. **Node.js** (v16 ili novije)
2. **Google Chrome** browser
3. **ChromeDriver** (kompatibilan sa verzijom Chrome-a)

## Instalacija

```bash
# Kloniraj ili kopiraj projekat
cd ekupi-tests

# Instaliraj dependencies
npm install
```

## Pokretanje testova

```bash
# Pokreni sve testove
npm test

# Pokreni pojedinačni test
npm run test:tc01    # Pretraga proizvoda
npm run test:tc02    # Filtriranje
npm run test:tc03    # Detalji proizvoda
npm run test:tc04    # Dodavanje u korpu
npm run test:tc05    # BVA testovi količine
npm run test:tc06    # Uklanjanje iz korpe
npm run test:tc07    # Prijava
npm run test:tc08    # Dodavanje u wishlist
npm run test:tc09    # Uklanjanje iz wishliste
npm run test:tc10    # Navigacija
```

## Konfiguracijski podaci

Testni kredencijali (definirani u `helpers/testSetup.js`):

- Email: `visevaj332@icousd.com`
- Lozinka: `SRrGciwbfg8!tnx`

## Tehnike testiranja implementirane

### 1. Boundary Value Analysis (BVA)

Implementirano u TC05 za testiranje količine proizvoda:

- Minimalna količina (1) - donja granica
- Količina 0 - ispod donje granice
- Negativne vrijednosti (-1)
- Povećanje količine (2+)

### 2. Equivalence Partitioning

Korišteno u svim testovima za podjelu ulaznih podataka na:

- Validne ulaze
- Nevalidne ulaze

### 3. Decision Table Testing

Implementirano kroz različite kombinacije uslova u testovima prijave i korpe.

## Važne napomene

1. **Relativni lokatori**: Svi testovi koriste relativne CSS selektore i XPath izraze umjesto apsolutnih putanja.

2. **Setup/Teardown**: Zajednički helper modul (`testSetup.js`) sadrži:

   - Inicijalizaciju WebDriver-a
   - Zatvaranje browser-a
   - Helper funkcije za čekanje elemenata
   - Funkcije za screenshot na grešku

3. **Asertacije**: Svaki test ima jasne `assert` provjere koje određuju prolaz/pad testa.

4. **Screenshot na grešku**: Pri svakoj grešci automatski se snima screenshot u `screenshots/` folder.

## Greške i problemi

Ako test ne prolazi, provjerite:

1. Da li je Chrome browser instaliran
2. Da li je ChromeDriver kompatibilan sa verzijom Chrome-a
3. Da li je eKupi.ba dostupan
4. Network connectivity

## Licenca

Ovaj projekat je kreiran isključivo u edukativne svrhe za potrebe seminarskog rada.
