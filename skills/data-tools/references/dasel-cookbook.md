<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# dasel Cookbook

Universal selector for JSON, YAML, TOML, and XML using dasel v3 (TomWright/dasel). Every command here ran with dasel 3.12.1. dasel 2 has other options (`-f`, `-r`, `-w`, `put`); if `dasel version` prints no 3.x number, it is not dasel 3.

---

## Basic Usage

dasel reads stdin and takes no file argument. `-i` names the input format, `-o` the output format (default: the input format). A selector has no leading dot:

```bash
# JSON
dasel -i json 'database.host' < config.json

# YAML
dasel -i yaml 'server.port' < config.yml

# TOML
dasel -i toml -o yaml 'package.version' < Cargo.toml

# XML
dasel -i xml -o yaml 'project.version' < pom.xml
```

`-o yaml` prints a plain string such as `1.0.0` without quotes; JSON and TOML output quote it. For XML always name another output format: a single value written as XML is an empty line.

Some keys cannot stand bare. `$root` is the document itself, and brackets take any key:

```bash
# A single word that is also a dasel subcommand (version, query, man, ...)
dasel -i json '$root.version' < package.json

# A key with a hyphen, a dot, @ or /, or a dasel function name such as map
dasel -i toml -o json '$root["build-system"].requires' < pyproject.toml

# The same below another key
dasel -i toml -o json 'project["optional-dependencies"]' < pyproject.toml
```

---

## Changing a Value

`--root` prints the whole document with the assignment applied. The key must exist: a missing one ends with `map key not found`. dasel has no in-place option, and a redirect to the input file empties it before dasel reads it. The commands below therefore hold the result in a variable and write it only when dasel succeeded. The file keeps its mode, and a symbolic link stays a link. A write that breaks off, for example on a full disk, can still leave a damaged file, so keep the file under version control or copy it first.

The output is in dasel's formatting: comments are gone and TOML keys can change their order, so a one-value change to a hand-maintained file becomes a full-file diff. On such a file, read the value with dasel, change the line by hand and check `git diff --numstat` ([Editing an existing file](../SKILL.md#editing-an-existing-file)). Use the commands below for files with no hand-maintained formatting. The plugin's hook denies them without `DATA_TOOLS_REWRITE_OK=1`, which says that the rewrite is intended:

```bash
# Set string value
out=$(DATA_TOOLS_REWRITE_OK=1 dasel -i json --root 'database.host = "localhost"' < config.json) && printf '%s\n' "$out" > config.json

# Set numeric value
out=$(DATA_TOOLS_REWRITE_OK=1 dasel -i json --root 'database.port = 5432' < config.json) && printf '%s\n' "$out" > config.json

# Set boolean
out=$(DATA_TOOLS_REWRITE_OK=1 dasel -i toml --root 'features.experimental = true' < config.toml) && printf '%s\n' "$out" > config.toml
```

---

## When to Use dasel Over jq/yq

- **TOML files**: Cargo.toml, pyproject.toml, config.toml -- jq cannot read TOML; yq can (checked with 4.55.1; arrays need `-o json` or `-o yaml`)
- **XML files**: pom.xml, web.xml -- simpler than xmlstarlet for basic operations
- **Mixed-format pipelines**: Read YAML, output JSON, etc.
- **Simple reads**: Less syntax to remember than jq for basic operations

---

## Format Conversion

```bash
# JSON to YAML
dasel -i json -o yaml < input.json

# TOML to JSON
dasel -i toml -o json < Cargo.toml

# YAML to TOML
dasel -i yaml -o toml < config.yml
```

---

## Common Workflows

### Modifying package.json (alternative to jq)

```bash
# Re-emits the whole file: only for files without hand-maintained formatting
out=$(DATA_TOOLS_REWRITE_OK=1 dasel -i json --root 'version = "2.1.0"' < package.json) && printf '%s\n' "$out" > package.json
```

### Updating Docker-Compose (alternative to yq)

```bash
# Re-emits the whole file: only for files without hand-maintained formatting
out=$(DATA_TOOLS_REWRITE_OK=1 dasel -i yaml --root 'services.postgres.image = "postgres:16-alpine"' < docker-compose.yml) && printf '%s\n' "$out" > docker-compose.yml
```

### TOML Configuration Editing

```bash
# Read Cargo.toml version
dasel -i toml -o yaml 'package.version' < Cargo.toml

# Update pyproject.toml
# Re-emits the whole file: only for files without hand-maintained formatting
out=$(DATA_TOOLS_REWRITE_OK=1 dasel -i toml --root 'project.version = "3.0.0"' < pyproject.toml) && printf '%s\n' "$out" > pyproject.toml
```
