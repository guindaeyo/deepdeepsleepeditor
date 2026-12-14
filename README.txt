CODE016 v515 — Restore initial editor rendering after v514 central save integration.
Fixed stale refresh() call left behind after removing the old named-save UI. That ReferenceError halted initialization before color values and the live preview were populated.
Only CODE016 initialization was changed. Central SAVE/LOAD and existing saved data remain untouched.
Deploy index.html, script.js, style.css, cloud-bridge.js and cloud-config.js together.
