# Lucky You

A scratch-off ticket for one person, set on a 2am bodega counter.
Roll up the shutter, pull a ticket from the dispenser, pick a scratcher
(quarter, fare card, house key or guitar pick) and scratch. The one word
that matters stands up off the paper. Keep the ticket on the pile, or
crumple it and toss it in the bin.

Made for Pablo Delcan's "Something For Someone" assignment at SVA.

- Single static page: `index.html` (three.js from jsDelivr, Google Fonts)
- Keys: `J` rigs the next ticket as a jackpot, `T` cycles the window light

## Lines from friends

- Open the page with the person's name in the hash: `/#Minjeong`
- Click **Ask a friend** for a write-in link (`/?write#Minjeong`) and send it around.
- A friend writes one line, taps the word that stands up, signs it, and gets a link back.
- When the person opens that link, the line comes out of the dispenser next,
  signed in marker with a "From a friend" stamp. After that it stays in the mix.
- Lines collected some other way can go in the `FRIENDS` list near the top of `index.html`.

Received lines are kept in the browser's localStorage; nothing is sent to a server.
