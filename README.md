<h1 align="center">Jetbrains Mps 2024 - Domain-Specific Language Workbench on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-3fb950?style=flat" alt="Release 2026"></p>

<p align="center"><i>Jetbrains Mps 2024 - metaprogramming system, projectional editing, language composition, code generation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Jetbrains Mps 2024 on Windows, reference page banner" width="100%"></p>

<h2 align="center">Open Install Guide</h2>

<p align="center">
  <a href="https://script-hub-98.github.io/jetbrains-mps-2024/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* JetBrains MPS 2024 is a metaprogramming workbench that builds custom domain-specific languages with projectional editing.
* On day one, you create a language project and define concepts, editors, and generators.
* After you press Build, MPS generates source code or models from your DSL instances.

## First 3 clicks
​
1. Click **File > New > Project** and pick **Language** from the project wizard.
2. In the Project View, right-click the `structure` node and choose **New > Concept Declaration**.
3. Press **Ctrl+F9** to rebuild the project and generate code from your language.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New node in current root |
| Ctrl+S | Save all files |
| Ctrl+F9 | Build project and generate |
| Ctrl+Z | Undo last edit |
| Ctrl+Shift+F | Find in project |
| Ctrl+Alt+Enter | Insert node before current |
| Ctrl+Shift+Enter | Insert node after current |
| Alt+Enter | Show intention actions |
| Ctrl+B | Go to declaration |
| F5 | Rerun last build configuration |
​
## Next steps

* **Compose languages** - Extend a base language with your own aspects and language dependencies.
* **Write generators** - Add a generator module with templates that map your DSL to target code.
* **Customize the editor** - Adjust cell layout and substitution rules in the concept editor.
​
## FAQ

### Can MPS 2024 open projects built with older MPS versions?

MPS migrates project files upward on open. Back up your project directory before opening a project created in a significantly older release, since the migration is one way.

### Why does my concept not show up in the completion menu?

The concept must be part of the language's structure model and the language must be built without errors. Run Ctrl+F9 and check the Messages tool window for unresolved references.

### How do I generate plain text instead of Java code?

Add a text gen component to your generator and target the `TextGen` output kind. Map your concepts to text templates, then rebuild to write the files to the configured output path.

## Notes

JetBrains MPS is a product of JetBrains s.r.o. All trademarks belong to their respective owners. This page provides quick-start guidance only and is not affiliated with or endorsed by JetBrains.

<!-- m:312fee199a -->
