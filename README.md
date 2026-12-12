# Qawali Night web invitation: GitHub Pages upload steps

Files in this folder:
- `index.html`: the invitation page
- `img/`: the card (`card.jpg`), the scooter picture in the lit arch (`ride.jpg`) and the WhatsApp link-preview picture (`og.jpg`)
- `fonts/`: the fonts the page uses (Yellowtail and Alegreya Sans)
- `music.mp3`: the background song from your video (an 11-second loop). It starts when the guest pulls the light cord; they can pause it with the round music button.

## How the page works
1. It opens in the dark with an unlit string of fairy lights and a hanging light cord. Guests pull the cord, or tap anywhere, and the bulbs switch on one by one, the music starts and the night sky opens onto the card.
2. The card, with fireflies drifting over it. Tapping the address opens Google Maps, and tapping either RSVP number calls it.
3. Details: a countdown, the date and time, the address, Open in Google Maps and Add to calendar.
4. RSVP: the two contacts hang from a wire of lights, each with Call and WhatsApp buttons.

The link always opens at the start, and the swipe buttons never add `#details` to the address.

## Upload (about 5 minutes, all in the browser)
1. Sign in to github.com as **aniqraza** and tap **+ → New repository**. Name it exactly `aniq-mahnoor-qawali`, set it to **Public**, tick **Add a README**, then tap **Create repository**.
2. In the repository, tap **Add file → Upload files**. Drag in `index.html`, `music.mp3` **and** the `img` and `fonts` folders (keep the folder names). Tap **Commit changes**.
   - On a phone, folders may not drag. Upload from a computer if you can.
3. Go to **Settings → Pages**. Under "Build and deployment" choose **Deploy from a branch**, branch **main**, folder **/(root)**, then **Save**.
4. Wait 1 to 2 minutes. The link is `https://aniqraza.github.io/aniq-mahnoor-qawali/`
5. The WhatsApp preview picture is already set up for that address. If you use a different account or repository name, open `index.html` on GitHub (pencil icon), change the two lines with `aniqraza.github.io/aniq-mahnoor-qawali` to the new address, and commit.

## Editing later
The event text on the details page is plain text in `index.html` (search for "Friday" or "13/B"). The RSVP names and numbers are in the `contacts` list near the bottom of the file. The card itself is your image `img/card.jpg`.
