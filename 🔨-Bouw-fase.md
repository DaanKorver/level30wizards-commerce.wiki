Tijdens het bouwen ben ik begonnen met het initialiseren van een `Hydrogen` project. Omdat ik hiervoor nog veel setup moest doen ben ik daar mee begonnen. Hiervoor moest ik de zowel de `Hydrogen` docs als de docs van `Remix` gebruiken (omdat `Hydrogen` op `Remix` is gebouwd). Dit was iets wat ik al vervelend vond omdat ik constant moest wisselen van documentatie.

## Frustraties 🫠
Ik ben begonnen met het setupen van de CSS strategie. Hiervoor ging ik native CSS gebruiken doormiddel van CSS modules. Hiervoor had ik ook nog het idee om PostCSS te gebruiken zodat ik gebruik kon maken van de nieuwste CSS features (zoals nesting) en andere coole plugins. Helaas ging het niet allemaal zo soepel. PostCSS gaf veel problemen omdat het gewoon niet fijn werkte met `Remix`. Hierdoor is het niet gelukt om PostCSS te gebruiken en dit zorgde aan mijn kant al voor frustraties. Daarnaast was het inladen van CSS onnodig complex en gaf dit alleen maar meer frustaties. Ik moest voor ieder component de CSS appart exporteren tot page level zodat je per page alleen de CSS gebruikt die nodig is voor ieder component.

Voorbeeld:

Deze export word gedaan op component level. Er wordt een export gedaan van de styles. Nu is dit niet zo erg als je 1 laag die zit. Maar als een component 5 lagen diep zit, dan word het al gauw een zooitje.
```js
/* Voorbeeld component */
import styles from './Example.css';

export const links = () => [{rel: 'stylesheet', href: styles}];
```

Dit moet dan weer op page level ook worden gedaan zodat de CSS daadwerkelijk ge-inject wordt op de pagina.

```js
import { Foo, links as FooLinks } from '@components/Foo'
import { Bar, links as BarLinks } from '@components/Bar'

export const links: LinksFunction = () => {
  return [
    ...FooLinks(),
    ...BarLinks(),
  ];
};

export default function Index() {
  return (
    <>
      <Foo/>
      <Bar/>
    </>
  )
}
```

### Hosting 🪿
Een simple "click-to-deploy" zat er voor Hydrogen niet in als er met Vercel gehost moet worden. Hydrogen werkt goed samen als je gebruik kan maken van Oxygen, de hosting van shopify. Maar aangezien Vercel veel uitgebreider is en beschikt over Serverless functies gaat daar mijn persoonlijke voorkeur naar uit. Helaas ging het niet zo soepel dus was het voor nu geen optie. 

## Overstap 🦿
Na een paar weken kwam ik er toch al snel achter dat ik `Hydrogen` **niet** fijn vond werken als framework en heb daarom de keuze gemaakt om over te stappen naar `Next.js`. Doormiddel van de `@shopify/hydrogen-react` package kon ik nog steeds de handige hooks en componenten gebruiken die hydrogen sterker maken maar kan ik alle voordelen van `Next` ook gebruiken. Dit maakt het gebruiken van PostCSS ook een stuk makkelijker en kan ik met een klik op de knop gebruik maken van de hosting van Vercel!

Daarom heb ik 1 dag genomen om hiervoor alles over te zetten naar next en alles werkend te krijgen op github.

## Data fetching :books: 
Voor de webshop maakt ik gebruik van Static Site Generation. Dit zorgt ervoor dat HTML wordt gegenereerd tijdens build time. Hier worden dan ook de nodige queries gedaan naar Shopify om de data op te halen. Om dit zo mooi mogelijk te laten gebeuren heb ik een stukje code geschreven die dit zo net mogelijk doet.
```js
export const getStaticProps: GetStaticProps = async ({
  params
}) => {
  try {
    const layoutQuery = nextClient.getLayout()
    const productQuery = nextClient.getProductByHandle({
      handle: params?.slug as string,
    })
    const [layout, product] = await Promise.allSettled([
      layoutQuery,
      productQuery,
    ])
    return {
      props: {
        layout: (layout as PromiseFulfilledResult < GetLayoutQuery > ).value,
        product: (product as PromiseFulfilledResult < GetProductByHandleQuery > ).value.productByHandle,
      },
    }
  } catch (error) {
    return {
      notFound: true,
    }
  }
}
```

Ik maak hier gebruik van Promise.allSetled. Hiermee kan je meerdere promises in 1x afhandelen. Wanneer er 1 promise rejected is, wordt het catch-block getriggered en krijg je een error.

### Shopify react package :shopping_cart: 
Omdat ik gebruik maakt van React heeft Shopify een speciale package voor het maken van sites. Deze package komt met veel handige hooks. Een voorbeeld hiervan is `useCart()`. Deze hook helpt met het maken van een cart, dit scheelt heel veel code schrijven.

```js
export function CartDrawer(props: CartDrawerProps) {
  const { lines } = useCart()
  // Rest of component logic ...

  return (
    //Other markup
    {lines?.length ? (
      <>
        {lines.map(line => (
          <CartEntry key={line?.id} item={line as CartLine} />
        ))}
      </>
    ) : null}
  )
}
//Other markup
```

