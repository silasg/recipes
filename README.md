# Tandoor Recipes — default-unit fork

A maintained fork of [Tandoor Recipes](https://github.com/TandoorRecipes/recipes) that adds a **default unit per Space** for nutrition and food-property calculations when recipe ingredients have no unit.

For Tandoor's features, installation instructions and general documentation, see the [upstream project](https://github.com/TandoorRecipes/recipes) and [official documentation](https://docs.tandoor.dev/).

## What this fork adds

Set **Default Unit** in your Space settings. When an ingredient has an amount but no unit, the nutrition calculator uses that Space's default unit and the existing unit conversions.

For example, with a default unit of `g`, an ingredient entered as `200` without a unit is calculated as `200 g`. The food still needs its nutrition/property reference data and any required conversions. Ingredients with explicit units continue to use those units; leaving the Space default unset keeps upstream's behavior.

The fork also includes [operator tools](contrib/README.md) for Space migration, API export/import and AI-provider setup, plus a [ZEIT Wochenmarkt importer](contrib/zeit_import/README.md).

## Using the fork

The maintained and default branch is [`fork/default-unit`](https://github.com/silasg/recipes/tree/fork/default-unit).

Use the fork image with [upstream's Docker installation instructions](https://docs.tandoor.dev/install/docker/):

```yaml
image: ghcr.io/silasg/recipes-fork-default-unit:latest
```

Versioned image tags use the upstream version, for example `ghcr.io/silasg/recipes-fork-default-unit:2.7.8`. Images are published for **linux/amd64** and **linux/arm64**.

Upstream release updates are checked weekly. Updates are validated while preserving the fork's changes, then published with Git tags in the form `fork/<upstream-version>/default-unit`. See the [fork image builds](https://github.com/silasg/recipes/actions/workflows/build-fork-docker.yml) for publication status.

## Upstream and license

Tandoor is developed by the [upstream contributors](https://github.com/TandoorRecipes/recipes/graphs/contributors). For general support, development and contributions, start with the [upstream repository](https://github.com/TandoorRecipes/recipes).

The inherited license and its terms are in [LICENSE.md](LICENSE.md).
