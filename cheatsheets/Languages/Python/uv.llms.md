# uv 

CLI

tool

package manager

uv is a Python package manager with additional features for managing Python versions, scripts, projects, and tools.

### Concepts

- **Projects**: You can manage packages project-wide using `uv` commands and the `project.toml` file.
- **Scripts**: You can also manage packages for independent scripts using `uv` commands using the script-header in a python script.
- **Scripts**: You can also manage packages for independent scripts using `uv` commands using the script-header in a python script.
- **Tools**: To run packages as commandline tools, you can use special `uv` commands.

### Installation

## Mac

``` bash
brew install uv
```

## Windows

``` bash
winget install --id=astral-sh.uv  -e
```

Upgrade uv  

``` bash
uv self update
```

### Python Versions

Manage Python installations and versions.

Install Python versions  

``` bash
uv python install 3.9.7
```

List available Python versions  

``` bash
uv python list
```

Find an installed Python version  

``` bash
uv python find 3.9
```

Pin a project to a specific Python version  

``` bash
uv python pin 3.9.7
```

Uninstall a Python version  

``` bash
uv python uninstall 3.9.7
```

### Scripts

Execute and manage dependencies in standalone Python scripts. The script needs to contain a script header.

script header  

``` python
# /// script
# dependencies = [
#   "requests<3",
#   "rich",
# ]
# ///

import requests
from rich import print
...
```

Run a script  

``` bash
uv run example.py
```

Add a dependency to a script  

``` bash
uv add --script SomePackage
```

Remove a dependency from a script  

``` bash
uv remove --script SomePackage
```

### Projects

Create and manage depencies of whole projects with a `pyproject.toml` file.

Create a new project with a `pyproject.toml` file and a virtual environment  

``` bash
uv init
```

Add a dependency to the project  

``` bash
uv add SomePackage
```

Remove a dependency from the project  

``` bash
uv remove SomePackage
```

Sync project dependencies with the virtual environment  

``` bash
uv sync
```

Create a lockfile for dependencies  

``` bash
uv lock
```

Run a command in the project environment  

``` bash
uv run python script.py
```

View the dependency tree  

``` bash
uv tree
```

#### Audit dependencies

Find vulnerabilities in your dependencies  

``` bash
uv audit
```

Fix with the commands below:

#### Update dependencies

Update all packages to the next compatible version  

``` bash
uv sync --upgrade 
```

Update a specific package to a required version  

``` bash
uv lock --upgrade-package 'awesome-package>=4.5.11'
```

### Tools

Install and manage tools from Python package indexes.

Run a tool in a temporary environment  

``` bash
uvx ruff
```

Install a tool user-wide  

``` bash
uv tool install black
```

Uninstall a tool  

``` bash
uv tool uninstall black
```

List installed tools  

``` bash
uv tool list
```

Update the shell to include tool executables  

``` bash
uv tool update-shell
```
