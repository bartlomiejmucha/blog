Blog:
- [X] favicon
- [X] google analytics
- [X] sitemapa
- [X] RSS
- [X] url bez .html
- [X] formatowanie tabelek
- [X] konfiguracja domeny i urla do RSS
- [X] wywalić rok/miesiac/dzien z urla
- [X] deploy do GitHub Pages
- [X] porównac wizualnie tresc artykułow ze starego bloga z nowym
- [X] redirecty (not needed)
- [X] 404 page?
- [X] cookiebot
- [X] zescrabować (zapisac w htmlu na dysku) starego bloga w calosci, jajkims toolem, web scrapperem czy jak to sie zwie
- [X] skopiować z hostingu webio folder wwwroot
- [X] zastopować website na webio
- [] usunąc konta FTP

Duchowa Inspiracja: 
- [X] skopiowac z hostingu duchowa inspiracje
- [] uruchomić duchowąinspirację i zescrabować
- [] zapisac artykuły do markdowna

Dodatkowo:
- [] seria msbuild, info w kazdym artykule na początku
- [] linki do stron z tagami
- [] licznik postów przy danym tagu np. Sitecore (21)
- [] stronicowanie (po 10 artykułów)


Artykuły:
- [] nagrać widea do artykułów z msbuilda
- [] napisanie artykułu o tym, że przeniosłem się na jekylla
- [] nagranie wideo o tym jak przenieść się na jekyll from scratch
- [] nauczenie się może bootstrapa i przepisanie layoutu (wtedy tytuł i skrót by był brany z markdowna, jako tag H1, i do <!-- exceprt -->, dzięki czemu skrót również byłby formtowany, np. inline tekst teraz nie działa)
- [] VIDEO: How to configure local development environment step by step
- [] VIDEO: How to set up Build & Release pipelines on VSTS step by step (the easiest way)
- [] How to extend MSDeploy with custom providers for Unicorn and Transform Files
- [] VIDEO: How to set up Build & Release pipelines on VSTS step by step (to generate WDP package, apply transform files and sync unicorn by MSDeploy)
- [] Helix Publishing Pipeline by Richard Szalay
- [] Traefik: how it works with Docker and Sitecore (Traefik labels, routing and services)
- [] Sitecore JSS: SSG vs SSR, what issues we might face if we choose SSG (review the JSS documentation page by page)
  - display name routing does not work with SSG: https://doc.sitecore.com/xp/en/developers/hd/23/sitecore-headless-development/routing-and-page-composition-in-jss-next-js-apps.html
  - Sitecore Forms need REST + SSR (see the Forms article below)
- [] How to use Sitecore Forms in a Next.js JSS app on a Headless SXA site (follow-up to the 2026-12-14 article)
  - docs: walkthrough https://doc.sitecore.com/xp/en/developers/hd/23/sitecore-headless-development/walkthrough--using-a-sitecore-form-in-jss-applications.html and Next.js page https://doc.sitecore.com/xp/en/developers/hd/23/sitecore-headless-development/implement-a-sitecore-form-in-a-jss-next-js-app.html
  - don't run `jss deploy component Form` on SXA (overwrites JSS Layout Placeholders, pages render empty - covered in "jss deploy or not?", link to it); create the JSON rendering by hand: Datasource location `/sitecore/Forms`, Datasource template `/sitecore/templates/System/Forms/Form`, Rendering Contents Resolver *Sitecore Forms Resolver*, add it to Available Renderings
  - form needs submit actions (Save data, Redirect to page), otherwise submit returns `success: true` but saves nothing and `redirectUrl: null`
  - npm: `@sitecore-jss/sitecore-jss-forms` + `@sitecore-jss/sitecore-jss-react-forms` (~23.0.0, React 19 OK)
  - component file must be `src/components/Form.tsx` (componentBuilder registers by file name), not `JssNextForm.tsx` like in the docs; `sitecoreApiHost={''}`, `useRouter` instead of `withRouter`, `import config from 'temp/config'`
  - rewrite `/api/jss/:path*` in `next.config.js` (docs say `next.config.base.js`, doesn't exist in the template); proxy matcher already excludes `/api`
  - REST + SSR: `FETCH_WITH=REST` in `.env.local`, `getServerSideProps` in `[[...path]].tsx`. Why: CM sets `__RequestVerificationToken` + `ASP.NET_SessionId` on the layout response, only `RestLayoutService` with req/res forwards Set-Cookie. GraphQL test: submit 500, CM log *HttpAntiForgeryException: The required anti-forgery cookie "__RequestVerificationToken" is not present*. REST: 200 `success: true`
  - cookies: app on http://localhost:3000, CM cookies `secure; SameSite=None` -> XDT transform in `build\cm\Dockerfile` (`httpCookies requireSSL="false" sameSite="Unspecified"`, `sessionState cookieSameSite="Unspecified"`), dev only. Check if Chrome on localhost works without it (not tested)
  - side note: React warning "Each child in a list should have a unique key prop" comes from sitecore-jss-react-forms, not our code
  - still to test: real browser submit (only simulated with Node so far), Save data entries in Forms reports, redirect via `router.push`, Experience Editor




----------------------- ART o tym, że przeniosłem się na Jekyll
## Ile czasu mi to zajeło
Zajęło mi to zecydowani ewięcej czasu niż przypuszczałem. Nie liczyłem, ale myśłę, że sumarycznie to spokojnie tydzień roboczy albo nieco więcej. Dużo czasu zajeło przerobienie 35 artykułów na Markdown, kopiowanie i ustawianie linków do zdjęć, wreszcie przerobienie layoutu na markdown, przy okazji postanowiłem zaktualizować go do nowej wersji skórtki (z thememforst).


## wady jekylla
- nie mogę miec strony index.md w repo ze skórką
- nie mogę mieć faviconek w repo ze skórką

## zalety
- za darmo generator feedów