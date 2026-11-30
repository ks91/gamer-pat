# GAMER PAT

**Research as a Serious Game** · [日本語](README.ja.md)

GAMER PAT (GAme MastER, Paper Authoring Tutor) is an AI assistant that turns research and academic writing into a role-playing game. This page describes its skills-only ChatGPT plugin, published by Kenji Saito.

It helps researchers and students explore research questions, critically read materials, develop arguments, draft papers, and improve their work through simulated co-author and reviewer feedback.

## Install a private copy

This directory provides the source for a skills-only plugin. Publishing these files on GitHub does not register the plugin in OpenAI's public directory. Creating a private copy through Plugin Creator is a separate process from submitting a public listing; public submission availability may change.

You need a ChatGPT account or workspace where plugin creation and **Plugin Creator** are available. Workspace permissions, including **Use plugins**, may apply. See OpenAI's [Build plugins guide](https://learn.chatgpt.com/docs/build-plugins). If Plugin Creator is unavailable, check with your workspace administrator or consult the current OpenAI documentation.

### 1. Prepare the plugin ZIP

[Download the plugin ZIP](gamer-pat-plugin.zip?raw=true) and continue to step 2. This archive contains the plugin files and excludes macOS metadata such as `.DS_Store` and `__MACOSX`.

To build the ZIP yourself or after editing the source, follow the instructions below.

Download or clone the repository revision containing this directory. If you use GitHub's **Download ZIP**, extract it first: the whole repository ZIP is not the plugin package.

The directory layout is:

- `README.md` and `README.ja.md`: introduction and installation instructions.
- `SUPPORT*`, `PRIVACY*`, and `TERMS*`: support and policy documents.
- `gamer-pat-plugin/`: the plugin package, including its manifests, skill, and icon.

Package the contents of `gamer-pat-plugin/`, including the hidden `.codex-plugin/` directory. Exclude `.DS_Store` and unrelated files. With Python 3 installed, run the following from the **repository root**. It creates (or replaces) `chatgpt-plugin/gamer-pat-plugin.zip`:

```bash
python3 - <<'PYTHON'
from pathlib import Path
from zipfile import ZipFile, ZIP_DEFLATED

root = Path("chatgpt-plugin/gamer-pat-plugin")
output = Path("chatgpt-plugin/gamer-pat-plugin.zip")
assert (root / "plugin.json").is_file(), "Run from the gamer-pat repository root."
with ZipFile(output, "w", ZIP_DEFLATED) as archive:
    for path in sorted(root.rglob("*")):
        if (path.is_file() and not path.is_symlink()
                and not any(part in {".DS_Store", "__MACOSX", "__pycache__"}
                            or part.startswith("._") for part in path.relative_to(root).parts)
                and path.suffix != ".pyc"):
            archive.write(path, path.relative_to(root))
print(output.resolve())
PYTHON
```

The ZIP should contain `plugin.json`, `.codex-plugin/plugin.json`, `skills/instructions/SKILL.md`, its `agents/openai.yaml`, and `assets/gpt-icon.png`, with no extra outer repository directory.

### 2. Ask Plugin Creator to import it

In ChatGPT, select **Plugin Creator** using `@`, attach the ZIP, and ask:

> Register the attached GAMER PAT package as a private plugin for my own use. Preserve its instructions and bundled files. Do not publish it to the public directory or share it with others.

Review the resulting name, instructions, and access scope. In a managed workspace, the copy may belong to that workspace; private does not necessarily mean invisible to workspace administrators.

This is the intended installation route. Importing this exact package in another user's account has not yet been verified, and availability depends on that user's environment. If importing fails, keep the reported error and include it in a support request without personal or confidential information.

### 3. Try the installed copy

Start a new conversation, select **GAMER PAT** using `@`, and try the prompts below. Check that it responds in your language and provides research guidance and simulated reviewer feedback. Importing a copy does not create a GitHub synchronization setup; to use a later revision, ask Plugin Creator to update the existing private copy with the new package and verify the result.

## Example prompts

Select the plugin where it is available and try:

- “Let's start a game. Help me explore a topic for my master's thesis.”
- “Ask one reviewer to review this draft.”
- “Help me build a paper outline around this research question.”

Search, file creation, and LaTeX compilation depend on tools available in your host environment. The plugin contains no dedicated search service or MCP server. Verify references, facts, and calculations against original sources. In-game ratings do not guarantee publication or degree approval. Follow institutional and venue policies on AI use.

[Source and project information](https://github.com/ks91/gamer-pat) · [Support](SUPPORT.md) · [Privacy policy](PRIVACY.md) · [Terms of use](TERMS.md)

Availability depends on the host platform and its distribution settings.
