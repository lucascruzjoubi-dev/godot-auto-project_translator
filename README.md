# Auto Project Translator for Godot 4

An editor plugin for **Godot 4** that automatically translates **scene node names, GDScript variables, functions, comments, and project files** (from Portuguese to English) with a built-in interactive review window before applying changes.

*(Um plugin para o editor do **Godot 4** que traduz automaticamente **nomes de nós das cenas, variáveis, funções, comentários em GDScript e arquivos do projeto** com uma janela de revisão editável antes de aplicar as alterações).*

---

## Features / Recursos
* **Node & Scene Refactoring:** Renames custom nodes inside `.tscn` files (`PascalCase`) while preserving native Godot classes (`Sprite2D`, `CharacterBody2D`, `CollisionShape2D`, etc.) and `.uid` references.
* **GDScript Translation:** Translates variable names, functions (`snake_case`), comments, and updates `$NodePath` / `res://` file references automatically.
* **Interactive Review UI:** Opens a Tkinter table with real-time progress (`0% - 100%`) where you can double-click any translated item to edit it before applying.
* **Local Cache:** Saves translations locally in `cache_traducoes.json` for instant subsequent runs.

## Requirements / Requisitos
* **Godot 4.x**
* **Python 3.8+** installed and available in system PATH (uses only Python standard libraries — no external `pip` packages required).

## Installation / Instalação
1. Copy the `addons/auto_translator` folder into your project's `res://addons/` directory.
2. Open Godot and go to **Project > Project Settings > Plugins**.
3. Enable **Auto Project Translator**.

## Usage / Como Usar
1. **Always backup or commit your project with Git before running.**
2. Close open scene and script tabs in the Godot editor (`Right-click tab > Close All`).
3. Click the **Translate Project** button on the top toolbar.
4. Wait for the progress bar to reach `100%`, review or edit any name in the table by double-clicking it, and click **Confirmar e Aplicar no Godot**.

## License
MIT License
