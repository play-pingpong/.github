<a href="https://www.playpingpong.app/"><img src="banner.png" alt="A table tennis ball flies from a paddle over a net. Serve a request. See what comes back." width="100%"></a>

# PingPong

**Part of building your API, from day one.**

PingPong turns the first request you try into the test that protects it, the collection your team shares and the check that guards every release. All of it lives in one place: your project.

[**Open the web app**](https://www.playpingpong.app/table) · [Website](https://www.playpingpong.app/) · [Philosophy](https://www.playpingpong.app/philosophy) · [Roadmap](https://www.playpingpong.app/roadmap) · [Downloads](https://www.playpingpong.app/downloads) · [Support](https://www.playpingpong.app/support)

---

## Why PingPong exists

There are many API testing tools already, and new ones keep appearing. Most of them come in when the work is done: the API is finished, someone points a tool at it and checks whether it works. PingPong doesn't want to be one more of those.

Think about what really happens when a team builds an API:

1. A developer writes an endpoint and **tries it out**, with a request typed into some tool.
2. Someone else needs the same request, so it is **copied into a collection**.
3. QA needs to know that it keeps working, so it is **written again as a test**.
4. It has to run before each release, so it is **scripted once more for CI**.
5. Others have to use the API, so it is **described again in the documentation**.

That is the same knowledge, written five times, in five places. On the first day all five agree. Then the API changes, one of them gets updated, and the others quietly become wrong. Tests that nobody trusts, collections that nobody maintains and documentation that is out of date all have the same cause: they were added afterwards, next to the project instead of inside it.

**We think all of this should be one thing, and that it should start on the first day.** The request you send while writing an endpoint is already the beginning of its test, of the shared collection, of the CI job and of the documentation. You shouldn't have to write it again. You should only have to keep it.

That is what PingPong is for. Our [philosophy](https://www.playpingpong.app/philosophy) says more about what we believe in.

## One project, from the first line to every release

With PingPong, everything about your API is a folder in your repository, next to the code it belongs to. It grows with the API, is reviewed in the same pull requests and changes in the same commits.

| Stage | What you do | Status |
|---|---|---|
| **Write** | Send requests to the endpoint you are working on, also on `localhost`, and save the ones that matter. | Available |
| **Organize** | Build the collection as you go: folders, shared authentication, and environments for development, staging and production. | Available |
| **Test** | Add checks to the requests you already have, and combine them into suites, such as "sign up, order, pay". | Available |
| **Share** | Export the project from the app and commit it. Your team gets the same requests and tests with the next `git pull`, and reviews every change to them. | Available |
| **Automate** | Run the suites from the command line in your CI/CD pipeline, so a broken API never reaches a release. | In development |
| **Investigate** | Run a suite in the app, see which check failed and why, and compare it with the last run. | Available |
| **Document** | Publish documentation that comes from the same files, so it can't drift away from the API. | Planned |

## See it in practice

Say you are building a shop. You have just written the endpoint for orders, and you try it. That request, with two checks and a value to remember, is this file:

```yaml
# shop/orders/get-order.yml
info:
  name: Get an order
  type: http
http:
  method: GET
  url: "{{baseUrl}}/orders/3"
runtime:
  assertions:
    - expression: res.status
      operator: eq
      value: "200"
    - expression: res.body.customer_id
      operator: isNumber
  actions:
    - type: set-variable
      phase: after-response
      selector:
        expression: res.body.customer_id
        method: jsonq
      variable:
        name: customerId
        scope: runtime
```

You don't have to write it by hand. The web app creates it while you click. The next request uses `{{customerId}}`, and a suite puts both in order:

```yaml
# shop/suites/orders.suite.yaml
pingpong: "1.0"
info:
  name: Orders
environment: dev
steps:
  - request: orders/get-order.yml
  - request: orders/get-customer.yml
```

From now on, one command tells you whether orders work, on your computer and in your pipeline:

```console
$ pingpong run shop

Orders (dev)
  ✓ orders/get-order.yml 200, 980 ms
      ✓ res.status eq 200
      ✓ res.body.customer_id isNumber
  ✓ orders/get-customer.yml 200, 236 ms
      ✓ res.status eq 200
      ✓ res.body.id eq {{customerId}}

2 requests: 2 passed
```

If something breaks, open the same suite in the app. It shows what was expected, what came back, and which requests were only affected because an earlier one failed:

<a href="https://www.playpingpong.app/table"><img src="app-run.png" alt="A test run in the PingPong web app: 10 requests passed, 2 failed and 2 were not sent. For the failed request Create order it says that the status is 422 and 201 was expected." width="100%"></a>

## Who it is for

- **Backend developers** test an endpoint while they write it, and leave a real test behind.
- **Frontend and mobile developers** see how an API behaves, with working examples instead of guesses.
- **QA engineers** build test suites on requests that already exist, and can read exactly what each one does.
- **DevOps engineers** add API tests to a pipeline with one command and an exit code.
- **Teams** agree on one description of their API, which is reviewed like code.

## What makes it different

- **It belongs to your project, not to a tool.** Everything is plain text in your repository. There is no separate workspace in a cloud that has to be kept in sync.
- **It gives the same answer everywhere.** The app and the command line follow one [published format](https://github.com/play-pingpong/pingpong-format) with its own test cases. A check that passes on your computer doesn't fail in CI because another tool reads it differently.
- **It doesn't lock you in.** The files follow the open [OpenCollection](https://www.opencollection.com/) standard, which other tools understand too. Collections from Postman can be imported.
- **It keeps your data with you.** There is no account and no server of ours in between. Requests go straight from your device to your API, and secret values are never written into the project.
- **It never guesses.** An unknown variable or an unsupported feature is an error. It is never skipped quietly or counted as a pass.

**What it isn't:** PingPong doesn't replace the unit tests of your code, it doesn't host your API, and it isn't a monitoring service.

## The products

You can start with any of them. They are different ways to work with the same project.

| Product | Use it to | Status |
|---|---|---|
| [**Web app**](https://www.playpingpong.app/table) | build requests, collections and test suites, and run and examine them, without installing anything | Available |
| [**Browser extension**](https://github.com/play-pingpong/pingpong-extension) | let the web app reach servers that don't allow requests from web pages | Available for [Chrome](https://chromewebstore.google.com/detail/pingpong-api-testing-tool/gbabdmkdmcdoiniobiijnlkamaplleaa), in review for Firefox and Safari |
| [**Command line**](https://github.com/play-pingpong/pingpong-cli) | run a project in a terminal or in CI/CD | In development, can be built from source |
| [**Command line for Node.js**](https://www.npmjs.com/package/@pingpong-js/cli) | send and check single requests, and run load tests. It can't run project folders and will be replaced by the one above | Available on npm |
| [**Core**](https://www.npmjs.com/package/@pingpong-js/core) | run a project from your own JavaScript code | Available on npm |
| [**Fetch**](https://www.npmjs.com/package/@pingpong-js/fetch) | call APIs from your application, with plugins for caching, retries and validation | Available on npm |
| **Desktop app** | work directly with the project folders on your disk | Planned |
| **Python and Go** | call APIs from these languages, and run your project with pytest and `go test` | Planned |

## Where we are, and what comes next

PingPong is young. The web app and the npm packages are ready to use. The biggest step right now is the new command line program, because it connects the app with your pipeline. After that:

1. **Release the command line** for Linux, macOS and Windows.
2. **Build the desktop app**, which opens and saves project folders directly, without importing and exporting.
3. **Teach Fetch to remember.** While you develop, it saves the calls your app makes as requests in your project. You need an HTTP client anyway, and this one creates your tests along the way. We try this in JavaScript first.

Later, we want the same for Python and Go, and documentation that comes from the same files as your tests.

The [roadmap](https://www.playpingpong.app/roadmap) shows the details.

## Questions and answers

**Is it free?** Yes. All of it is open source under the MIT license.

**Do I need an account?** No, and there is none.

**Do I have to start from zero?** No. You can import collections from Postman and OpenCollection, and paste cURL commands.

**What if I stop using PingPong?** You keep a folder of readable text files that follow an open standard.

**Can I use it in my pipeline today?** Yes, if you build the [command line program](https://github.com/play-pingpong/pingpong-cli) from source. Ready-made downloads will follow with its first release.

**Why the name?** You serve a request, and something comes back.

## Get involved

- **Questions and problems:** the [support page](https://www.playpingpong.app/support) helps with common ones and says how to reach us.
- **Ideas and bugs:** open an issue in the repository of the product it is about.
- **Code:** every repository has a guide for developers, and the [contributing guide](https://github.com/play-pingpong/.github/blob/trunk/CONTRIBUTING.md) explains how we work together.
- **Security problems:** please report them privately, as described in the [security policy](https://github.com/play-pingpong/.github/blob/trunk/SECURITY.md).

---

PingPong is a product of [0xlabs.space](https://www.0xlabs.space), developed by [0xdps](https://www.dps.codes/).
