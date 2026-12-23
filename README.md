# My CV

Just My CV, developed with Vue and Typescript, you can see it [here](https://cv.frank-orellana.com/)

## Pre requisites
1. Install pnpm: https://pnpm.io/installation
2. Install node: pnpm env use lts -g
3. pnpm install
4. (Optional) pnpm update

## Scripts
Just some things so I don't forget how to update and run this
### Compile and watch
```js
pnpm dev
```

To build, run 
```js
pnpm build
```

Then show preview for `dist/index.html` to check the distribution version.

### Deploy to GitHub Pages
Push to `main`. GitHub Actions ([deploy.yml](.github/workflows/deploy.yml)) runs the tests, builds the site and publishes it, so there is nothing to build or commit by hand. Check the Actions tab to see the result.

To run sonarqube
```bash
pnpx sonar-scanner -Dsonar.login=<token>
```
