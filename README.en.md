# DALE10: D'Alessandro fan site

[Português](README.md) · **English**

A site about the career of Andrés Nicolás D'Alessandro, in Portuguese, English and Spanish. Final project for the Web 1 course of the IT Technical Course at QI, made by Bruno Rocha and Thiago Dias (2020) and reorganized in 2026.

> A study project with **no official connection** to the player. Texts, photos and trademarks belong to their owners.

![Site cover](docs/imagens/inicio.png)

## Pages

- **Home** (`index.html`): cover, profile with his clubs, career numbers, social media and contact (the form is a demo: it validates the fields but sends nothing).
- **Profile** (`perfil.html`): the full career story.
- English (`en/`) and Spanish (`es/`) versions; the flags lead to the same page in the other language.
- Responsive: on mobile the menu becomes a ☰ button and the sections stack in one column.
- Styled in Internacional's colors: wine, red, cream and the gold of the logo's star.

## How to open

Open `index.html` in the browser. No server or installation needed.

The fonts (Oswald, Barlow Condensed and Inter) come from Google Fonts, so you need internet to see them as designed. Offline, the site works normally with the browser's default fonts.

## Structure

```text
index.html, perfil.html   # Portuguese
en/, es/                  # only the translated HTML; they use ../css, ../js and ../img
css/estilo.css            # all styles, mobile first (phone, then 640px and 960px)
js/site.js                # mobile menu, "back to top" button and contact form
img/                      # images shared by the three languages
```

## License

[MIT](LICENSE) for the code.
