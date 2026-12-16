# Smart Campus Network

University networking project website presenting a smart-campus network design, with the Cisco Packet Tracer topology file (`University_project.pkt`) included in the repo. Page logic is in `control.js`; a Google site-verification file and `sitemap.xml` are also present.

## Tech

Static HTML/CSS/JS, Cisco Packet Tracer file (`.pkt`), served by nginx in Docker.

## Run anywhere with Docker

```bash
docker compose up --build
# then open http://localhost:8092  (set APP_PORT in the environment to change the host port)
```

## Run without Docker

Open `index.html` in a browser (or serve the folder with any static file server, e.g. `python3 -m http.server`).

