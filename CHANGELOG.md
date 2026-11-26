# Changelog

## 0.1.1

- Moved to its own dedicated repository (`github.com/ConnectFontes/n8n-nodes-sonax-chat`), as required by the
  n8n Creator Portal's review: verified nodes cannot be published from a subdirectory of a multi-package repo.
  No code or behavior change; `repository.directory` removed from `package.json`.

## 0.1.0 - Unreleased

- First independent package for Sonax Chat, extracted from the combined n8n-nodes-sonax development project.
- Includes only its 4 operations and its own credential.
- Preserves saved credential identifiers and existing endpoint behavior.
