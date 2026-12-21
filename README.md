# Matel Cakes: sample website

A one-page pitch sample for Matel Cakes, a small bakery in Oke Afa, Isolo, Lagos.
It's a single `index.html` with built-in CSS and a little vanilla JS. There's no build step: open the file in a browser, or host it anywhere.

## Placeholders to replace

| What | Where in `index.html` |
| --- | --- |
| WhatsApp number | `WHATSAPP_NUMBER` at the top of the `<script>`. Digits only, international format, no `+` or leading 0 (e.g. `2348012345678`). Every WhatsApp button and the order form use it. Until it's replaced, WhatsApp opens but says the number is invalid. |
| Number shown on the page | `+234 XXX XXX XXXX` in "Visit or pick up" |
| Prices | `From ₦X` on the four cake cards |
| Street address | `[Street address]` in "Visit or pick up" |
| Opening hours | Example hours, marked "To confirm" |
| Social links | Instagram, Facebook and TikTok icons in the footer. They go nowhere yet: add the real links and delete the `.social a` line in the script. |

Before a real launch, also remove the preview banner (`<div class="preview">` and its script) and the `noindex` tag that keeps this sample out of search results.

## Photos

Every photo is a **free stock photo from Unsplash** (`images.unsplash.com`, Unsplash licence, not Unsplash+). None show Matel Cakes' own work. **Replace them with the bakery's own photos**, and update the alt text to match.

| Slot | Unsplash photo ID |
| --- | --- |
| Hero | `photo-1616690710400-a16d146927c5` |
| About | `photo-1586985289688-ca3cf47d3e6e` |
| Wedding cakes | `photo-1535254973040-607b474cb50d` |
| Graduation cakes | `photo-1541339907198-e08756dedf3f` (graduates, not a cake: I had no suitable free graduation cake photo) |
| Birthday cakes | `photo-1577998474517-7eeeed4e448a` |
| Pastries | `photo-1623334044303-241021148842` |
| Gallery 1 to 4 | `photo-1562777717-dc6984f65a63`, `photo-1604413191066-4dd20bedf486`, `photo-1535141192574-5d4897c12636`, `photo-1542826438-bd32f43d626f` |
| Gallery 5 to 8 | `photo-1627834377411-8da5f4f09de8`, `photo-1495147466023-ac5c588e2e94`, `photo-1604702433171-33756f3f3825`, `photo-1551404973-761c83cd8339` |

## Assumptions to check with the owner

- **Business facts** come from a directory listing and may be out of date: Oke Afa location, founded 2020, small team, what they bake, and payment by cash, POS or bank transfer.
- **Copy** (tagline, about text, card descriptions) was written for the pitch. It says pastries come by the box, that cash is paid in person, and that transfer details are given on request. There are no staff names, reviews or awards.
- **Serving sizes** in the form are example ranges. No lead time is stated; the form accepts any date from today.
- **"Another celebration"** was added to the cake types because the listing mentions other celebrations.
- **Map** is a Google Maps embed searching for "Oke Afa, Isolo, Lagos". Swap in the exact address once known.

## How it works

- **Order form:** checks the required fields, then opens WhatsApp with the order typed out. The customer still presses send. Nothing is stored or sent anywhere else.
- **Cake drawing:** changes with the cake type and "pipes" the customer's message as they type. It's a sketch, not a promise of the final design.
- **Preview banner:** dismissing it lasts for that browser tab only, so the next viewer still sees it.

## Design

Sky blue taken from the hero photo's backdrop, chocolate brown and butter yellow. Headings are Bagel Fat One, text is Nunito Sans (which includes ₦ and Yoruba letters), and the piped message uses Playwrite Nigeria, based on Nigerian school handwriting. All are free Google Fonts.
