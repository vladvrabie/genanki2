# Improvement ideas

- `note()` could accept a mapping for `fields` and route it through `Notetype.field_values()`. A build from `csv.DictReader` rows then needs no positional list, and the reason `Note` itself cannot take a mapping (given in `docs/reference/for-contributors/models.md`) does not apply to the wrapper function.
- A `Package.add_media(path)` that validates the path when it is added and returns the stored file name would remove the two steps the example does by hand: `pkg.media.append(str(path))`, then spelling the same name again inside `[sound:...]`. It would also report a bad path at the line that adds it, where `append` defers the error to the write.
- [DOCS] A build that starts from `package()` on every run gives every note the current time, so each import overwrites the user's copy of every note, edited or not. The read-update-write flow avoids that. If the guide does not already say so next to the rebuild example, it is the practical argument for choosing between the two flows.
- [CI/CD] A CI job that runs the oracle tests on each new Anki release indicates when upstream behaviour changes, instead of users finding out.
- An optional `genanki2[anki]` extra for generating the card previews and an opt-in "validate with the real importer" step.
