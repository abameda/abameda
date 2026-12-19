# How this profile works

The profile README and every image in it are generated. Don't edit `README.md`, `assets/` or `worlds/` by hand, because the next build overwrites them.

- **`profile.json`** holds the human facts: name, role, projects, links and toolbox. Edit this file to change what the profile says.
- **`data.json`** holds live GitHub data, refreshed by `scripts/fetch-data.mjs`.
- **`scripts/worlds/<world>/`** holds the generator for each world: Blueprint (the profile itself), City and Circuit Board.
- **`scripts/build-all.mjs`** builds all three worlds. Blueprint goes to the repo root; City and Circuit Board go to `worlds/city/` and `worlds/circuit/`.
- **`.github/workflows/profile.yml`** runs the fetch and the build every day, and on any push that changes `scripts/` or `profile.json`, then commits the result.

Run it locally with Node 20 or newer (no npm install needed):

```bash
GITHUB_TOKEN=$(gh auth token) node scripts/fetch-data.mjs abameda > data.json
node scripts/build-all.mjs data.json profile.json
```

To make another world the main profile, change the order and `out` paths in `scripts/build-all.mjs`.
