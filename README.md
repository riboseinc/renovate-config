# riboseinc/renovate-config

Shared Renovate preset for Ribose and its property organizations.

## Behavior

- **Grouped weekly minor updates**: minor updates are combined into a single weekly PR (`before 4am on Monday`).
- **Individual major updates**: major updates are kept separate and never grouped.
- **Automerge `devDependencies` patches**: patch updates for `devDependencies` are automerged; non-devDependency patches follow default individual PR behavior.

## How organizations consume it

1. Because this repository is named `renovate-config` with a `default.json`, Renovate automatically applies it as the org-wide default for `riboseinc` repositories at onboarding.
2. Each property organization (`lutaml`, `glossarist`, etc.) has its own `<org>/renovate-config` repository whose `default.json` extends this preset:

   ```json
   {
     "$schema": "https://docs.renovatebot.com/renovate-schema.json",
     "extends": ["github>riboseinc/renovate-config"]
   }
   ```

## How to change it

1. Edit `default.json` in this repository via a pull request.
2. CI runs `renovate-config-validator` on every push and pull request to verify the preset schema and syntax.
3. Once merged to `main`, all consuming organizations pick up the updated preset automatically on their next Renovate run.
