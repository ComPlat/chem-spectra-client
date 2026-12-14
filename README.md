# chem-spectra-client

> [!IMPORTANT]
> **This project is retired.** The ChemSpectra upload page now ships inside
> [`@complat/react-spectra-editor`](https://github.com/ComPlat/react-spectra-editor) (1.9.0 and later), so it
> always runs on the current editor instead of a pinned old copy. `@complat/chem-spectra-client` 1.3.5 is the
> last release and gets no further fixes. Report problems and requests at
> [react-spectra-editor](https://github.com/ComPlat/react-spectra-editor/issues).

![GitHub package.json version](https://img.shields.io/github/package-json/v/ComPlat/chem-spectra-client)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Moving to react-spectra-editor

**In an app**, swap the package and the import:

```bash
yarn remove @complat/chem-spectra-client
yarn add @complat/react-spectra-editor
```

```js
// before
import { ChemSpectraClient } from '@complat/chem-spectra-client';
// after
import { ChemSpectraClient } from '@complat/react-spectra-editor/dist/standalone';

<ChemSpectraClient />            // full page: molfile, spectrum and prediction inputs
<ChemSpectraClient editorOnly /> // spectrum input only
```

**To run the page locally** against a [chem-spectra-app](https://github.com/ComPlat/chem-spectra-app) backend,
clone react-spectra-editor and start it with the backend's URL. The page is served on port 4000:

```bash
git clone https://github.com/ComPlat/react-spectra-editor.git
cd react-spectra-editor
yarn install
CHEM_SPECTRA_APP_URL=http://localhost:3007 yarn start
```

[docs/standalone-client.md](https://github.com/ComPlat/react-spectra-editor/blob/master/docs/standalone-client.md)
covers the entry point, running it, the backend calls it makes and its known limitations. The user manual is
[docs/user-manual.md](https://github.com/ComPlat/react-spectra-editor/blob/master/docs/user-manual.md).

### What differs from 1.3.5

- It runs on the current editor instead of the pinned editor 1.3.5, so it has every editor change since then,
  such as multi-spectrum comparison, Invert Y and split integrations.
- When chem-spectra-app refuses a request, the page shows the backend's reason.
- Save sends the selected spectrum's integration and multiplicity entry (`{}` when it has none) instead of the
  whole list.
- Uploads up to 200 MB are accepted.
- As before, the page does not handle LC/MS.

## Acknowledgments

<a href="https://www.dfg.de/en/"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/8/86/DFG-logo-blau.svg/330px-DFG-logo-blau.svg.png" alt="DFG Logo" height="60"></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://www.helmholtz.de/en/"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/7/70/Helmholtz-Gemeinschaft_Logo_2019.svg/330px-Helmholtz-Gemeinschaft_Logo_2019.svg.png" alt="Helmholtz Logo" height="60"></a>

Funded by the [Deutsche Forschungsgemeinschaft (DFG, German Research Foundation)](https://www.dfg.de/) under the [National Research Data Infrastructure – NFDI4Chem](https://nfdi4chem.de/) – Projektnummer **441958208** since 2020.

Funded by the [Helmholtz Association](https://www.helmholtz.de/en/) under the program Biointerfaces (BIF-TM); currently supported by the Helmholtz program Information (until 2027).
