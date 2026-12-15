# Fluxo: publicação do pacote

> Uma nova versão sai quando alguém publica um release no GitHub (ou dispara o workflow à mão). O workflow roda lint e testes, monta o pacote e publica.

## Gatilho

`.github/workflows/publish.yml`, nos eventos `release` do tipo `published` e `workflow_dispatch`.

## Passos

1. **Antes do release** (manual, segundo o README): subir a versão em dois lugares, `version` no `pyproject.toml` e `__version__` em `src/wehandle_aws_utils/__init__.py`. O README não pede, mas a versão 0.1.3 também entrou no `CHANGELOG.md`; as anteriores não estão lá. Ver [../memory/versao-em-dois-lugares.md](../memory/versao-em-dois-lugares.md).
2. **Criar o release** com tag, por exemplo `v0.2.0`, pelo GitHub.
3. **O workflow** roda em `ubuntu-latest`, com permissões `contents: read`, `packages: write` e `id-token: write`:
   1. `actions/checkout@v6` e `astral-sh/setup-uv@v7` (cache desligado).
   2. `uv sync`.
   3. `uv run ruff check .`
   4. `uv run pytest`
   5. `uv build` (backend `uv_build`, definido no `pyproject.toml`).
   6. `uv publish`.

## Saídas e efeitos

Pacote `wehandle-aws-utils` publicado no índice com a versão do `pyproject.toml`. Quem usa atualiza a dependência (os serviços de documentos declaram uma versão mínima, de 0.1.0 a 0.1.3). O índice é deduzido: o PyPI público tem as versões publicadas (ver [../arquitetura.md](../arquitetura.md#ci-e-publicação)).

## Erros e casos de borda

| Situação | O que acontece |
|---|---|
| Lint ou teste falha | O workflow para antes do `uv build`; nada é publicado |
| Versão do `pyproject.toml` não foi mudada | Deduzido: o índice recusa uma versão que já existe e o `uv publish` falha |
| Tag do release diferente da versão do `pyproject.toml` | Nada no workflow confere; publica a versão do `pyproject.toml` |
| `mypy` com erro | Não é pego: o workflow não roda `mypy` |

Não há workflow em pull request: o primeiro lugar onde lint e testes rodam fora da máquina de quem codou é o release.

## Diagrama

```mermaid
sequenceDiagram
  participant P as Pessoa do time
  participant G as GitHub (release)
  participant W as publish.yml
  participant I as Índice de pacotes
  P->>P: sobe version no pyproject.toml e __version__
  P->>G: publica release com tag
  G->>W: evento release published
  W->>W: uv sync
  W->>W: uv run ruff check .
  W->>W: uv run pytest
  W->>W: uv build
  W->>I: uv publish (id-token)
  I-->>P: nova versão disponível
```
