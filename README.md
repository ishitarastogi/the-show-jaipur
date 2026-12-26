# The Show

A 3D running game that plays in the browser. Built with three.js. There is no server, no database, no AI cost and no build step.

## Run it on your computer

You need Node.js (nodejs.org).

1. Unzip the folder.
2. Open Terminal, type `cd ` (with a space), drag the `the-show` folder into the window and press Enter.
3. Run `npx serve .`
4. Open the address it shows, usually http://localhost:3000

Double-clicking index.html will not work, because browsers block game files that are opened that way.

## Put it on Vercel for free

1. Make a free account at vercel.com (Hobby plan).
2. In the same Terminal folder, run `npx vercel`
3. Log in when it asks, then press Enter to accept each default answer.
4. Run `npx vercel --prod`
5. It prints your public link.

To update the game later, change the files and run `npx vercel --prod` again.

## Make the picture show when you share the link

In `index.html`, change `YOUR-SITE` to your real Vercel address, then run `npx vercel --prod` again.

## What is in the folder

- `index.html` is the page
- `style.css` is the buttons and text
- `game.js` is the whole game: the run, the blockers, the sounds and the puppet show
- `assets/` holds her 3D model, the palace, the plants and the pictures
- `vercel.json` lets browsers keep the files, so returning players do not download them again

## Credits

Some surface photos, plants and the sky come from Poly Haven (free to use, CC0). three.js is MIT licensed.
