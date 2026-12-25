# Tiny Tycoon

A business simulator: start with a street kiosk and grow it into a company.

![Tiny Tycoon](docs/screenshot-1.png)

## Open it

- **In the browser:** https://vakajank-cy.github.io/vakajank-cy-github-io/play/tiny-tycoon/
- **On your computer:** download `tiny-tycoon.html` from [Releases](../../releases/latest) and double-click it.

It works on phones and computers. There is nothing to install, and your progress is saved in your browser.

## What it has

- Set prices and stock, hire staff, pay for ads, take loans
- Weather, city festivals and reputation change how many people come
- A daily report with sales, costs, profit and a tip about what went wrong or right
- Five sizes, from kiosk to company. The goal is 250,000 euros
- Lithuanian, Russian and English

## How it is built

One file, `index.html`: plain HTML, CSS and JavaScript, no build step. One day of trading is one function, `trade()`, so the balance can be tested without the graphics. The street is drawn as SVG by code.

## License

[MIT](LICENSE)
