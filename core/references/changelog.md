# Changelog: hyper-second-brain standard

hsb-update reads the version recorded in a project's `hyper-second-brain/.manifest.json`, compares it with the entries below, and runs the steps of every newer version, oldest first. hsb-doctor stops and points to hsb-update when the project's version is older than the installed skills.

Entry format: `## <version>`, one or two sentences on what changed, then numbered steps in the form `<n>. <kind> (<id>): what to do. Done when <condition>.` The kinds are `mechanical` (the update script runs it and it changes no meaning), `structural` (done as a plan with the user's yes), and `by hand` (the agent does it from this text). Every step also has an entry with the same id in the script `migrations.mjs`.

## 1.0.0

First version. No migration steps: hsb-init sets a project up at this standard.

## 1.0.1

The hsb-restart skill states the ways it offers more clearly. No migration steps.

## 1.0.2

hsb-doctor finds a tag standard written inside project.md and hsb-connect moves it into tags.md; the rules file says when tags.md is opened. No migration steps: hsb-doctor offers the new rules file text.

## 2.0.0

Projects live in a `PROJECTS` folder inside an area or a sub-area, and the Project List sits in the vault root; the default category folders are `1. INBOX`, `2. AREAS`, `3. RESOURCES`, `4. ARCHIVES`. No migration steps: an older top-level folder of projects stays as a folder outside the categories, and hsb-doctor and hsb-re-organize offer to move its project folders into areas. Archives holds day folders named `YYYY-MM-DD`, and every archived item goes into the folder of its day; hsb-doctor and hsb-re-organize find an item outside a day folder and offer to move it into one.
