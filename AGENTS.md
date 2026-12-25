# AGENTS.md

A chat made with [Oxy](https://oxy.bloodpkgs.org/), as an example for people who learn it. Keep it small: a feature belongs here only when it shows something about Oxy. `README.md` says how it works.

```sh
blood check               # in a new clone, run `oxy test` first: it writes `app/linked.blood`
cd app; oxy test          # every test of the app, the server and `wire`. It opens the real window for a moment
blood run server.main     # the server, which does not end by itself
```

- `app` runs only on Windows for now. `server` and `wire` also run on Linux.
- Blood is pre-alpha: look things up with `blood guide TOPIC` and `blood show NAME`, not from memory.
- `server` and `app` are never the same version for everybody, so a new kind of message needs a new variant in `wire`, and the old ones stay.
- `README.md` says what is in each folder. A test is next to the code, in `NAME_tests.blood`, and only a test with the real window is in `app/tests`. Logic without sockets belongs in `client.blood` or `room.blood`, where a test needs no network.
- Everything is in English. Commits follow [Conventional Commits](https://www.conventionalcommits.org/), in one line.
