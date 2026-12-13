# PyBodn Studio

A local web app for the memory file of [pybodn](https://github.com/BALDEJ1/pybodn). It shows
the namespaces in the file and their memories, and lets you search, edit, add, archive, restore
and delete them. It can also delete expired memories and erase deleted data from the file.

![Studio with a memory open in the editor](docs/screenshot.png)

Studio is a small open-source app that you run from a copy of this repository. It is not
published to npm or PyPI. It runs on your computer for one person, and it is not a service for a
team or a server.

Search in Studio is by words only. Search by meaning needs the embedding model of your
application, and Studio does not have it.

## Run it

You need Node.js 22.18 or later and [uv](https://docs.astral.sh/uv/). Point `PYBODN_DB` at the
memory file of your application:

```bash
npm install
PYBODN_DB=path/to/memory.db npm run dev
```

Studio prints a link such as `http://127.0.0.1:3000/?token=…`. Open that link: it signs your
browser in for this run, and the address then drops the token. Each start makes a new token, so
after a restart open the new link.

To run the built app instead of the development server:

```bash
npm run build
PYBODN_DB=path/to/memory.db npm start
```

If something stops Studio from opening the file, such as a wrong path, the page says what it is
and how to fix it. The first start installs Python and pybodn, which can take a minute.

Studio uses port 3000. To use another, set `PORT`, for example `PORT=3001 npm run dev`. If the
port is taken, Studio stops and says so rather than moving to another one.

To try Studio on sample memories, make a demo file:

```bash
npm run seed
```

It writes `demo.db`. If that file is already there, it stops and leaves the file as it is. Then
start Studio on it:

```bash
PYBODN_DB=demo.db npm run dev
```

## Your application and the file

Studio and your application can use the file at the same time. While Studio is on screen, it
reads the file again every 5 seconds. If your application changes a memory while you edit it,
Studio says so and lets you load the new version or keep your edits.

Studio uses pybodn 1.2 or later. Opening a file is also a write: pybodn may bring an older file
up to its own format. If your application uses an older pybodn than Studio, upgrade the
application first.

When you change the text of a memory, pybodn drops its vector, because Studio has no model to
make a new one. The memory then does not turn up in search by meaning until your application
calls `embed_missing()`.

Erasing deleted data rewrites the whole file and needs free disk space up to twice its size.
While it runs, the writes of your application wait, and fail if it outlasts their timeout.

## The Python side

The code of Studio never opens the memory file: every read and write goes through pybodn. A small
Python program, `bridge/bridge.py`, runs pybodn and answers Studio over its standard input and
output. uv installs Python and pybodn for it the first time, at the versions fixed in
`bridge/uv.lock`.

To use a Python of your own that already has pybodn 1.2 or later, set `PYBODN_PYTHON` to it.
Studio runs that program, so set it only to a Python you trust. The bridge gets only the variables
it needs, such as `PATH`, `HOME`, `PYBODN_DB` and your proxy settings, and never the rest of your
environment.

The bridge opens only a file that already exists and is not empty.

## Safety

The memory of an agent can hold personal data, so Studio keeps it on your computer.

- It listens on 127.0.0.1 only, so other machines on your network cannot reach it.
- Every request needs the cookie that the printed link sets, so other programs and other users of
  your computer cannot read or change the file without that link.
- It answers only to the names 127.0.0.1 and localhost, so a web page that points its own name
  at your computer gets nothing.
- A change is accepted only from Studio's own page, and no other site can show Studio in a frame.

Start Studio only with `npm run dev` or `npm start`. Running `next dev` or `next start` yourself
would listen on every network address without these checks, so Studio stops at once when started
that way. Do not put Studio on a server or open its port to a network.

## Change it

To change Studio, fork the repository. The code is in these folders:

- `server` holds the local server with its checks, and the client that talks to the bridge.
- `bridge` holds the Python side and its tests.
- `app` holds the page and two routes: `/api/memory` passes calls to the bridge, and
  `/api/status` says whether the bridge is ready.
- `features` holds the screens: setup, namespaces, the list of memories, the editor, new memory
  and file upkeep.
- `lib` holds the logic that the screens share, such as dates, tags, metadata and keys.

To check your changes:

```bash
npm test
npm run lint
npm run typecheck
npm run format:check
```

The browser scenarios run on the built app. Install their browser once, then:

```bash
npx playwright install --only-shell chromium
npm run build
npm run e2e
```

And for the bridge, from the `bridge` folder:

```bash
uv run pytest
uv run ruff check
uv run mypy
```

## License

MIT, see [LICENSE](LICENSE).
