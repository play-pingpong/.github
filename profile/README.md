<a href="https://www.playpingpong.app/"><img src="banner.png" alt="A table tennis ball flies from a paddle over a net. Serve a request. See what comes back." width="100%"></a>

**PingPong is an API client for the browser, the terminal and your own code.** Send a request, check what comes back, or run a whole collection at once. When something fails, PingPong names the check, what it expected and what came back instead.

[**Open the web app**](https://www.playpingpong.app/table) or [try a serve on the website](https://www.playpingpong.app/).

## Pick your paddle

| | What it does | Get it |
|---|---|---|
| **Web app** | The whole client in a browser tab. After the first visit it also starts offline. | [Open it](https://www.playpingpong.app/table) |
| **[Command line](https://www.npmjs.com/package/@pingpong-js/cli)** | Requests, checks and load tests from a terminal or CI | `npm install -g @pingpong-js/cli` |
| **[Fetch](https://www.npmjs.com/package/@pingpong-js/fetch)** | HTTP client for Node and browsers. Plugins add a [cache](https://www.npmjs.com/package/@pingpong-js/plugin-cache), [retries](https://www.npmjs.com/package/@pingpong-js/plugin-retry) and [validation with Zod](https://www.npmjs.com/package/@pingpong-js/plugin-zod). | `npm install @pingpong-js/fetch` |
| **[Core](https://www.npmjs.com/package/@pingpong-js/core)** | Reads and runs PingPong collections in JavaScript | `npm install @pingpong-js/core` |
| **Browser extension** | Sends requests to servers that a web page can't reach | Not out yet |

## The game in six words

| | |
|---|---|
| **Serve** | Send a request. |
| **Spin** | Everything you put on the ball: params, headers, a body, authentication. |
| **Rally** | What comes back goes into the next serve, such as a token. |
| **Let** | A serve that clips the net is played again. So is a request that met a busy server, with the retry plugin. |
| **Multiball** | Ball after ball: `pingpong load` tests how your server holds up. |
| **Out** | A check failed, and PingPong tells you what it saw. |

## The ball stays in your court

There is no account, and your data stays on your device. A collection can be saved as a folder of text files that you keep in git. The files follow OpenCollection, so Bruno opens them too.

---

PingPong is a product of [0xlabs.space](https://www.0xlabs.space), developed by [0xdps](https://www.dps.codes/).
