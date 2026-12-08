OORAGAYA BOX - 3D pickle website
================================

RUN IT IN VS CODE (no internet needed)
1. Unzip this folder.  VS Code > File > Open Folder > choose "OORAGAYA-BOX".
2. Click the Extensions icon (left bar), search "Live Server" (by Ritwick Dey), Install.
3. Right-click index.html > "Open with Live Server".  The site opens in your browser.
   (Or just double-click index.html - it works that way too.)

THE ONLY FILE YOU NEED TO EDIT:  js/config.js
 - WA        your WhatsApp number (already set to 919398556948)
 - UPI_ID    put your UPI ID between the quotes, e.g. "yourname@okaxis"
             -> turns on the payment QR code + "Pay with UPI app" button
 - P         the 6 pickles: names, descriptions, heat, prices [250 g, 500 g, 1 kg]
 To change a photo: replace the file in images/products/ (360x360 jpg, same name).
 Background photos on the home page: images/bg/1.jpg ... 4.jpg

PUT IT ONLINE (free)
 - Go to app.netlify.com/drop and drag the whole OORAGAYA-BOX folder onto the page.
   You get a live link in about a minute.  (Add your own domain later.)

BEFORE YOU SHARE IT
 - Replace the placeholder prices in js/config.js with your real prices.
 - Replace the stock-style photos with your own (images/ folders).
 - Put your real FSSAI number in index.html (search for XXXXXXXXXXXXXX).
 - Place one test order to your own WhatsApp.

FILES
 index.html      page structure
 css/style.css   colours and layout
 js/config.js    YOUR settings (number, UPI, pickles, prices)
 js/app.js       3D scene + ordering logic (no need to edit)
 libs/           three.js and QR code libraries (included, works offline)
 images/         photos     logo.svg   logo
