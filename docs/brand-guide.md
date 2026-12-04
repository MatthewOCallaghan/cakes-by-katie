# Cakes by Katie: design notes for the website

For the Claude session working on the cakes-by-katie website. CakeOS (Katie's business app), the website, the wedding brochure, Instagram, order forms, labels and stickers are ONE brand, and they should look as though they came from the same hand. This is what CakeOS now uses, settled with Katie in November 2026. Please match it, and when something here and the website disagree, ask Katie rather than guessing.

## The feel

Classy, premium, elegant and refined, like a high-end wedding supplier, while keeping the logo's black and pink. Mostly soft white, with space and photography doing the work. Colour is held back. Katie's words: "we're an elegant, classy brand". Nothing cartoony, cluttered or childish.

## Colours

Set these up as named CSS variables by job, so each can be changed in one place.

- Soft white #FEFBF8: the page background everywhere. Warm, never stark white.
- Rosy shell #F9F1F0: splitting a page into sections (an alternate band, a side panel). Subtle by design.
- White #FFFFFF: cards that sit on the shell, with a soft shadow.
- Black #141111: the brand black (warm, not #000). Menus, footer, headings, body text, buttons.
- Logo pink #F7CAC9: text and buttons on black, the Enquire button, small highlights.
- Gold #D4A73C: 18k gold. Fine lines, small diamonds and stars, dividers.
- Gold, deep #B08629: the shadow end of the gold foil.
- Gold, light #F2D78C: the highlight of the gold foil.
- Gold on black #E3BC5C: small gold text or details on black only.

Gold foil for lines and ornaments:
linear-gradient(90deg, #B08629, #F2D78C 45%, #D4A73C 70%, #B08629)

Flavour collection pastels. These replace the website's older, brighter ones (#DFF6FF, #FFE8E8, #F6F3A9, #FBE4FF, #E2FFD1, #FFEFCB, #F8DF81, in the same order):
- The Classics #DEEFF7
- Truffle Box #FAE3E2
- Fresh & Fruity #F4EEB6
- The Biscuit Edit #F1E1F8
- Nutty Delights #E0F4D2
- Café Katie #F6E8CE
- Indulgence #F3DC98

CakeOS only, not for the website: hot pink #E0157A (CakeOS's urgent colour) and the order-stage colours.

## The rules (these matter more than the hex values)

1. Mostly soft white. Roughly 60% soft white, 15% shell and white cards, 15% black, 5% pink, 3% pastels, 2% gold.
2. The shell stays subtle: about the same brightness as the page, different mainly in tone. A darker shell looks like a solid block, which Katie doesn't want.
3. Pink sits on black, as in the logo. Never pink text on a light background: it's too pale to read.
4. Gold is never text on a light background. Only hairlines, small diamonds and stars, dividers, and details on black. Keep it a bright, true 18k yellow; darkened gold turns olive, which Katie dislikes.
5. Pastels are for flavour collections only: collection cards and tags. Never page backgrounds or large blocks.
6. No gold ring around the logo. The logo is a black disc with a pink speckled edge.
7. Black text on every pastel and on the pink.
8. No hard black borders. Rounded corners, soft shadows, pill-shaped buttons.

## Fonts (all free Google Fonts)

- Licorice (script): page titles, the "Cakes by Katie" wordmark, flavour and product names in display. Never in capitals.
- Italiana (thin, elegant capitals): section headings, and anything with a card of its own.
- Nunito: everything else. Body text (regular or light), names in lists (bold), small spaced-out capital labels.

- Script and Italiana never share a line.
- Long lists use Nunito bold for names, so they stay quick to read. Script is for display, not lists.
- Small text that has to be read (contact details, ingredients, labels on print) is Nunito bold or semibold, not Italiana, which gets too thin to read at small sizes.

## Building blocks (the patterns CakeOS uses; use the same ones where they apply)

- Page title: large Licorice, with a thin gold foil line running from it to the page's buttons.
- Section heading: Italiana capitals, then a thin gold foil line, then a small muted note (often a count) on the right.
- Cards: white, rounded corners (about 22px), soft warm shadow 0 8px 28px rgba(60, 35, 30, 0.07), no border.
- Buttons: pill-shaped. Main action black with pink text in small spaced-out capitals. Secondary on the rosy shell with black text.
- Dividers: a thin gold foil line, sometimes with a small gold diamond in the middle.
- Muted text: warm greys #6D6866 and #575250, never cold grey. Hairlines #E9E1DE.

## Writing style

- Money: whole pounds with commas, "£1,240"; pence only when there are some, "£12.50". Katie's own prices are whole pounds.
- Dates: "Sat 28 Nov 2026".
- Times: 12-hour clock with a dot, "2.00pm", "11.30am – 12.30pm".
- British English throughout ("colour", "favour", "flavour").
- Short, warm and plain. No jargon.

## Customer-facing pieces made so far (so the website matches them)

- Order confirmations (celebration cake, celebration cupcakes, wedding cake, wedding cupcakes): logo, Licorice title, a white page with pink touches. Katie loves these and will polish them later towards Italiana headings and gold lines.
- Food labels (64 x 38mm): name in Licorice between fine gold lines, an italic description, ingredients with allergens in bold, the warnings, then a gold line and "CAKES BY KATIE ◆ cakesbykatie.co.uk ◆ @cakesbykatieoc".
- Christmas stickers (40mm round): soft white, black Licorice "Merry Christmas", a fine double gold ring, a small gold star between two lines, CAKES BY KATIE in spaced capitals.

## Allergen wording: one correction to carry over

The order forms say cakes "won't be made with any nut products", but the Nutty Delights collection contains nuts. Wherever the website talks about allergens, use this instead:

"Our Nutty Delights flavours contain nuts. All other cakes are made in a kitchen that handles nuts."

## Contact details

- Website: cakesbykatie.co.uk
- Instagram: @cakesbykatieoc
- Based in Thatcham, Berkshire.

## How to start

Swap the palette and fonts in first, as named variables, before changing any layout. Don't redesign pages unless Katie asks. When she does, follow the building blocks above so the website and CakeOS stay one brand.
