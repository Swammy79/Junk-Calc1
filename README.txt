JUNK REMOVAL QUOTE CALCULATOR: phone app

What is in this folder
  index.html             the calculator
  sw.js                  makes it work without signal
  manifest.webmanifest   app name and icon settings
  *.png                  the app icons

To use it
  1. Put ALL of these files on a free website host such as Netlify Drop or GitHub Pages.
     index.html must sit at the top level, not inside another folder. The address must start
     with https://. If the host puts the site behind a password, claim or sign in to the
     project and make it public, or your buddies will be asked for the password.
  2. On the iPhone, open that address in Safari. Wait a few seconds until the page says
     "Saved on this device. Works without signal." (bottom of the page).
  3. Tap Share, then Add to Home Screen, then Add.
  4. Open it from the home screen. After that it opens with no signal.

Good to know
  - Prices and saved quotes stay on each phone. Phones do not share them.
  - To change the starting prices, change the numbers in the CONFIG block near the bottom of
    index.html and raise "version" by 1 (or ask Claude to do it), then upload the files again.
    Open the app twice to see the new version.
  - Opening index.html straight from the Files app will not work offline. It has to be
    opened from the website address.
