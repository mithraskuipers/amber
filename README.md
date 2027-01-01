# Amber

*A local model archive for Hugging Face and Civitai.*

![Amber logo with a neural network bug preserved in amber](assets/amber.png)

**Amber** is a local model archive for Hugging Face and Civitai. It downloads selected model files and keeps a searchable record of their source, version, files, and available metadata.

## Archive models

- Paste a Hugging Face or Civitai link, review the recommended files, and choose where to save them.
- Downloads run in the background, can be cancelled, and resume when retried.
- Hugging Face downloads are pinned to the resolved commit. Amber records the repo, requested revision, commit, author, tags, structured model-card metadata, selected file names and sizes, and available hashes.
- Civitai entries retain version details, file metadata, and preview images when available.
- Browse and search the local archive, inspect saved details, and reconnect entries after moving model files.
- Optional Hugging Face and Civitai credentials support gated or restricted downloads.
- A terminal workflow is available for Hugging Face downloads.

The structured Hugging Face model-card metadata is recorded with each archive. The full README text is included when it is selected as a repository file.

## Run on Windows

Launch `start.bat` to start Amber. On first run, it creates `.venv`, installs `huggingface_hub`, and opens the local web interface. Pass `cli` to use the terminal workflow:

```bat
start.bat
start.bat cli
```

The server binds to loopback (`127.0.0.1`) on an available port from 8765 through 8785. The private library, downloads, credentials, and local settings are excluded from Git.

## Project map

| File | Role |
| --- | --- |
| `server.py` | Local HTTP server, JSON API, job lifecycle, file browsing, and download orchestration |
| `core.py` | Hugging Face setup, configuration, target parsing, file selection, and terminal workflow |
| `civitai.py` | Civitai URL parsing, API lookups, authenticated downloads, and preview retrieval |
| `worker.py` | Isolated child process for Civitai download work and progress reporting |
| `library.py` | Local archive metadata, storage location, and model record updates |
| `web/index.html` | Amber downloader interface |
| `web/library.html` | Searchable visual archive and model detail view |
