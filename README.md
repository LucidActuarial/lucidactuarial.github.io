# lucidactuarial.github.io

The website of Lucid Actuarial Limited, live at https://lucidactuarial.com/. The company provided actuarial services in the UK and South Africa from 2014, and closed in November 2023. The site is kept as a record of its work.

## How it's built

One page, `index.html`, from a Start Bootstrap template (Bootstrap 3.3.7). There's no build step: GitHub Pages publishes `main` as it is, a few minutes after each push. `CNAME` gives the site its address, lucidactuarial.com; deleting it takes the site off that address.

## Previewing it

From this folder, start a local web server:

    python3 -m http.server 8000

then open http://localhost:8000/.
