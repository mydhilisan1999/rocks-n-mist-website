# Rocks N Mist — Munnar

Website for **Rocks N Mist**, a resort in the misty hills of Munnar, Kerala.

A static site in plain HTML, CSS and JavaScript, with no build step and no dependencies.

## Pages

| File | Page |
|---|---|
| `index.html` | Home: sunrise hero with layered parallax, booking bar, stays, experiences |
| `resort.html` | The Resort: "A Space to Unwind" hero, rooms & suites, amenities, enquiry |
| `gallery.html` | Gallery: "Moments in the Mist", resort and Around Munnar photo grids |

The footer, side menu and scroll animations are shared by all three pages. The photos are in `assets/`.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Host it on GitHub Pages

Go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save. The site will be published at `https://<username>.github.io/rocks-n-mist-website/`.

## Notes

- Prices, room counts, address, phone number, email and social links are sample details to replace.
- Light-green boxes labelled with a description (for example "Mist Suite") are places for photos that haven't been added yet.
- Animations respect the visitor's "reduce motion" setting.
