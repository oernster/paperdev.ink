# paperdev.ink

The home page of my apps for the reMarkable Paper Pro, at
[paperdev.ink](https://paperdev.ink/): [Anatomica](https://ernster.dev/Anatomica/),
[Chronarium](https://ernster.dev/Chronarium/),
[CurioVault](https://ernster.dev/CurioVault/),
[Infusica](https://ernster.dev/Infusica/),
[InkBoard](https://ernster.dev/InkBoard/),
[InkBread](https://ernster.dev/InkBread/),
[InkBrew](https://ernster.dev/InkBrew/),
[InkCacao](https://ernster.dev/InkCacao/),
[InkCosmos](https://ernster.dev/InkCosmos/),
[InkDomino](https://ernster.dev/InkDomino/),
[InkEpoch](https://ernster.dev/InkEpoch/),
[InkFour](https://ernster.dev/InkFour/),
[InkFromage](https://ernster.dev/InkFromage/),
[InkFudge](https://ernster.dev/InkFudge/),
[InkGambit](https://ernster.dev/InkGambit/),
[InkGammon](https://ernster.dev/InkGammon/),
[InkGem](https://ernster.dev/InkGem/),
[InkGo](https://ernster.dev/InkGo/),
[InkKernel](https://ernster.dev/InkKernel/),
[InkMatter](https://ernster.dev/InkMatter/),
[Inkquirer](https://ernster.dev/Inkquirer/),
[InkWhisky](https://ernster.dev/InkWhisky/),
[Luminarium](https://ernster.dev/Luminarium/),
[Scribarium](https://ernster.dev/Scribarium/) and
[WildFolio](https://ernster.dev/WildFolio/). It shows what each one is and links to its site.

It also serves the list of apps that [InkFoundry](https://ernster.dev/InkFoundry/), the installer, reads:
`docs/inkfoundry/catalogue.json`. That file is written, never edited. A GitHub job
(`.github/workflows/app-list.yml`) looks at the releases twice an hour and writes it again when one has changed. It
commits here by itself, so pull before you push. An app in `sources.json` without a published package is left out until
it has one; one already listed keeps its version. The list is served all the same, then the job fails and names each
release without its file.

The job can be started at once from the Actions page of this repository. The same can be done by hand from the
InkFoundry repository beside this one:

```powershell
go run ./cmd/catalogue -sources ../paperdev.ink/inkfoundry/sources.json -out ../paperdev.ink/docs/inkfoundry/catalogue.json
```

`inkfoundry/sources.json` names the repositories, one line about each app and the tested files of
xovi and AppLoad.

**Not for:** the apps themselves. Each has a repository and a site of its own.

Plain HTML and CSS in `docs`, served by GitHub Pages: no framework and no build step.
Each app is shown by its icon, made smaller from the one on its own site. Replace one
here when the app's icon changes.
