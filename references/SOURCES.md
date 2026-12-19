# Reference map — PAWN / SA-MP / open.mp

This skill is a compact working guide, not a mirrored copy of the full documentation. Use the linked documentation as the authority for exhaustive API details and version-specific behavior.

## Primary official documentation

- open.mp documentation: https://open.mp/docs/
- Scripting basics: https://open.mp/docs/scripting/resources/start
- Language documentation: https://open.mp/docs/scripting/language/
- Variables and tags: https://open.mp/docs/scripting/language/Variables
- Initialisers / native / public / forward: https://open.mp/docs/scripting/language/Initialisers
- Callback sequence: https://open.mp/docs/scripting/resources/callbacks-sequence
- Glossary: https://open.mp/docs/scripting/resources/glossary
- FAQ: https://open.mp/docs/faq
- Plugin development guide: https://open.mp/docs/tutorials/PluginDevelopmentGuide

## Legacy SA-MP reference

- SA-MP Wiki archive: https://wiki.sa-mp.cc/
- Callback category: https://wiki.sa-mp.cc/wiki/Category_Scripting_Callbacks.html

## Pawn language

- Compuphase Pawn project: https://www.compuphase.com/pawn/
- Pawn documentation and downloads are maintained from the project site. Check compiler version and dialect compatibility before relying on a language feature.

## Practical source-verification protocol

For any native, callback, include, plugin API, or compiler behavior:
1. Search the exact symbol name.
2. Confirm signature, parameters, return semantics, and version banner.
3. Confirm whether it is built into the server, declared in an include, or supplied by a plugin/component.
4. Confirm the user's runtime and installed dependency version.
5. If docs are unclear, inspect the actual `.inc` declaration and plugin repository/source.

Do not scrape or reproduce the entire documentation corpus into a prompt. Fetch only the relevant page or source file for the current question. This keeps the skill compact and reduces stale duplicated reference material.
