# Intro

Writing and testing code for CRAN/E is quite simple, as we strictly follow the setup and guidelines by [SvelteKit](https://kit.svelte.dev). To debug your code, you'll most likely need to have some package-data locally available - that's why we have a generator for fake data. CRAN/E uses the following technologies (quick overview):

| Name | Description |
| --- | --- |
| Node.js | Runtime to execute JavaScript-code. |
| TypeScript | Superset of JavaScript, which adds types. Gets compiled to JavaScript. |
| SvelteKit | Framework for building sites. Defines our project structure and routing, among other things. |
| Svelte | Library to write view components that get compiled to HTML. |

## Starting development

### Open in IDE

Open the `web`-directory and make sure you're using the Node-version defined in [`.nvmrc`](https://github.com/flaming-codes/crane-app/blob/main/web/.nvmrc). [Here's an introduction](https://flaming.codes/en/posts/a-guide-for-beginners-into-node-js-and-npm) to Node.js and NPM, in case they're new for you.

#### Prepare project

##### Create a valid `.env`-file

The app reads some environment variables from a `.env`-file, which isn't checked in. To create one, simply copy the `.env.example` and rename it to `.env`. It already contains all the required KV-pairs to get local development starting.

##### Install and create data

```sh
npm i
```

Create the necessary fake data, which gets stored in `static/data/...`.

```sh
npm run gen:fakes
```

Create the file containing all Node.js-licenses, which is consumed in `/about`.

```sh
npm run gen:dep
```

Start a local development server.

```sh
npm run dev
```

When you want to make sure no regression is introduced, run the e2e-tests.

```sh
npm run test
```

# Testing

## E2E development

You can run the e2e-test against your local data. You simply need the dev-server up and running to act as API.

```sh
npm run api
```

Then spawn a new terminal and run the tests with the endpoints in the `.env` pointing to localhost:

```sh
npm test
```
