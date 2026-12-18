# AmCharts Pie Chart Configurator

Angular 16 app for creating and configuring pie charts with [amCharts 5](https://www.amcharts.com/). Built as a timed assignment for an Angular interview, so the scope is intentionally small.

**Demo:** https://hobert-rj.github.io/amcharts-pie-configurator-angular/

## Features

- **Multiple charts** — add and remove pie charts on the home page; each chart has its own settings and is rendered with amCharts 5.
- **Chart settings** — per-chart settings page with:
  - a theme selector (9 bundled amCharts themes: Animated, Dataviz, Frozen, Kelly, Material, Micro, Moonrise, Responsive, Spirited) and an animation toggle for the Animated theme;
  - radius, inner radius (donut), start angle, and end angle;
  - legend center X/Y and X/Y positions;
  - multiple series, each with configurable category and value field names and editable data rows.
- **Lazy-loaded routes** — the home and settings pages are standalone components loaded on demand; hash routing (`useHash: true`) is enabled for GitHub Pages.
- **Tests and linting** — Karma/Jasmine specs and ESLint are configured.

## Tech stack

- Angular 16.2, TypeScript 5.1, RxJS 7.8
- `@amcharts/amcharts5` 5.3.16 (percent/pie chart module and themes)
- Angular Material 16 and CDK
- Karma + Jasmine for unit tests, ESLint (`@angular-eslint`)

## Getting started

The project was generated with Angular CLI 16.2.1, and the GitHub Actions workflow uses Node.js 18.

```bash
git clone https://github.com/hobert-rj/amcharts-pie-configurator-angular.git
cd amcharts-pie-configurator-angular
yarn install
yarn start
```

Then open `http://localhost:4200/`. The dev server reloads on source changes.

The repository includes a `yarn.lock`. To use npm instead:

```bash
npm install --legacy-peer-deps
npm start
```

## Scripts

| Command | Description |
|---|---|
| `yarn start` | Run the development server (`ng serve`). |
| `yarn build` | Build the app into `dist/amchart-piechart-configurator` (production configuration by default). |
| `yarn build:prod` | Production build (`ng build --configuration=production`). |
| `yarn test` | Run Karma/Jasmine unit tests. |
| `yarn lint` | Run ESLint. |

Use `npm run <script>` if you installed dependencies with npm.

For a headless single-run test pass with coverage (as used in the workflow):

```bash
yarn test --configuration=production
```

## Deployment

`.github/workflows/build-and-deploy.yml` runs on pushes to `main`: it installs dependencies with `yarn install --frozen-lockfile`, lints, runs the headless tests, builds with `--base-href /<repository-name>/`, and publishes the build to the `gh-pages` branch using `peaceiris/actions-gh-pages`. The demo link above is served from GitHub Pages.

## Project structure

```text
src/app/
├── app.module.ts, app-routing.module.ts
└── pie-chart/
    ├── pie-chart.module.ts, pie-chart-routing.module.ts
    ├── pages/home/        # chart list: add/delete charts
    ├── pages/setting/     # per-chart settings form
    ├── lib/component/     # chart, header, footer components
    ├── services/          # SettingService (in-memory state)
    ├── types/             # ChartSetting, AmChartTheme
    └── function.ts
```

## Notes and limitations

- Client-side app only, with no backend: state lives in `SettingService` in memory and resets when the page is reloaded.
- New charts start from the same built-in sample dataset (three countries and sales values); data is edited manually in the settings page.
- Changes made on the settings page are applied when you return to the chart list; new series and data rows are staged until the settings page is left.

## License

No license file is included in this repository.
