# Jin, video editor

Personal profile site: about, 17 films, skills, way of working and a brief form.
One HTML file, no build step.

## Run it

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Edit it

Everything to change sits at the top of the script in `index.html`:

- `LIEN_HE`: email, WhatsApp, Instagram
- `HO_SO`: the About section (empty lines stay hidden)
- `DU_AN`: the films, one line each

Each film in `videos/` has three files: `name.mp4` (full film), `name-xem.mp4` (silent preview) and `name.jpg` (poster).

The films belong to Jin and the clients who commissioned them. Please do not reuse them.
