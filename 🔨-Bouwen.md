# Afhandelen van [Issues](https://github.com/M4TThys123/SPRINT-13-Profile-Card/issues)
## [#2](https://github.com/M4TThys123/SPRINT-13-Profile-Card/issues/2) Create a custom type in Primsic.io
Ik heb een single custom type aan gemaakt in ```Prismic.io```

![](https://github.com/M4TThys123/SPRINT-13-Profile-Card/blob/main/src/afb/docs/%232.png)
Hier ze je placeholders van de data die ik ga invoeren.

![](https://github.com/M4TThys123/SPRINT-13-Profile-Card/blob/main/src/afb/docs/%232.1.png)
Het maken van deze opzet eigenlijk vrij eenvoudig, echter heb ik er wel 3x over gedaan voordat ik wist welke data types ik nodig had.


## [#3](https://github.com/M4TThys123/SPRINT-13-Profile-Card/issues/3) Create a document in Prismic.io
Vervolgens ben ik het ```document``` gaan invullen met mijn data.

![](https://github.com/M4TThys123/SPRINT-13-Profile-Card/blob/main/src/afb/docs/%233.png)
Hier zie je dat ik de placeholder heb gevult met de data. Deze heb ik vervolgens gepubliceert op ```Prismic.io``` en dan is deze klaar om te fetchen via ```Svelte```

![](https://github.com/M4TThys123/SPRINT-13-Profile-Card/blob/main/src/afb/docs/%233.1.png)
Hier zie je de data die de ```API``` terug geeft.

## [#4](https://github.com/M4TThys123/SPRINT-13-Profile-Card/issues/4) Create a Sveltekit app
### **Setup in de terminal**
```css
npm create svelte@latest my-app
```

### Selecteer de map en installeer  de dependencies
```css
npm install
```

### Run de app in dev mode
```css
npm run dev
```
Nu kun je de app openen in je browser [http://localhost:5173/](http://localhost:5173/)
### Make a new homepage

In SvelteKit is elke pagina een Svelte component. Svelte components kun je herkennen aan de `.svelte` extension. Pages zetten we in `~/src/routes`, en elk component in deze map is een pagina in je app.

Om te starten overschrijven we de inhoud van `~/src/routes/+page.svelte` (homepage).

## [#5](https://github.com/M4TThys123/SPRINT-13-Profile-Card/issues/5) Make a SvetleKit - Primsic.io connection
We gaan gebruik maken van twee packages om te werken met Prismic in Svelte.
- `@prismicio/client` is voor het fetching van content uit de API
```css
npm install -D @prismicio/client @prismicio/helpers
```

### prismicClient.js

Maak vervolgens een nieuwe directory in `/src`, in `/vendors` genaamd `/lib`. Daarin maak je een nieuwe file genaamd `prismicClient.js`, en plak deze code:

`~/src/lib/vendors/prismicClient.js`

```jsx
import * as prismic from '@prismicio/client'

// Update your repository name here
const repositoryName = ''

const createClient = (params) => {
  const client = prismic.createClient(repositoryName, params)

  return client
}

export default createClient
```



Het `prismicClient.js` file zorgt er voor dat je instellingen kunt meegeven voor je Prismic API connection.

## [#6](https://github.com/M4TThys123/SPRINT-13-Profile-Card/issues/6) Fetch Prismic.io data
### +page.js

Nu gaan we een endpoint maken om content te fetchen van de repo. Maak het bestand `+page.js`, en plak deze code:

`~/src/routes/+page.js`

```jsx
import createClient from '$lib/prismicio'

export async function get({ fetch }) {
  const client = createClient({ fetch })
  const document = await client.getByUID('page', 'homepage')

  if (document)
    return {
      body: {
        document,
      },
    }

  return {
    status: 404,
  }
}
```

Deze endpoint heet +`Page.js`. Deze queriet de API voor een homepage component. Als het een document vind, geeft het deze terug. Anders geeft het een error.

### +page.svelte

Nu gaan de raw API response ophalen d.m.v. `stringify` om te kijken of de api goed verbonden is. Dot gaan we doen in  `+page.svelte`

```html
<script>
  export let data;
</script>

<main>
  <div class="container">
    <h1>Homepage</h1>
    <pre>{JSON.stringify(data.documents, null, 2)}</pre>
  </div>
</main>
```

![](https://github.com/M4TThys123/SPRINT-13-Profile-Card/blob/main/src/afb/docs/%236.png)
Op deze img zie je dat ik data gefetcht heb uit de prismic API.

## [#7](https://github.com/M4TThys123/SPRINT-13-Profile-Card/issues/7) Style website in CSS

![](https://github.com/M4TThys123/SPRINT-13-Profile-Card/blob/main/src/afb/docs/%237.png)

## [#8](https://github.com/M4TThys123/SPRINT-13-Profile-Card/issues/8) Render Prismic.io data in SvelteKit
![](https://github.com/M4TThys123/SPRINT-13-Profile-Card/blob/main/src/afb/docs/%238.png)


[⚙️ Intergreren](https://github.com/M4TThys123/SPRINT-13-Profile-Card/wiki/%E2%9A%99%EF%B8%8F-Integreren)