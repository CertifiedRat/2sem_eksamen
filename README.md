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

## Hvordan koden fungerer

Vi har opdelt JavaScript, så hver side har sin egen fil.

### index.js

Bruges på forsiden.
Her bliver indhold vist dynamisk, fx links eller kategorier.

### recipelist.js

Henter data fra Rest API'et og viser en liste med opskrifter på siden.

**Flow:**

1. Siden loader
2. JavaScript kører
3. Data hentes fra Rest API
4. Data bliver gennemgået med loop
5. HTML bliver indsat i DOM'en
6. Brugeren kan klikke på en opskrift

### recipedetails.js

Bruges til detaljesiden. Den læser et id fra URL'en og henter derefter den rigtige opskrift fra Rest API'et.

Det gør det muligt at genbruge den samme HTML-side til mange opskrifter. I stedet for at lave én side per opskrift, bruger vi ét id i URL'en til at vise det rigtige indhold.

### form.js

Styrer formularen og validering af inputfelter.

Denne fil bruges til at sikre, at brugeren udfylder formularen korrekt. Det gør formularen mere brugervenlig og mindsker fejl.

---

## Navngivning

Vi har navngivet vores filer, variabler og funktioner så de så tydeligt som muligt er selvforklarende.

### Eksempler på variabler

```javascript
const recipeContainer;
const recipeId;
const selectedCategory;
```

### Eksempler på funktioner

```javascript
fetchRecipes();
showRecipes();
showRecipeDetails();
validateForm();
```

Vi har brugt camelCase i JavaScript, fordi det gør koden mere ensartet og lettere at læse.

---

## Kommentarer i koden

Vi har kommenteret de steder i koden, hvor det giver mening.
Fx ved funktioner, fetch-kald og steder hvor der sker DOM-manipulation.

**Eksempel:**

```javascript
// Henter opskrifter fra Rest API'et
async function fetchRecipes() {
  const res = await fetch(apiURL);
  const data = await res.json();
  return data.recipes;
}
```

Vi har prøvet ikke at skrive kommentarer til helt åbenlyse ting, men kun dér hvor det hjælper forståelsen.

---

## Data og JSON-struktur

Vi henter data fra et API i JSON-format.

**Et objekt kan fx se sådan ud:**

```json
{
  "id": 1,
  "title": "Opskriftsnavn",
  "description": "Kort beskrivelse",
  "category": "dessert",
  "cookTime": 45,
  "servings": 4,
  "thumbnail": "billede.jpg"
}
```

### Felter vi bruger

- **id** – bruges til at sende brugeren videre til detaljesiden
- **title** – opskriftsnavn
- **description** – beskrivelse af opskriften
- **category** – opskriftkategori (fx dessert, hovedret, forret)
- **cookTime** – tilberedningstid i minutter
- **servings** – antal portioner
- **thumbnail** – opskriftsbillede

---

## Formular og validering

Vi har lavet en formular, hvor brugeren kan indtaste oplysninger.

**HTML-validering:**

- `required` – feltet skal udfyldes
- `type="email"` – validerer email-format
- `type="number"` – accepterer kun tal

Det sikrer, at brugeren ikke kan sende formularen, hvis felterne ikke er udfyldt korrekt.

---

## Git og branches

Vi har brugt GitHub til at samarbejde om projektet.

Vi har arbejdet med branches, så vi ikke sad og ændrede i det samme på samme tid.

Vi navngav branchene med feature først og navnet på den, der lavede branchen til sidst.

### Eksempler på branches

- `feature-forside-steen`
- `feature-opskriftsliste-peter`
- `feature-detaljeside-karsten`
- `feature-formular-pia`

### Workflow

1. Lave en branch med feature-navn og eget navn til sidst
2. Kode en feature
3. Committe ændringer
4. Pushe til GitHub
5. Merge til main når det virkede

Det gjorde det nemmere at holde styr på, hvem der lavede hvad.

---

## Bæredygtighed

Vi har tænkt bæredygtighed ind i projektet ved at holde page weight under 250 kb samt en enkel informationasarkitektur.

**Tiltag:**

- Ingen videoer
- Ingen tunge frameworks
- Genbruge af kode
- Optimerede billeder

---

## Udfordringer undervejs

En af vores udfordringer var at få data fra Rest API’et vist korrekt på siderne.
Det var også lidt svært at få id med videre i URL’en til detaljesiden.

**Løsninger:**

- Console.logge data undervejs
- Teste fetch-kald separat
- Bruge URLSearchParams
- Dele opgaverne mere tydeligt i gruppen

---

## Mulige forbedringer

Hvis vi skulle arbejde videre med projektet, kunne vi forbedre det ved at tilføje:

- Søgefunktion
- Error handling
- Loading state

---

## Gruppemedlemmer

- Steen I. Sko
- Peter Pedal
- Karsten Lange Løgstrup
- Pia Planlægger

# Astro Starter Kit: Minimal

```sh
npm create astro@latest -- --template minimal
```

> 🧑‍🚀 **Seasoned astronaut?** Delete this file. Have fun!

## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
/
├── public/
├── src/
│   └── pages/
│       └── index.astro
└── package.json
```

Astro looks for `.astro` or `.md` files in the `src/pages/` directory. Each page is exposed as a route based on its file name.

There's nothing special about `src/components/`, but that's where we like to put any Astro/React/Vue/Svelte/Preact components.

Any static assets, like images, can be placed in the `public/` directory.

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).
