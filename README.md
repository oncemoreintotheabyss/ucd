# Unicode Character Database

An unmodified mirror of the Unicode Character Database, as published at `https://www.unicode.org/Public/<version>/ucd/`. Each Unicode release is one commit, tagged with its version (for example `17.0.0`). The files in `ucd/` are Unicode's `UCD.zip` for that version, unzipped.

[oncemoreintotheabyss/browser](https://github.com/oncemoreintotheabyss/browser) fetches its conformance test data from here at a pinned commit, the same way it fetches every other upstream suite.

The data is © Unicode, Inc., under the Unicode License v3 in [license.txt](license.txt), copied unchanged from <https://www.unicode.org/license.txt>.

## Adding a release

A weekly workflow, [Unicode release check](.github/workflows/unicode-release-check.yml), opens an issue here when Unicode publishes a version newer than the newest tag. It does not add the release: a new version changes test data downstream, so that stays a deliberate step.

```sh
cd ucd-mirror && version=18.0.0 && rm -rf ucd && mkdir ucd && curl -sSfL "https://www.unicode.org/Public/$version/ucd/UCD.zip" -o /tmp/UCD.zip && unzip -q /tmp/UCD.zip -d ucd && curl -sSfL https://www.unicode.org/license.txt -o license.txt && git add . && git commit -m "Unicode $version" && git tag "$version" && git push --follow-tags
```
