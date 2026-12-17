# Web page

The search page served by `jss_server` (plain HTML, CSS and JS, no build step). It calls `GET /api/search` and shows result cards (headword, readings with pitch downstep numbers, part-of-speech chips, glosses, a "common" badge) and the trie walk for the query. The query and mode are kept in the URL (`?q=日本語&mode=prefix`).

| File | Contents |
| --- | --- |
| `index.html` | Layout, example buttons, data acknowledgement footer |
| `app.js` | Search requests, rendering, romaji toggle |
| `style.css` | Styles, light and dark mode |
| `vendor/wanakana.js` | [wanakana](https://github.com/WaniKani/WanaKana) 5.3.1 for romaji-to-kana input (MIT, `vendor/LICENSE-wanakana`). The package's readable ES module build (`esm/index.js`), copied locally so the page works offline |

Run `./build/jss_server` and open http://localhost:8080. Without the server running, the page has nothing to call.
