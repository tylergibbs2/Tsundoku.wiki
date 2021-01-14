# Installing Tsundoku for Development

## Requirements

* All requirements from normal installation
* Node.js (only if modifying the TypeScript)

## Installation

```sh
git clone https://github.com/tylergibbs2/Tsundoku
cd Tsundoku
python -m venv .venv
# WINDOWS: .venv\Scripts\activate
# LINUX:   source .venv/bin/activate
pip install -r requirements-dev.txt
npm install  # Necessary for TypeScript development
```

Running these commands will install all of the necessary components for development.

## Editor Setup and Recommended Extensions (VS Code)

* Python
* Pylance
* Better Jinja
* ESLint
* Trailing Spaces

After setting up the files below, use `Ctrl+Shift+B` to build all TypeScript files.

`.vscode/tsconfig.json`
```json
{
    "compilerOptions": {
        "target": "es5",
        "outDir": "../tsundoku/blueprints/ux/static/js",
        "removeComments": true,
        "module": "none",
        "lib": ["ES2016", "DOM"]
    },
    "include": [
        "../tsundoku/blueprints/ux/static/ts/*.ts"
    ]
}
```

`.vscode/tasks.json`
```json
{
	"version": "2.0.0",
	"tasks": [
		{
			"type": "typescript",
			"tsconfig": ".vscode/tsconfig.json",
			"problemMatcher": [
				"$tsc"
			],
			"group": {
				"kind": "build",
				"isDefault": true
			}
		}
	]
}
```

