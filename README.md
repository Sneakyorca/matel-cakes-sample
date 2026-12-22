# Matel Cakes: sample website

A one-page pitch sample for Matel Cakes, a small bakery in Oke Afa, Isolo, Lagos.
It's a single `index.html` with built-in CSS and a little vanilla JS. There's no build step: open the file in a browser, or host it anywhere.

## Still to come from the bakery

Unknown details are left out of the page or replaced with a prompt.

| What | What the page shows now | Where in `index.html` |
| --- | --- | --- |
| WhatsApp number | Messages go to the designer, Abdulmaleek (`2349132999117`) | `WHATSAPP_NUMBER` at the top of the `<script>`. Every WhatsApp link and the order slip use it. Digits only, international format, no `+` or leading 0. |
| Prices | "Price on request" | Under the four occasions |
| Street address | "Oke Afa, Isolo, Lagos" | "Visit or pick up" |
| Opening hours | "Please message us before you come" | "Visit or pick up" |
| Social links | Hidden | Add them to the footer once the real accounts are known |

Before a real launch, also remove the preview banner (`<div class="preview">` and its script) and the `noindex` tag that keeps this sample out of search results.

## Photos

All photos are **free stock photos**. All but one come from Unsplash (`images.unsplash.com`, Unsplash licence, not Unsplash+). The graduation cake is from Wikimedia Commons: a cropped copy is embedded in `index.html`, and its licence requires the credit in the footer for as long as the photo is used. None show Matel Cakes' own work. **Replace them with the bakery's own photos**, and update the alt text to match.

| Slot | Photo |
| --- | --- |
| Main photo with the piped message | `photo-1604413191066-4dd20bedf486` |
| Wedding cakes | `photo-1604702433171-33756f3f3825` |
| Graduation cakes | [Graduation cake with cap](https://commons.wikimedia.org/wiki/File:Graduation_cake_with_cap_(4667090156).jpg) by Apuch, [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/), cropped |
| Birthday cakes | `photo-1577998474517-7eeeed4e448a` |
| Pastries | `photo-1623334044303-241021148842` |
| Gallery, row 1 | `photo-1562777717-dc6984f65a63`, `photo-1542826438-bd32f43d626f`, `photo-1535141192574-5d4897c12636`, `photo-1627834377411-8da5f4f09de8` |
| Gallery, row 2 | `photo-1535254973040-607b474cb50d`, `photo-1551404973-761c83cd8339`, `photo-1559620192-032c4bc4674e`, `photo-1495147466023-ac5c588e2e94` |
| About | `photo-1586985289688-ca3cf47d3e6e` |

To swap the main photo, choose one with a plain band of icing, then adjust the curve and width numbers in the `pipe()` function so the message sits on it.

## Assumptions to check with the owner

- **Business facts** come from a directory listing and may be out of date: Oke Afa location, founded 2020, small team, what they bake, and payment by cash, POS or bank transfer.
- **Copy** (tagline, about text, prompts) was written for the pitch and keeps to the listing. There are no staff names, reviews, awards, lead times or promises.
- **Serving sizes** in the form are example ranges. No lead time is stated; the form accepts any date from today.
- **"Another celebration"** was added to the cake types because the listing mentions other celebrations.
- **Map** is a Google Maps embed searching for "Oke Afa, Isolo, Lagos". Swap in the exact address once known.

## How it works

- **Piped message:** what the customer types under the main photo appears on the cake, and carries into the order slip.
- **Gallery:** "Order one like this" adds that photo's description to the order.
- **Order slip:** checks the required fields, then opens WhatsApp with the order typed out. The customer still presses send. Nothing is stored or sent anywhere else.
- **Preview banner:** dismissing it lasts for that browser tab only, so the next viewer still sees it.

## Design

- **Layout:** a fixed side panel holds the name, buttons and links while the page scrolls beside it. On phones it becomes a short header with a button bar at the bottom.
- **Colour:** white, ballpoint blue and duplicate-book green, after the receipt books Lagos shops keep on the counter. The photos bring the rest of the colour.
- **Type:** Podkova for headings, Commissioner for text (both include ₦ and Yoruba letters), and Playwrite Nigeria, based on Nigerian school handwriting, for the icing and the slip. All are free Google Fonts.
- **References:** bakery sites in the [Colorlib](https://colorlib.com/wp/bakery-websites-design/) and [HubSpot](https://blog.hubspot.com/website/bakery-websites) roundups, mainly Dahlia Bakery and Balthazar (side panel), Levain (modest type), Magnolia (scalloped edge) and Gruber (white space).
