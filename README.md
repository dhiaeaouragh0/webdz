# webdz

**Online shops for Algerian sellers.** A seller signs up, adds products, and gets a shop at their own address, in French and Arabic. Customers order without paying online, and pay when the parcel arrives.

**[See webdz](https://webdz.dhiae.space)** or [create a shop](https://webdz.dhiae.space/inscription).

![The webdz dashboard next to the shop it controls, on a phone](pictures/cover.jpg)

This page presents the project. The code is private. The shop, customers and orders in the pictures are invented.

## Two styles, one colour to choose

The seller picks a style and one colour. The other colours are calculated from it, so that the text stays readable whatever they choose.

![The same shop in the Devanture and Magazine styles, on a computer](pictures/styles.jpg)

Every page exists in both languages. In Arabic, the whole layout reads from right to left.

![A product page in French, the home page in Arabic, and the Magazine style, on phones](pictures/phones.jpg)

## Orders are confirmed by phone

With payment on delivery, a refused parcel costs the seller money. The seller calls each customer before sending anything, so the orders page is built around that call: who to call, who to call back, and which orders look risky.

![The orders page, with orders waiting, confirmed or to call back](pictures/orders.jpg)

The dashboard also covers stock, delivery prices for each wilaya, promotions, abandoned carts, customer reviews and the team's access. Telegram tells the seller when an order comes in.

## How it is built

```mermaid
flowchart TB
  C[Customer's phone] --> N[Nginx, HTTPS]
  V[Seller] --> N
  N --> S[Shops<br>Node.js]
  N --> D[Dashboard<br>React]
  S --> A[API<br>Express]
  D --> A
  A --> M[(MongoDB)]
  A --> T[Telegram]
```

| Part | Made with |
|---|---|
| API, shared by all the shops | Node.js, Express, MongoDB |
| Dashboard | React, Vite, Tailwind CSS |
| Shops | Node.js without a framework, pages drawn on the server |
| Hosting | My own Ubuntu server, Nginx, PM2, Prometheus, Grafana |

Three choices I would explain first:

- **One application draws every shop.** It reads the address, finds the shop, and draws the page. A new shop needs no new deployment.
- **The last item is sold once.** Checking the stock and taking the item happen in a single MongoDB operation, so two confirmations at the same moment cannot both succeed.
- **The price comes from the server.** The API calculates the total again for each order, because a price sent by a browser can be changed.

Automated tests run before the API and the shops go live. If the new version does not answer, the previous one comes back.

## Who makes it

I'm [Dhiaeddine Aouragh](https://github.com/dhiaeaouragh0), a full-stack developer in Algiers. I design, build and host webdz.

[Portfolio](https://portfolio.dhiae.space) · [Email](mailto:dhiaeaouragh0@gmail.com)
