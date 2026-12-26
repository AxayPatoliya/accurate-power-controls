# Accurate Power Control

Landing page for [accuratepowercontrol.com](https://accuratepowercontrol.com): Accurate Power Control designs and manufactures LT, PCC, MCC, PLC, instrument and custom electrical control panels in Ahmedabad, Gujarat.

It is a single static page. HTML, CSS and JavaScript all live in `index.html`, with no framework, dependencies or build step. Fonts load from Google Fonts.

## Features

- Light and dark themes
- Responsive layout for desktop, tablet and mobile
- Interactive control-panel hero with a working main switch
- Photo gallery of delivered panels with a full-size view
- 14-page company profile viewer (buttons, arrow keys, swipe) with PDF download
- Respects the visitor's reduced-motion setting

## Run locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Project structure

| Path | Contents |
| --- | --- |
| `index.html` | The whole site: markup, styles and scripts |
| `assets/logo.webp` | Company logo |
| `assets/work/` | Photos of delivered panels |
| `assets/profile/` | Company profile pages, `p01.webp` to `p14.webp` |
| `ACCURATE POWER CONTROL (4).pdf` | Company profile offered for viewing and download |
| `CNAME` | Custom domain |

`brochure.pdf` and `Company Profile Accurate Power Control.pdf` are not linked from the page.

## Light and dark mode

The sun/moon button in the header switches themes. On a first visit the site follows the device setting. Once a visitor uses the button, their choice is saved in the browser (`localStorage` key `apc-theme`) and takes priority.

Colours are CSS variables at the top of `index.html`:

- `:root` holds the light values
- `:root[data-theme="dark"]` holds the dark overrides

Use variables such as `--fg`, `--card` and `--red-fg` for new elements so they work in both themes. The hero, delivered panels and contact sections are dark in both themes by design.

## Common updates

- **Company profile:** replace the images in `assets/profile/` and the PDF. If the page count changes, update `total` in the script and the "Fourteen pages" and "of 14" text. If the PDF size changes, update the size on the download button.
- **Delivered panels:** add the photo to `assets/work/`, then copy an existing `.shot` entry in the `#projects` section.
- **Contact details:** edit the `#contact` section, and the Call button in the header.
