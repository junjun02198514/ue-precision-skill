# UE Precision Workflow

A portable Codex skill for safe, efficient Unreal Engine editor work. It applies to UMG, Widget Blueprints, general Blueprints, animation graphs, editor assets, and C++ UI integration without assuming a game genre, asset name, plugin, or build command.

## Core idea

Snapshot once, plan compatible edits together, preview when the active interface supports it, make a minimal commit, and run only the verification that the change actually requires.

## Keep local rules local

This repository intentionally contains no project names, private MCP configuration, asset paths, or gameplay rules. Put those in your repository's agent instructions with [`references/project-overlay-template.md`](references/project-overlay-template.md).

## What it does not do

It does not grant write permission, bypass locks, replace source control, force an editor interface, or turn a C++ build into proof that a UI asset is integrated.
