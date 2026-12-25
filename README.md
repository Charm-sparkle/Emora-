# Emora website starter
Open `index.html` in a browser to preview the site. The website is a static HTML/CSS/JavaScript starter with:
- Landing page (`index.html`)
- Product catalogue with category and feeling filters (`products.html`)
- Profile page (`profile.html`), with demo details saved in browser localStorage

## Adding your designs
In `products.html`, each `.product-card` currently contains a styled placeholder. Replace the `.product-image` placeholder div with an image, for example:
`<div class="product-image"><img src="images/your-design.jpg" alt="Description of your design"></div>`
Then add your image file in an `images/` folder. Keep or update each card's `data-category` (`jewellery` or `clothing`) and `data-mood` (`calm`, `bold`, `soft`, `curious`) values for filtering.

## Before launch
This is a front-end prototype, not a live store. The profile saves only in the visitor's current browser; it does not create secure accounts or send data to a server. Product checkout, payments, inventory, authentication, and order management are not connected. Replace the example contact email and add your real policies/contact details before publishing.
