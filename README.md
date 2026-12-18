# Typst Package Index

A regularly updated JSON index of packages from the official [Typst Packages](https://github.com/typst/packages) repository.

This repository provides a convenient, machine-readable collection of Typst package metadata, making it easier to discover, search, filter, and integrate Typst packages into external applications and tools.

## Data

The package index is available as a single JSON file:

- **GitHub:** [typst-packages.json](https://github.com/kyledev29/TypstPackageIndex/blob/main/typst-packages.json)
- **Raw JSON:** [Download / API Endpoint](https://raw.githubusercontent.com/kyledev29/TypstPackageIndex/refs/heads/main/typst-packages.json)

The index includes all available package versions from the `packages/preview` directory of the official Typst Packages repository.

Each package version is represented as an individual JSON object.

## Data Structure

Each entry contains the following fields:

| Field | Type | Description |
|---|---|---|
| `name` | `string` | Package name. |
| `version` | `string` | Package version. |
| `authors` | `array \| null` | Package authors. |
| `license` | `string \| null` | Package license. |
| `description` | `string \| null` | Package description. |
| `homepage` | `string \| null` | Package homepage URL. |
| `repository` | `string \| null` | Source repository URL. |
| `keywords` | `array \| null` | Package keywords. |
| `categories` | `array \| null` | Package categories. |
| `disciplines` | `array \| null` | Related academic disciplines. |
| `template` | `object \| null` | Template metadata, if available. |
| `last_updated` | `string` | Last Git commit timestamp associated with the package version (UTC, ISO 8601). |
| `thumbnail` | `string \| null` | Absolute URL to the package thumbnail, if available. |

### Template Object

When a package provides template metadata, the `template` field contains:

```json
{
  "path": "template",
  "entrypoint": "main.typ"
}
```

Otherwise, it is `null`.

### Example Entry

```json
{
  "name": "aatts",
  "version": "0.2.0",
  "authors": [
    "Simon Münker <https://simon-muenker.github.io/>"
  ],
  "license": "MIT",
  "description": "Academic slides, posters, articles, theses and letters with a shared design system",
  "homepage": null,
  "repository": "https://github.com/simon-muenker/aatts",
  "keywords": [
    "academic",
    "research",
    "presentation",
    "slides",
    "poster"
  ],
  "categories": [
    "presentation",
    "paper",
    "thesis"
  ],
  "disciplines": null,
  "template": {
    "path": "template",
    "entrypoint": "main.typ"
  },
  "last_updated": "2026-12-03T16:36:31Z",
  "thumbnail": "https://raw.githubusercontent.com/typst/packages/main/packages/preview/aatts/0.2.0/thumbnail.png"
}
```

## Usage

You can consume the JSON file directly from its raw GitHub URL.

### JavaScript

```javascript
const response = await fetch(
  "https://raw.githubusercontent.com/kyledev29/TypstPackageIndex/refs/heads/main/typst-packages.json"
);

const packages = await response.json();

console.log(`Found ${packages.length} package versions.`);

// Find all versions of a package.
const results = packages.filter(
  (pkg) => pkg.name === "touying"
);

console.log(results);
```

### Python

```python
import json
import urllib.request

URL = (
    "https://raw.githubusercontent.com/"
    "kyledev29/TypstPackageIndex/refs/heads/main/"
    "typst-packages.json"
)

with urllib.request.urlopen(URL) as response:
    packages = json.load(response)

print(f"Found {len(packages)} package versions.")

# Find a specific package.
results = [
    package
    for package in packages
    if package["name"] == "touying"
]

print(json.dumps(results, indent=2, ensure_ascii=False))
```

### Command Line

Using `curl` and `jq`:

```bash
# Download the package index
curl -LO https://raw.githubusercontent.com/kyledev29/TypstPackageIndex/refs/heads/main/typst-packages.json

# Find all versions of a package
jq '[.[] | select(.name == "touying")]' typst-packages.json

# List all unique package names
jq -r '.[].name' typst-packages.json | sort -u
```

## Automatic Updates

The index is maintained using GitHub Actions.

A scheduled workflow runs every day at **00:00 UTC** and performs the following operations:

1. Checks out this repository.
2. Clones the official Typst Packages repository using Git sparse checkout.
3. Retrieves package manifests (`typst.toml`) from `packages/preview`.
4. Reads Git commit history to determine the last update timestamp of each package version.
5. Parses package metadata from TOML manifests.
6. Resolves template thumbnail paths into absolute raw GitHub URLs.
7. Sorts package entries by package name and version.
8. Generates an updated `typst-packages.json`.
9. Commits and pushes changes only when the generated index differs from the existing file.

The workflow can also be triggered manually through GitHub Actions using `workflow_dispatch`.

### Update Frequency

| Trigger | Schedule |
|---|---|
| Automatic | Daily at 00:00 UTC |
| Manual | On demand via GitHub Actions |

## Data Source

All package metadata is sourced from the official Typst Packages repository:

[typst/packages](https://github.com/typst/packages)

Only packages under the `packages/preview` directory are indexed.

This repository does not host or redistribute package source files. It provides an aggregated metadata index referencing the original package repositories and thumbnail assets.

## Notes

- Every package version is indexed separately.
- Entries are sorted alphabetically by package name, then by version.
- Optional metadata fields may contain `null`.
- `last_updated` represents the latest Git commit affecting the corresponding package version's files, rather than the date the package index was generated.
- Thumbnail URLs point directly to assets in the official Typst Packages repository.
- The JSON file is regenerated automatically; manual changes to it may be overwritten by the next update.

## License

The source code, GitHub Actions workflows, and package indexing scripts in this repository are licensed under the [MIT License](LICENSE).

The generated package index (`typst-packages.json`) contains metadata collected from the official [Typst Packages](https://github.com/typst/packages) repository.

Individual Typst packages retain their own licenses. Refer to each package's `license` field and original repository for licensing information.

The MIT License of this repository does not override or change the licenses of third-party packages or their associated assets.

---

**Source:** [typst/packages](https://github.com/typst/packages)  
**Maintainer:** [@kyledev29](https://github.com/kyledev29)
