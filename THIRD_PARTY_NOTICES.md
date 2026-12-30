# Third-Party Notices — nirs4all-device

`nirs4all-device` is distributed under `CeCILL-2.1 OR AGPL-3.0-or-later` (plus an optional
commercial license; see [LICENSING.md](LICENSING.md)). The portable runtime archives in
[`vendor/npm/final-public`](vendor/npm/final-public/) include upstream notices.
[DELIVERY.json](vendor/npm/final-public/DELIVERY.json) identifies the browser builds.
The table below covers the application framework and tools.

It is a React/Capacitor application built on the npm/Node ecosystem.
Its direct dependencies are overwhelmingly **MIT**-licensed, with **Apache-2.0** used by
the TypeScript toolchain. Principal dependencies:

| Component | License (SPDX) | Upstream |
|---|---|---|
| React, React DOM | MIT | https://github.com/facebook/react |
| Vite, Vitest | MIT | https://github.com/vitejs/vite |
| Capacitor | MIT | https://github.com/ionic-team/capacitor |
| capacitor-community/bluetooth-le | MIT | https://github.com/capacitor-community/bluetooth-le |
| lucide-react | ISC | https://github.com/lucide-icons/lucide |
| `@types/react`, `@types/react-dom` | MIT | https://github.com/DefinitelyTyped/DefinitelyTyped |
| TypeScript | Apache-2.0 | https://github.com/microsoft/TypeScript |

For the exhaustive, version-pinned dependency tree and its licenses, run:

```text
npx license-checker --summary
```

License-family texts are bundled under [`LICENSES/`](LICENSES/): MIT, Apache-2.0.
