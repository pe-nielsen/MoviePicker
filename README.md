# MoviePicker

MoviePicker is a small Python app that helps you choose what to watch by spinning an animated wheel of movie titles.

## What it does

- Loads a movie list from a YAML file.
- Draws a wheel where each movie gets an equal slice.
- Spins an animated pointer and lands on a random result.

This is useful when you have a shortlist and want a quick, visual way to make the final choice.

## Movie list format

MoviePicker expects a YAML file containing a top-level `Movies` list:

```yaml
Movies:
	- The Theory of Everything
	- Moneyball
	- About Time
```

The repository includes a ready-to-use `movies.yaml` file.

## Running with uv

This project uses [uv](https://docs.astral.sh/uv/) to manage dependencies and run Python commands in a project environment.

### Install uv

On macOS/Linux:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Or with Homebrew:

```bash
brew install uv
```

### Run the program

From the project folder:

```bash
uv run python MoviePicker.py
```

Use a custom YAML file:

```bash
uv run python MoviePicker.py --movies-file movies.yaml
```

`uv run` will create/use the project environment automatically based on `pyproject.toml`.
