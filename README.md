# Orbit Workbench

Play a puzzle arcade, review a staff case, and run a campaign in one browser workspace. The staff and campaign boards use fictional records so you can try each workflow from start to finish.

[Download Orbit Workbench](https://github.com/samehmp4/orbit-workbench/releases/latest) · [Run locally](#quickstart) · [Run the tests](#tests)

<img src="docs/relay-run.webp" alt="Relay Run showing the puzzle board, beacons, room selector, and touch movement controls" width="360">

## Quickstart

Unzip the release archive and open its folder in a terminal. With Python 3 installed, start a local server.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000/> in your browser. The app uses static HTML, CSS, and JavaScript modules. Press Ctrl+C in the terminal when you’re done.

## What to try

| Area | Workflow |
| --- | --- |
| **Relay Run** | Collect the green beacons and reach the exit. Play three fixed rooms or choose Endless for procedurally generated rooms. Move with the arrow keys or on-screen controls. |
| **Staff queue** | Claim a case, request and record a second review, then resolve it and inspect the timeline. |
| **Marketing** | Submit a campaign draft for review, request changes or approve it, mark it published, and record results against the campaign target. |

Case and campaign records reset on reload. Relay Run saves fixed-room best scores in browser storage when available.

## Tests

Use Node.js 20 or newer from the project directory.

```sh
node --test test/*.test.mjs
```

The [Release Desk quickstart](https://github.com/samehmp4/studio-fieldkit#quickstart) shows how to run Orbit's workflow tests as part of a release review and add manual playtest evidence.

## License

[MIT](LICENSE)
