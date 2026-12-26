<a href="https://www.playpingpong.app/"><img src="banner.png" alt="A table tennis ball flies from a paddle over a net. Serve a request. See what comes back." width="100%"></a>

# PingPong

**PingPong is a free, open-source toolkit for working with HTTP APIs.** You send a request, look at what comes back, and turn it into a check that runs again and again: in the browser, in the terminal, in CI and in your own code.

[**Open the web app**](https://www.playpingpong.app/table) · [Website](https://www.playpingpong.app/) · [Downloads](https://www.playpingpong.app/downloads) · [Support](https://www.playpingpong.app/support)

## The problem

Almost every team that builds or uses an API ends up describing the same requests several times:

- **Once in an API client**, to try things out. The collection often lives in that tool's own format, and sometimes in its cloud, behind an account.
- **Once more in test code**, because the build server can't click through the API client.
- **And again in each language** that needs the same calls.

These copies drift apart. The collection says one thing, the tests check another, and nobody can review a change to a request the way they review a change to code. Trying an API can also mean handing requests, and the tokens in them, to a third party.

## How PingPong solves it

**A PingPong project is a folder of plain text files that all tools can share.**

```yaml
# users/login.yml
info:
  name: Login
  type: http
http:
  method: POST
  url: "{{baseUrl}}/login"
  body:
    type: json
    data: '{"user":"{{user}}","password":"{{password}}"}'
runtime:
  assertions:
    - expression: res.status
      operator: eq
      value: "200"
```

- **Write it once.** Build a request in the web app, keep it in Git next to your code, and run it from the command line in CI.
- **Get the same result everywhere.** The [project format](https://github.com/play-pingpong/pingpong-format) comes with test cases that every tool has to pass, so a check that passes in one tool doesn't fail in another.
- **Stay independent.** The files follow the open [OpenCollection](https://www.opencollection.com/) standard, so other tools, such as Bruno, open them too. You can also import collections from Postman.
- **Keep your data.** There is no account and no PingPong server in between. Requests go straight from your device to the API, and the values of secrets are never written into project files.

## What you can use

| | What it is for | Status |
|---|---|---|
| [**Web app**](https://www.playpingpong.app/table) | The complete API client in a browser tab: requests, collections, environments, test runs and history | Available |
| [**Browser extension**](https://github.com/play-pingpong/pingpong-extension) | Lets the web app reach servers that don't allow requests from web pages | In review at the Chrome, Firefox and Apple stores |
| [**Command line (Node)**](https://www.npmjs.com/package/@pingpong-js/cli) | Requests, checks and load tests from a terminal or CI | Available on npm |
| [**Command line (Rust)**](https://github.com/play-pingpong/pingpong-cli) | Runs PingPong projects in a terminal or CI. It will replace the Node version | In development, can be built from source |
| [**Fetch**](https://www.npmjs.com/package/@pingpong-js/fetch) | HTTP client for JavaScript, with plugins for [caching](https://www.npmjs.com/package/@pingpong-js/plugin-cache), [retries](https://www.npmjs.com/package/@pingpong-js/plugin-retry) and [validation](https://www.npmjs.com/package/@pingpong-js/plugin-zod) | Available on npm |
| [**Core**](https://www.npmjs.com/package/@pingpong-js/core) | Library that reads and runs PingPong projects in JavaScript | Available on npm |
| **Desktop app** | The API client as a native application | Planned |
| **Python and Go** | HTTP clients for these languages | Planned |

## How the parts fit together

```mermaid
flowchart LR
    subgraph project["Your project: a folder in Git"]
        files["Requests, environments<br/>and test suites"]
    end
    app["Web app"] <--> files
    cli["Command line"] --> files
    core["Core, in your own code"] --> files
    app --> ext["Browser extension"]
    app --> api(["Your API"])
    ext --> api
    cli --> api
    core --> api
```

The web app imports and exports the project folder as a zip file. The command line in Rust reads it directly. The older command line for Node.js is the exception: it has collections of its own and will be replaced. Tools in different languages share no code, only the format and its test cases.

## Repositories

| Repository | Contents |
|---|---|
| [pingpong-pwa](https://github.com/play-pingpong/pingpong-pwa) | Web app and `@pingpong-js/core` (TypeScript) |
| [pingpong-extension](https://github.com/play-pingpong/pingpong-extension) | Browser extension for Chrome, Firefox and Safari |
| [pingpong-cli](https://github.com/play-pingpong/pingpong-cli) | Command line program and engine (Rust) |
| [pingpong-js](https://github.com/play-pingpong/pingpong-js) | `@pingpong-js/fetch`, its plugins and the Node command line |
| [pingpong-format](https://github.com/play-pingpong/pingpong-format) | Project format: specification, schema and test cases |

## Our principles

1. **Your files are yours.** Plain text, readable without PingPong, and easy to review in a pull request.
2. **Local first.** No sign-up, no tracking and no copy of your requests on our side.
3. **Never guess.** An unknown variable or an unsupported feature is an error. It is never skipped quietly or counted as a pass.
4. **Explain failures.** A failed check names what was expected and what came back instead.

## Where we are going

- Make the Rust command line complete, and publish it for Linux, macOS and Windows
- Build a desktop app on the same engine, working directly with project folders on your disk
- Offer HTTP clients for more languages, starting with Python and Go

## Get involved

- **Questions and problems:** the [support page](https://www.playpingpong.app/support) helps with the usual ones and says how to reach us.
- **Bugs and ideas:** open an issue in the repository of the tool it is about.
- **Code:** read the [contributing guide](https://github.com/play-pingpong/.github/blob/trunk/CONTRIBUTING.md) first.
- **Security problems:** please report them privately, as described in the [security policy](https://github.com/play-pingpong/.github/blob/trunk/SECURITY.md).

Everything here is available under the MIT license.

---

PingPong is a product of [0xlabs.space](https://www.0xlabs.space), developed by [0xdps](https://www.dps.codes/).
