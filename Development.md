# Intro

Writing and testing code for CRAN/E is quite simple, as we strictly follow the setup and guidelines by [SvelteKit](https://kit.svelte.dev). To debug your code, you'll most likely need to have some package-data locally available - that's why we have a generator for fake data.

## Starting development

### Open in IDE

Open the `web`-directory and make sure you're using the Node-version defined in `.nvmrc`

#### Prepare project

Install all dependencies.

```
npm i
```

Create the necessary fake data, which gets stored in `static/data/...`.

```
npm run gen:fakes
```

Start a local development server.

```
npm run dev
```

When you want to make sure no regression is introduced, run the e2e-tests.

```
npm run test
```

# Testing

## E2E development

You can run the e2e-test against your local data. You simply need the dev-server up and running to act as API.

```
npm run dev
```

Then spawn a new terminal and run the tests with the endpoints in the `.env` pointing to localhost:

```
npm test
```
