# Teknisk dokumentation – [2. Semester Eksamen]

## Om projektet

Dette projekt er vores tekniske løsning af vores re-design af Østerbro Dyrehandel, i forbindelse med af vores 2. Semester eksamensprojekt.
Vi har kodet vores løsning i Astro, med både statiske og dynamiske sider, der henter data fra vores API tables i Supabase.

Sitet består af flere sider, hvor brugeren kan:
Sitet består af de samme sider som vist i vores prototype, inklusivt alle dynamiske dyre-kategori undersider. På tværs af siderne kan brugeren bl.a:

- Læse om de dyr butikken ofte forhandler
- Se (og pause) videoer
- finde information om Ofte stillede spørgsmål
- udfylde en formular

## Links

- GitHub repository: [[CertifiedRat/2sem_eksamen](https://github.com/CertifiedRat/2sem_eksamen)]
- Netlify: [[2semester-eksamen](https://2semester-eksamen.netlify.app/)]
- Figma: [[Figma Design](https://www.figma.com/design/oUApvBAND9ZNOD1WxaeT7R/Team-3---Eksamen?node-id=81-35&t=reOAwMgUS4YCj0x0-1)] [[Figma Figjam](https://www.figma.com/board/yKHYo2dSmyrvADGOnkafSe/Eksamens-rodekasse?node-id=0-1&t=eBSp7Ws7mphLd99Y-1)]

---

## Projektstruktur

Projektet er opdelt i astro og css filer, under src.

```
2sem_eksamen/
    ├── .astro/
    ├── .vscode/
    ├── node_modules/
    ├── public/
    │   └── (favicon og video filer)
    ├──src/
    │   ├── assets/
    │   │   └── (billede filer)
    │   ├── components/
    │   │   ├── Footer.astro
    │   │   ├── Header.astro
    │   │   ├── InfoBanner.astro
    │   │   └── Readmore.astro
    │   ├── layouts/
    │   │   └── Layout.astro
    │   ├── pages/
    │   │   ├── dyr-undersider/
    │   │   │   ├── [singlepage].astro
    │   │   │   └── fisk.astro
    │   │   ├── dyr.astro
    │   │   ├── index.astro
    │   │   ├── kontakt.astro
    │   │   ├── pasning.astro
    │   │   └── produkter.astro
    │   └── styles/
    │       ├── custom.css
    │       └── global.css
    ├── .gitignore
    ├── AGENTS.md
    ├── astro.config.mjs
    ├── package-lock.json
    ├── package.json
    ├── README.md
    └── tsconfig.json
```

### Filbeskrivelser

**assets/** - (mappe til vores lokale billeder, logo og andet grafik)

**components/** - (mappe til vores komponenter)

- **Header.astro** - header menu og styling i lokal css, og lokalt js script.
- **Footer.astro** - footer menu og styling i lokal css.
- **InfoBanner.astro** - banner med kontakt informationer, adresse og åbningstider.
- **Readmore.astro** - "Læs mere" accordion og info box til dynamiske undersider.

**layouts/** (side layout)

- **Layout.astro** - Generelt HTML med astro prop til sidens titel.

**pages/** (sider)

- **index.astro** – forsiden
- **pasning.astro** – viser bur dimensioner i et grid, og en accordion med FAQ
- **kontakt.astro** – viser kontakt info og en kontaktformular
- **produkter.astro** – viser brands forhandlet af butikken, hentet fra supabase API
- **dyr.astro** - oversigt og links til dyre undersider
- **dyr-undersider/**
- - **[singlepage].astro** – dynamisk side og indhold, hentet fra supabase API (4 sider)
- - **fisk.astro** – dynamisk indhold, hentet fra supabase API

**styles/** (globale stylesheets)

- **custom.css** - vores farver i alle lysstyrker, som variabler
- **global.css** - global styling

---

```diff
- Alt indhold herfra og ned er udarbejdet med AI (Gemini) som sparring, grundet tidsmangel.
```

---

## Hvordan koden fungerer

Vi har bygget sitet i Astro, hvor hver side og komponent indeholder sin egen frontmatter-logik (`---`), HTML-struktur, lokal `<style>` og eventuelle client-side `<script>`-tags.

Til dyrekategorierne bruger vi Astros `getStaticPaths()` til at generere de 4 undersider dynamisk ud fra én enkelt skabelon.

**Flow:**

1. Astro henter alle rækker fra `animals`-tabellen i Supabase ved build-time.
2. De unikke kategorier udtrækkes med `new Set()`.
3. Hver kategori oprettes som en dynamisk route (`params: { singlepage: category }`) og modtager sine tilhørende dyr som `props`.
4. Siden renderer kategoriens introduktion samt alle dyr via komponenten `Readmore.astro`.

### Oversigter og navigation (`index.astro`, `dyr.astro`, `produkter.astro`, `Header.astro`)

- **Header.astro:** Henter kategorierne fra `animals`-tabellen for automatisk at bygge dropdown-menuen under "Vores dyr", og bruger client-side JavaScript til at åbne/lukke burgermenu og dropdown.
- **index.astro & dyr.astro:** Henter `animals` (og på forsiden de første 6 `brands` via `?limit=6`) og filtrerer kategorikortene ved hjælp af `existingCategories.has(category)`, så kun aktive kategorier vises.
- **produkter.astro:** Henter alle logoer og navne fra `brands`-tabellen og viser dem i et responsivt CSS-grid.

### Kontaktformular (`kontakt.astro`)

Formularen er sat op med `data-netlify="true"` samt et skjult `_honey`-felt mod spam. Et client-side `<script>` fanger `submit`-eventet, pakker felterne med `new FormData(form)` og sender dem asynkront med `fetch()`, hvorefter brugeren får vist en grøn succes- eller rød fejlbesked i `#formResponse`.

---

## Navngivning

Vi har navngivet vores filer, komponenter, variabler og CSS classes, så de er tydelige og selvforklarende som muligt

- **Astro-komponenter:** PascalCase (`Header.astro`, `Footer.astro`, `InfoBanner.astro`, `Readmore.astro`).
- **Sider:** små bogstaver (`index.astro`, `dyr.astro`, `pasning.astro`, `produkter.astro`, `kontakt.astro`) samt dynamisk route `[singlepage].astro`.
- **JavaScript-konstanter:** camelCase (f.eks. `animalsData`, `brandsData`, `categoryCards`, `existingCategories`, `contactForm`).
- **CSS-variabler & classes:** Beskrivende navne i `custom.css` (f.eks. `--color-green950`, `--color-light`) samt layoutklasser som `.grid1-1` og `.desktop2-3`.

---

## Kommentarer i koden

Vi har primært kommenteret de steder i koden, hvor det har hjulpet os at beskrive processer step-by-step, for at styrke vores egen forståelse..
Fx ved filtrering af kategorier fra Supabase, håndtering af formular-fetch og event listeners i menuen.

**Eksempel:**

```js
// Henter data fra animals-tabellen i Supabase og finder unikke kategorier
const response = await fetch(url + tabel, options);
const animals = await response.json();

const categories = [...new Set(animals.map((animal) => animal.category))];
```

---

## Data og JSON-struktur

Vi henter data fra to tabeller i Supabase REST API i JSON-format: `animals` og `brands`.

**Et objekt fra `animals`-tabellen indeholder følgende felter:**

```json
{
  "category": "Gnavere & Kaniner",
  "cat_desc": "Beskrivelse af dyrekategorien...",
  "video": "/video.mp4",
  "name": "Marsvin",
  "desc_short": "Kort introduktion til arten...",
  "desc_long": "Uddybende pasningsvejledning...",
  "img": "billede-url.webp",
  "credit": "Fotograf / kilde"
}
```

### Felter vi bruger

**Fra `animals`-tabellen:**

- **category** – bruges til URL-parameter (`[singlepage]`), filtrering og dropdown-menu
- **cat_desc** & **video** – vises i intro-sektionen på kategoriens underside
- **name**, **desc_short**, **desc_long**, **img** & **credit** – sendes som props til `Readmore.astro`-komponenten for hvert dyr

**Fra `brands`-tabellen:**

- **brandname** – bruges til dynamisk `alt`-tekst på logoerne
- **img** – URL til brandets logo

---

## Formular og validering

I `kontakt.astro` har vi lavet en kontaktformular med både HTML-validering, moderne CSS-fejlvisning og JavaScript-håndtering.

**Validering:**

- `required` – på navn, e-mail, emne og besked
- `type="email"` – validerer gyldigt e-mailformat
- **CSS `:has(:user-invalid)`** – markerer ugyldige felter med rød kant og viser en brugerdefineret fejlbesked (`.error-message`) efter brugeren har trykket send uden at udfylde de påkrævede felter
- **Spam-beskyttelse** – skjult honeypot-felt (`name="_honey"`)

---

## Git og branches

Vi har brugt GitHub til versionsstyring og samarbejde. Vi har arbejdet på separate branches for at undgå merge-konflikter, mens vi kodede forskellige sider og komponenter.

### Workflow

1. Opret en ny branch ud fra `main`
2. Kod og test komponenten eller siden lokalt
3. Commit ændringer med beskrivende beskeder
4. Push til GitHub og merge til `main`, når funktionen er testet og virker

---

## Bæredygtighed

Vi har arbejdet med digital bæredygtighed og performance for at holde sidens datamængde nede.

**Tiltag:**

- **Static Site Generation (SSG):** Astro bygger siderne til statisk HTML og CSS ved build-time uden tunge JavaScript-frameworks.
- **Billedoptimering:** Vi bruger Astros indbyggede `<Image />`-komponent og `.webp`-format til lokale billeder, ikoner og logoer.
- **Komponentgenbrug:** `Layout.astro`, `Header.astro`, `Footer.astro`, `InfoBanner.astro` og `Readmore.astro` genbruges på tværs af sitet.
- **Nativ HTML-interaktivitet:** På `pasning.astro` bruger vi semantiske `<details>`- og `<summary>`-tags til FAQ-accordions i stedet for JavaScript.

---

## Udfordringer undervejs

Under udviklingen stødte vi på en del udfordringer, bl.a med at filtrere og mappe data fra Supabase korrekt til de dynamiske routes. Vi havde også udfordringer med at fjerne browserens standard fejlbesked, fra vores kontaktformular, på trods af at bruge `event.preventDefault()`, som vist i undervisningen.

**Løsninger:**

- Brug af `console.log()` til at inspicere arrays og objekter fra Supabase
- Brug af `new Set()` til at undgå dubletter af dyrekategorier
- Mere tid til at teste `event.preventDefault()`?

---

## Mulige forbedringer

Hvis vi skulle arbejde videre med projektet, kunne vi forbedre det ved at tilføje:

- Færdigudvikling af `fisk.astro` med dynamisk fiskeliste fra Supabase, inkl. en øge- og filtreringsfunktion
- Oprydning af de midlertidige statiske links på `dyr.astro`, så alle kategorikort styres 100 % fra Supabase
- Planlægge vores Supabase tables bedre, baseret på hvilket indhold vi skal hente, og hvor det skal vises.

---

## Gruppemedlemmer

- Laura Sandra Tagholm Hansen
- Johanne Hagsten Staal
- Nikoline Bønnelykke
- Caroline Lydom
