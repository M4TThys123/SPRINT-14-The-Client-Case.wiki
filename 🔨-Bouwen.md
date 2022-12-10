Bouwen - bijvoorbeeld: toepassen van webtechnologie (HTML, CSS, JS), gebruik van tooling, werken volgens conventies en wetgeving, documenteren en bijhouden van een changelog.

# Afhandelen van [🛑 Issues](https://github.com/M4TThys123/SPRINT-14-The-Client-Case/issues)
## [#4](https://github.com/M4TThys123/SPRINT-14-The-Client-Case/issues/4) Create `custom types` in Prismic.io 

Ik heb een `single type` gemaakt voor de homepage en een `repeatable type` voor de paragrafen. 
![Schermafbeelding 2022-11-11 om 01 37 03](https://user-images.githubusercontent.com/70703948/201235105-5c95a634-95b7-4c22-bb1e-ebfc808d170b.png)

### 🏠 Homepage
![Schermafbeelding 2022-11-11 om 01 41 36](https://user-images.githubusercontent.com/70703948/201235644-fa7cc017-4468-48af-bbba-77effaafa8a2.png)

### ⚡️ Paragrafen
![Schermafbeelding 2022-11-11 om 01 40 41](https://user-images.githubusercontent.com/70703948/201235494-d87bc4ed-4557-4bb5-a6e6-44b8b4f5a4a6.png)


## [#5](https://github.com/M4TThys123/SPRINT-14-The-Client-Case/issues/5) Create homepage in Prismic.io 🏠
Vervolgens ben ik de `homepage` gaan invullen met mijn data.
<img width="962" alt="Schermafbeelding 2022-11-16 om 13 00 41" src="https://user-images.githubusercontent.com/70703948/202175450-8aedb445-3b67-4609-a3af-8e223abc3707.png">
Hier zie je dat ik de placeholders heb gevuld met de content. 

## [#7](https://github.com/M4TThys123/SPRINT-14-The-Client-Case/issues/7) Create paragraaf documents in Prismic.io ⚡️
Daarna ben ik de `docs` gaan invullen met mijn data.
<img width="962" alt="Schermafbeelding 2022-11-16 om 13 04 52" src="https://user-images.githubusercontent.com/70703948/202176274-d6f078ac-a897-4ec1-a2a1-5cc1dc3f99c0.png">
Hier zie je weer dat ik de placeholders heb gevuld met de content. 

## [#8](https://github.com/M4TThys123/SPRINT-14-The-Client-Case/issues/8) Create a SvetleKit Application
### **Setup in de terminal**
```bash
npm create svelte@latest my-app
```

### Selecteer de map en installeer  de dependencies
```bash
npm install
```

### Run de app in dev mode
```bash
npm run dev
```
Nu kun je de app openen in je browser [http://localhost:5173/](http://localhost:5173/)
### Make a new homepage

In SvelteKit is elke pagina een Svelte component. Svelte components kun je herkennen aan de `.svelte` extension. Pages zetten we in `~/src/routes`, en elk component in deze map is een pagina in je app.

Om te starten overschrijven we de inhoud van `~/src/routes/+page.svelte` (homepage).

## [#9](https://github.com/M4TThys123/SPRINT-14-The-Client-Case/issues/9) Make a SvetleKit - Primsic.io connection
We gaan gebruik maken van twee packages om te werken met Prismic in Svelte.
- `@prismicio/client` is voor het fetching van content uit de API
```css
npm install -D @prismicio/client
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

## [#10](https://github.com/M4TThys123/SPRINT-14-The-Client-Case/issues/10) Fetch Prismic.io data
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

## [#11](https://github.com/M4TThys123/SPRINT-14-The-Client-Case/issues/11) Render basic Prismic.io data in Sveltekit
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

## [#13](https://github.com/M4TThys123/SPRINT-14-The-Client-Case/issues/13) Render data using @primicio/helpers package
```Javascript
import * as prismicH from "@prismicio/helpers";
const humanity = 5; //1.1
const arrHumanity = data.documents[humanity].data;
```

```HTML
<section>
  <span>{arrHumanity.hoofdstuk}</span>
  <h2>Werkt nog niet</h2>
  <div>
    {@html prismicH.asHTML(arrHumanity.content)}
  </div>
</section>
```

## [#22](https://github.com/M4TThys123/SPRINT-14-The-Client-Case/issues/22) Change nav buttons to images
Je maakt een `images` folder aan in de `static` map.

 `~/static/images`

```html
<img src="images/nav_element1.png" alt="">
```
## [#23](https://github.com/M4TThys123/SPRINT-14-The-Client-Case/issues/23) Put all CSS in a global.css file
Je maakt een `style.css` file aan in de `static` map.
 `~/static/style.css`

En de `app.html` link je deze file.
```html
<link rel="stylesheet" href="%sveltekit.assets%/style.css" />
```
# `SideNavigaiton`
Als eerste heb ik mijn schetsen en XD Prototype nagemaakt. Vervolgens heb ik statische links toegevoegd. De `CSS` en `HTML` was klaar, maar ik het lukt mij niet om `JavaScript werkend te krijgen. De oorzaak hiervan was dat ik werkt met 3 components die niet met elkaar kunnen communiceren. Ik wist nog niet hoe ik deze error kon fixen, dus ben ik terug gegaan naar mijn 2e cycle door de DLC. 

Hiervoor heb ik ik nieuwe schetsen gemaakt, die zie je hier. Ik ben gaan bouwen in een aparte repo.
* [✏️ Nieuw schetsen nav](https://github.com/M4TThys123/SPRINT-14-The-Client-Case/wiki/%F0%9F%8E%A8-Ontwerpen#2e-itteratie)

## [#24](https://github.com/M4TThys123/SPRINT-14-The-Client-Case/issues/24) Merge svelte-navigation and the project
Ik heb gewerkt in een aparte git repo, om te testen. Ik ben begonnen met het herschrijven van de code.
<br>
* [📁 Svelte-Navigation](https://github.com/M4TThys123/Svelte-Nagivation)  
* [🌐 Live Versie](https://svelte-nagivation.vercel.app/v4) </br>
* [♻️ Merged & refactored code from Svelte-Navigation #24 ](https://github.com/M4TThys123/SPRINT-14-The-Client-Case/commit/c8cf89e144e21788eb37604e075ae8df6992a8b3) `Commit` 

### Versie 1 & 2
![V1-2](https://user-images.githubusercontent.com/70703948/202316393-e32327d9-5b3e-4a76-ba6c-d2a0b97e8a59.png)

- In v1 heb ik een `sidenav` gebouwd,  `sidenav-animatie` ontworpen en een `toggle sidenav` functie schreven.
```html
  <button class="closebtn" on:click={handleNav}>&times;</button>
```
```css
  .pushMainToRight {
    position: absolute;
    transform: translate3d(472px, 0, 0);
  }

  .open {
    width: 472px; 
  }
```
```JavaScript
let navOpen = false;

function handleNav() {
    navOpen = !navOpen;
  }
```

- In v2 heb ik een `array` gemaakt waar alle paragrafen van hoofdstuk 1 in staan.
```JavaScript
  const hoofdstuk1 = [
    {
      id: 1.1,
      name: "1.1 Humanity-centered digital designers",
      route: "/v2",
      hoofdstuk: 1,
      apiId: 5
    },
]
```


### Versie 3 & 4
![V3-4](https://user-images.githubusercontent.com/70703948/202316723-08c88ff5-3652-42f7-8100-798ef56c8115.png)

- In v3 heb ik hoofdstuk `buttons` met een `on:click` functie.
```html
    <button on:click={navButtonEen}>H1</button>
```
```javascript
  function navButtonEen(){
    console.log(`de nav verandert naar h1`)
    navHoofdstuk = hoofdstuk1
  }
```
- In v4 heb ik een heb ik een SvelteKit `{#each}` loop geschreven die de nav array gebruikt om dynamisch 
```html
  {#each navHoofdstuk as paragraaf}
    <li class:nav__item--active={$page.url.pathname === paragraaf.route}>
      <a
        href={paragraaf.route}
        class:nav__link--active={$page.url.pathname === paragraaf.route}
      >
        {paragraaf.name}
      </a>
    </li>
  {/each}
```
### Versie 5 & 6
![V5-6](https://user-images.githubusercontent.com/70703948/202316796-d717a285-743d-481b-b6d4-4de0538d3e27.png)

- In v5 heb een active class gemaakt voor de de hoofdstuk buttons
```svelte
    <button on:click={navButtonEen} class:button__active={navHoofdstuk == hoofdstuk1}>H1</button>
```
- In de finished versie heb ik alle code van de versies samengevoegd en aangepast aan de code van de main repo. Zodat ik alleen maar deze code kan pasten.


[⚙️ Intergreerfase](https://github.com/M4TThys123/SPRINT-14-The-Client-Case/wiki/%E2%9A%99%EF%B8%8F-Integreren)
