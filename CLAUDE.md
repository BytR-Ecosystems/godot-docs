# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the official documentation repository for Godot Engine, built using Sphinx and written in reStructuredText (reST). The documentation is published at https://docs.godotengine.org and supports multiple languages and Godot versions.

## Building the Documentation

### Setup Environment

```bash
# Create and activate virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Build Commands

```bash
# Build HTML documentation (full build)
make html

# Build with dummy builder (faster, for validation only)
make SPHINXOPTS='-W' dummy

# Build with parallel jobs and treat warnings as errors (CI-like)
make SPHINXOPTS='--color -j 4 -W' dummy

# Build for gettext (internationalization)
make gettext

# Clean build artifacts
make clean
```

The built documentation will be in `_build/html/` (or `_build/dummy/` for dummy builds).

## Validation and Linting

### Pre-commit Hooks

```bash
# Run all pre-commit checks
pre-commit run --all-files

# Install pre-commit hooks
pre-commit install
```

Checks include:
- **codespell**: Spell checking on manual pages (not class reference)
- **fix-byte-order-marker**: Remove BOM from files
- **mixed-line-ending**: Enforce LF line endings

### Custom RST Validation

```bash
# Check for disallowed RST syntax patterns
bash _tools/check-rst.sh
```

This script enforces that trailing `::` shorthand codeblock syntax is not used.

## Repository Structure

```
godot-docs/
├── classes/              # Auto-generated class reference (synced from godot repo)
├── getting_started/      # Beginner tutorials and setup guides
├── tutorials/            # Step-by-step tutorials for various topics
├── about/                # About Godot, licensing, FAQ
├── community/            # Community resources and contribution guides
├── engine_details/       # Technical details about the engine
├── _extensions/          # Custom Sphinx extensions
│   ├── gdscript.py      # GDScript syntax highlighting lexer
│   └── godot_descriptions.py  # Extension for Godot-specific descriptions
├── _static/              # Custom CSS, JS, and static assets
├── _templates/           # Custom Sphinx HTML templates
├── _tools/               # Build and validation scripts
├── conf.py               # Sphinx configuration
└── index.rst             # Documentation entry point
```

## Key Architecture Details

### Class Reference System

The `classes/` directory contains auto-generated API documentation synchronized from the main Godot engine repository via GitHub Actions (`.github/workflows/sync_class_ref.yml`). These files should not be manually edited - changes must be made in the engine source code.

### Custom Sphinx Extensions

Two custom extensions provide Godot-specific functionality:

1. **gdscript.py**: Pygments lexer for GDScript syntax highlighting
2. **godot_descriptions.py**: Handles Godot-specific description rendering

These can be disabled via environment variables:
- `SPHINX_NO_GDSCRIPT=1` - disables GDScript extension
- `SPHINX_NO_DESCRIPTIONS=1` - disables descriptions extension

### Internationalization (i18n)

The documentation supports multiple languages via https://github.com/godotengine/godot-docs-l10n. Translations are managed through Weblate. The `conf.py` contains custom logic to:
- Load localized images from parallel directory structure
- Symlink translated class reference files
- Configure language-specific metadata

Build with i18n tag: `sphinx-build -b html -t i18n . _build/html`

### Theme Customization

Uses `sphinx_rtd_theme` with extensive customizations in `_static/css/custom.css` and `_static/js/custom.js`. The theme supports automatic light/dark mode switching based on browser preferences.

## Writing Documentation

### File Format

All documentation is written in reStructuredText (.rst). Key conventions:

- Use explicit `.. code-block:: gdscript` directives (not trailing `::` shorthand)
- Reference other pages with `:ref:\`label\`` syntax
- Use custom roles for UI elements: `:button:\`Text\``, `:menu:\`Menu\``, `:inspector:\`Property\``

### Common reST Directives

```rst
.. note::
   This is a note block

.. warning::
   This is a warning block

.. code-block:: gdscript

   func example():
       print("GDScript code")

.. image:: img/screenshot.png
   :alt: Alt text

.. seealso::
   Related documentation
```

### Linking Between Pages

```rst
:ref:`doc_getting_started`          # Link to page with that label
:ref:`Custom Text <doc_label>`      # Link with custom text
```

## CI Workflow

GitHub Actions runs on every push/PR:

1. **Style checks**: Pre-commit hooks (codespell, line endings)
2. **Custom RST checks**: `_tools/check-rst.sh`
3. **Sphinx build**: Full build with warnings-as-errors (`-W`)

The CI uses dummy builder for speed since HTML output is not needed for validation.

## Contributing to Documentation

See the official contributing guide: https://contributing.godotengine.org/en/latest/documentation/manual/index.html

Key points:
- Manual documentation goes in `getting_started/`, `tutorials/`, etc.
- Class reference changes must be made in the Godot engine repository
- Follow the writing guidelines for style and formatting
- All contributions are licensed under CC BY 3.0 (except class reference which is MIT)

## Development Tips

- Use `make dummy` during development - it's much faster than `make html`
- Add `-W` flag to catch warnings early: `make SPHINXOPTS='-W' dummy`
- The `-j 4` flag enables parallel builds for faster performance
- Local builds create `_build/` directory (gitignored)
