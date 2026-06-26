# Ann & John Wedding Invitation

Open `index.html` to view the invitation.

## Edit wedding details
All main text and links are in `script.js` at the top, inside the `INVITATION` object:

- `brideName`, `groomName`
- `displayDate`, `dateTime`, `time`
- `venue`, `locationLink`
- `message`
- `music`
- `photos`

## Photos
The uploaded photos are copied into `assets/` and already wired into the site. Replace any file with the same filename to update that photo.

## Music
Place your song at `assets/music.mp3`. If the music file is missing or empty, the site uses a very soft built-in ambient tone after the invite is opened.

## WhatsApp preview
The page includes title, description, theme color, and preview image meta tags. After hosting, update `og:image` in `index.html` to the full public image URL for the strongest WhatsApp preview.
