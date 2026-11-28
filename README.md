# falcon-user-content

This repository holds the files that creators host on Falcon Hub. Falcon writes to it. Do not edit it by hand.

## Layout

- `usernames.json`: the list of public creator usernames, updated whenever someone claims or changes a username.
- `<username>/<kind>/<name>/`: the hosted files for one package. `<kind>` is `skill`, `plugin` or `local`. Each package folder holds the uploaded files, with their folders kept, plus `owner.package.json`.

Cloud connectors and packages linked to a repository of their own are never stored here.

The folders for each creator are created when that creator's first package is published, so only `usernames.json` is needed to start.
