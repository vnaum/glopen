# glopen

Open the current Git branch or a file in your default browser. glopen builds the URL from the repository's `origin` remote and supports GitHub and GitLab-style URLs.

## Requirements

- A POSIX shell (`/bin/sh`) and Git
- Linux with `xdg-open`, or macOS with `open`
- An `origin` remote using HTTPS, HTTP, `git@host:path` or `ssh://git@host/path`

## Installation

Clone this repository, then add its directory to your `PATH`, or link the script into a directory already on your `PATH`:

```sh
mkdir -p ~/.local/bin
ln -s "$(pwd)/glopen" ~/.local/bin/glopen
```

Run the commands from the cloned repository directory, and ensure `~/.local/bin` is on your `PATH`.

## Usage

Run glopen from inside a Git working tree:

```sh
glopen                     # Open the current branch
glopen path/to/file        # Open a file on the current branch
glopen -m                  # Open the default branch of origin
glopen --main path/to/file # Open a file on the default branch
glopen --help              # Show help
```

`-m` and `--main` use the locally recorded `origin/HEAD`, so they work with `main`, `master`, or another default branch. If it is missing or outdated, update it with:

```sh
git remote set-head origin --auto
```

File paths are relative to the current directory. A directory path opens its tree view. GitHub uses its own URL format; other hosts use the GitLab-style `/-/tree/` and `/-/blob/` paths.
