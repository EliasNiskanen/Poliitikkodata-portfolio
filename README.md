# Poliitikkodata – portfolio

![Poliitikkodata](assets/Poliitikkodata-logo.svg)

Staattinen portfoliosivu, joka esittelee Poliitikkodata-projektin: neutraalin tietosivuston
suomalaisten kansanedustajien julkisesta datasta. Tilanne 18.12.2026.

Sivun osiot:

1. **Mitä on rakennettu:** kansanedustajakortti, äänestykset, läsnäolo, yhteispisteet 50/25/25,
   lobbaus, vaalirahoitus, sidonnaisuudet, menetelmäsivu, oikaisupyynnöt ja software factory.
2. **Tietopyynnöt ja luvat:** vastaanottajaorganisaatio, aihe ja tulos (ei viestien kopioita
   eikä yhteyshenkilöiden nimiä).
3. **Koodi ja arkkitehtuuri:** FastAPI, SQLite/PostgreSQL, React, Cloudflare Worker,
   lähdemoduulit ja tarkistukset.
4. **Datan aitous:** lähde ja hakupäivä jokaisella luvulla, `ProvenanceMixin`, laaturaportti,
   puuttuvan tiedon käsittely.
5. **Puolueettomuus:** projektin säännöt, sama kaava kaikille sekä tavoitteet ja toteuma
   lähteet rinnakkain.

## Rakenne

| Tiedosto | Sisältö |
| --- | --- |
| `index.html` | Koko sivu |
| `style.css` | Ulkoasu: järjestelmäfontit, ei ulkoisia pyyntöjä, ei JavaScriptiä |
| `assets/` | Poliitikkodatan alustavat logot (SVG) |

## Logot

Poliitikkodatan omat alustavat tunnukset. **Ilme on vielä luonnos ja voi muuttua.**
Nämä ovat projektin omia merkkejä, eivät puolueiden logoja.

| Logo | Tunnus | Sanamerkki |
| --- | --- | --- |
| <img src="assets/Poliitikkodata-logo.svg" alt="Poliitikkodata-logo" width="280"> | <img src="assets/Poliitikkodata-tunnus.svg" alt="Poliitikkodata-tunnus" width="120"> | <img src="assets/Poliitikkodata-sanamerkki.svg" alt="Poliitikkodata-sanamerkki" width="240"> |
| `assets/Poliitikkodata-logo.svg` | `assets/Poliitikkodata-tunnus.svg` | `assets/Poliitikkodata-sanamerkki.svg` |

## Esikatselu

```bash
python -m http.server 8000 --bind 127.0.0.1
# avaa http://127.0.0.1:8000/
```

Sivu toimii myös suoraan tiedostona selaimessa. Sen voi julkaista GitHub Pagesissa
sellaisenaan (haara ja juurikansio).

## Sisällön rajaukset

- Ei oikeiden kansanedustajien dataa, kuvia eikä puolueiden logoja.
- Ei yksityishenkilöiden eikä sähköpostien yhteyshenkilöiden nimiä.
- Ei demon salasanaa eikä ympäristömuuttujien arvoja.
- Sävy on puolueeton: kuvataan mitä on tehty, ei arvioida poliitikkoja eikä puolueita.
