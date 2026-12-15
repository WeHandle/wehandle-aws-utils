---
name: versao-em-dois-lugares
description: A versão da biblioteca vive no pyproject.toml e no __version__ do pacote; nada confere que batem, e elas já ficaram diferentes na main.
type: gotcha
status: active
verified: 2026-12-14
verified_commit: 8b180dde0b2089025c4479c244788b98f204d041
cue: Ao preparar um release ou subir a versão.
sources:
  - 'pr:4'
  - 'pr:5'
  - 'commit:c3d3fc6 (chore: bump version to 0.1.2)'
  - 'commit:073a55e (fix: update version to 0.1.2 and adjust S3 client max attempts to 1 ...)'
entities:
  - __version__
  - pyproject.toml
  - src/wehandle_aws_utils/__init__.py
  - .github/workflows/publish.yml
citations:
  - path: pyproject.toml
    anchor: 'version = "0.1.3"'
  - path: src/wehandle_aws_utils/__init__.py
    anchor: "__version__ = '0.1.3'"
  - path: README.md
    anchor: 'Atualize `pyproject.toml` / `__version__`.'
---

A versão está escrita à mão em dois lugares: `version` no `pyproject.toml` e
`__version__` em `src/wehandle_aws_utils/__init__.py`. O README pede para atualizar
os dois. O workflow `.github/workflows/publish.yml` não confere se batem nem se
batem com a tag do release; o pacote sai com a versão do `pyproject.toml`
(o `uv build` lê de lá).

Já aconteceu de ficarem diferentes: o PR #4 (commit `c3d3fc6`) subiu só o
`__version__` para `0.1.2`, e o `pyproject.toml` seguiu em `0.1.0` na `main` até o
PR #5 (commit `073a55e`) acertar os dois. Em 2026-12-14 os dois estão em `0.1.3`.

**Por quê:** quem lê `wehandle_aws_utils.__version__` num serviço pode ver uma
versão diferente da instalada, e um release com o `pyproject.toml` esquecido falha
no `uv publish` ou publica a versão errada (deduzido).

**Como aplicar:**
- No mesmo commit, suba `version` no `pyproject.toml` e `__version__`, e registre no
  `CHANGELOG.md`.
- Use a mesma versão na tag do release (`v<versão>`).
