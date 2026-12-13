# Blowfish evaluation

This isolated Hugo site preserves the existing Jekyll production site. Requires Hugo extended and Go. From this directory run `hugo mod tidy` then `hugo server` and open http://localhost:1313/. Preview build: `hugo --environment preview --baseURL / --relativeURLs` (or set an actual preview URL). Production analytics only run for production environment. Do not merge as a production migration; review visuals, RSS, search, links and analytics first.
