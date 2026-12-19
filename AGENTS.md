# AGENTS.md

Static personal website served at https://www.davidemauri.it (GitHub Pages, see `CNAME`). The blog lives in a separate repo (`../blog`) at https://blog.davidemauri.it.

## Page view tracking (GoatCounter)

The GoatCounter script is self-hosted at `js/count.js` (loaded from `index.html`) so firewalls and ad blockers that block `zgo.at` don't stop it. It doesn't auto-update: refresh it periodically, and whenever touching analytics, with `curl -sf https://gc.zgo.at/count.js -o js/count.js`, then check the live page still loads it.

This site and the blog share the same GoatCounter account (`davidemauri.goatcounter.com`). This site owns the `/` path; the blog reports its home page as `/blog` to avoid collisions.
