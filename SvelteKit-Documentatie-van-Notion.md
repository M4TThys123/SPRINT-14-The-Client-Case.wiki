# Svelte x Prismic

Gebaseerd op deze [[tutorial](https://prismic.io/blog/svelte-sveltekit-tutorial)](https://[prismic.io](https://prismic.io/docs/technologies/svelte)/blog/svelte-sveltekit-tutorial), aangevuld met de documentatie van [prismic.io](https://prismic.io/docs/technologies/svelte) en de hulp en [[code](https://github.com/EmonaSantiago/lose-your-head-the-client-case)](https://github.com/EmonaSantiago/lose-your-head-the-client-case) van👨🏻‍💻Boudewijn.

### Goede bronnen

- **[[Learn Svelte Crash Course Through Project | Full Episode](https://www.youtube.com/watch?v=B2c8mG8OF1A)](https://www.youtube.com/watch?v=B2c8mG8OF1A)**
- **[[Data Fetching with new +page.js in Sveltekit](https://www.youtube.com/watch?v=g23Xz6Gm-yw&t=208s)](https://www.youtube.com/watch?v=g23Xz6Gm-yw&t=208s)**
- 

# **What is Svelte?**

Svelte is een JavaScript framework, die code compiled wat er voor zorgt dat je kleine files krijgt en snelle website.

We werken in `.svelte` file

```html
<script>
  let name = 'world';
</script>

<h1>Hello {name}!</h1>

<style>
	h1{
		color: red;
	}	
</style>
```

Svelte ziet er uit als HTML met de `<script>` en`<style>` tags erbij, maar het voegt ook syntax toe voor dynamische HTML.

# **What is SvelteKit?**

SvelteKit is een back-end framework voor Svelte. Terwijl Svelte code verwerkt die in de browser wordt uitgevoerd. **Sveltekit**  geeft een infrastructuur voor het hosten van je app, het biedt `routing`, `lay-outs`,  `genereren van statische sites`, `API-endpoints` en andere app-functies die alleen op een server kunnen worden uitgevoerd.

**Sveltekit** heeft ook super snelle `hot reloading` in dev mode.

# **Getting started with SvelteKit**

### **Setup in de terminal**

```jsx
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

# **Make a new homepage**

In SvelteKit is elke pagina een Svelte component. Svelte components kun je herkennen aan de `.svelte` extension. Pages zetten we in `~/src/routes`, en elk component in deze map is een pagina in je app.

Om te starten overschrijven we de inhoud van `~/src/routes/+page.svelte` (homepage).

# **Add interactivity**

Svelte maakt het eenvoudiger om interactie tussen JavaScript en HTML te creëren. Declareer een variabele in uw JavaScript en neem deze vervolgens op in uw HTML tussen accolades.

```html
<!-- ~/src/routes/+page.svelte -->

<script>
  let text = "Homepage";
  let p = "Paragraph";
</script>

<main>
  <div class="container">
    <h1>{text}</h1>
		<p>{p}</p>
    <input bind:value={p} />
  </div>
</main>

```

# **Set up a CMS (we'll use Prismic)**

Ga naar je [[dashboard](https://prismic.io/dashboard)](https://prismic.io/dashboard) en maak een nieuwe repo.

Maak een `Repeatable Custom Type` genaamd “**page**”. Toevoegen:

- Een `Key Text field` genaamd "**title**"
- Een `UID field` genaamd "**uid**"
- Een `Image field` genaamd "**image**"
- Een  `Rich Text field` genaamd "**content**"

![https://images.prismic.io/wroom/92474019-0d35-47cc-a327-0b09ba5db5b4_Screen+Shot+2021-03-22+at+3.34.56+PM.png?auto=compress,format](https://images.prismic.io/wroom/92474019-0d35-47cc-a327-0b09ba5db5b4_Screen+Shot+2021-03-22+at+3.34.56+PM.png?auto=compress,format)

Maak nu je eerste document aan. Geef dezewg een uid, title en content. Druk vervolgens op “*Save and Publish”.*

In een nieuw tabblad, ga naar `<your-repo-name>.prismic.io/api/v2`. Dit opent de API browser en zorgt ervoor dat je de content kan zien van de Prismic API.  Klik *Search “documents”*, en het document die je het document die je gepubliceerd heb zal je komen te zien.

# Fetch content in Svelte

### Packages

We gaan gebruik maken van twee packages om te werken met Prismic in Svelte.

- `@prismicio/client` is voor het fetching van content uit de API
- `@prismicio/helpers` is voor renderen van content in de DOM.

```html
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

# **Data Fetching with new +page.js in Sveltekit**

[[link](https://www.youtube.com/watch?v=g23Xz6Gm-yw)](https://www.youtube.com/watch?v=g23Xz6Gm-yw)

`~/src/routes/+page.js`

```java
export async function load( { data } ){
    return{
        age: 22
    }
}
```

`~/src/routes/+page.svelte`

```html
<script>
    export let data
    console.log(data)
</script>

<h1>Svelte Kit Pokedex</h1>
<p>Hoi, mijn naam is Matthijs en ik ben {data.age} </p>
```

### Werkende Pokemon code

```jsx
export async function load( { data, fetch } ){
    const response = await fetch('https://pokeapi.co/api/v2/pokemon')
    const pokemon = await response.json()
    return{
        pokemon
    }
}
```

# Static

## Stylesheet

Je maakt een `style.css` file aan in de `static` map.

 `~/static/style.css`

En de `app.html` link je deze file.

```html
<link rel="stylesheet" href="%sveltekit.assets%/style.css" />
```

## Images

Je maakt een `images` folder aan in de `static` map.

 `~/static/images`