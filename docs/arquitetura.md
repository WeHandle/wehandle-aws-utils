# Arquitetura

## Módulos

| Módulo | Arquivo | O que tem |
|---|---|---|
| `wehandle_aws_utils` | `src/wehandle_aws_utils/__init__.py` | Só o `__version__` |
| `wehandle_aws_utils.s3.utils` | `src/wehandle_aws_utils/s3/utils.py` | Exceções `S3*`, `S3Config`, `TransferSettings`, `get_s3_client`, `download_file_from_s3`, `upload_file_to_s3`, `get_object_metadata` |
| `wehandle_aws_utils.secrets_manager.utils` | `src/wehandle_aws_utils/secrets_manager/utils.py` | Exceções `Secret*`, `SecretsManagerConfig`, `get_secrets_manager_client`, `fetch_secret_value`, `fetch_secret_json`, `write_secret_to_file` |

As pastas `s3/` e `secrets_manager/` não têm `__init__.py`. O import funciona como pacote de namespace (`from wehandle_aws_utils.s3 import utils`), como mostram os testes e o README. O arquivo `src/wehandle_aws_utils/py.typed` marca o pacote como tipado para o mypy de quem importa.

O pacote mudou de nome duas vezes e de estrutura uma vez, em três commits de 2025-12-19. Ele começou como `automation_aws_utils`, com os arquivos `s3_utils.py` e `secrets_manager.py`. Virou `aws_utils` (commit `55a39e0`), ganhou as pastas `s3/` e `secrets_manager/` com `utils.py` (commit `4d5e442`) e passou a `wehandle_aws_utils` (commit `7567882`, "Renamed to wehandle-aws-utils").

Cada módulo declara a API pública em `__all__`. Funções com `_` no começo (`_extract_error_code`, `_cached_client`, `_raise_from_client_error`) são internas.

## Entradas

Não há entrada própria. Quem chama é o código do serviço que importa a biblioteca. As funções que falam com a AWS (`download_file_from_s3`, `upload_file_to_s3`, `get_object_metadata`, `fetch_secret_value`, `fetch_secret_json`, `write_secret_to_file`) aceitam um `client` já pronto; sem ele, a biblioteca cria um.

## Dependências externas

- `boto3` e `botocore`, sem versão fixa em `pyproject.toml`.
- Amazon S3 e AWS Secrets Manager, pela cadeia padrão de credenciais do boto3.
- Python `>=3.11` (`requires-python` e `.python-version`).

## Configuração padrão do boto3

| Onde | Valor | Efeito |
|---|---|---|
| `S3Config` | `max_attempts=1`, `mode='standard'` | Retentativa do próprio botocore no cliente S3. O que o `1` quer dizer está em [memory/s3config-max-attempts-conta-retentativas.md](memory/s3config-max-attempts-conta-retentativas.md) |
| `S3Config` | `connect_timeout=10`, `read_timeout=120` (segundos) | Tempo máximo para conectar e para esperar resposta |
| `S3Config` | `tcp_keepalive=True`, `max_pool_connections=50` | Conexões reaproveitadas |
| `TransferSettings` | `multipart_threshold` e `multipart_chunksize` de 8 MiB, `max_concurrency=8`, `use_threads=True` | Arquivo maior que 8 MiB vai em partes, até 8 em paralelo |
| `download_file_from_s3` | `max_attempts=5`, `base_sleep_seconds=1.0`, espera máxima de 30 s | Laço próprio de retentativa do download |
| `write_secret_to_file` | `file_permissions=0o600`, `encoding="utf-8"` | Arquivo do segredo legível só pelo dono |
| `_cached_client` | `lru_cache(maxsize=8)` | Até 8 clientes de Secrets Manager guardados por par região e perfil |

`_DEFAULT_BOTO_CONFIG` e `_DEFAULT_TRANSFER_CONFIG` são montados uma vez, quando o módulo de S3 é importado. O cliente de S3, ao contrário do de segredos, não é guardado: `get_s3_client` cria um cliente novo a cada chamada sem `client`.

## Qualidade

- Testes em `tests/` com `pytest`, usando clientes falsos (`DummyClient`, `StubSecretsManagerClient`). Nenhum teste chama a AWS.
- `ruff` com as regras `E`, `F`, `I`, `UP`, `B` e linha de 100 colunas.
- `mypy` em modo `strict`, configurado no `pyproject.toml`, mas **não roda no CI** (só no README, como comando local).

## CI e publicação

- Só existe um workflow: `.github/workflows/publish.yml`. Ele roda quando um release é publicado no GitHub ou à mão (`workflow_dispatch`). Faz `uv sync`, `uv run ruff check .`, `uv run pytest`, `uv build` e `uv publish`.
- **Não há check em pull request.** Lint e testes só rodam na hora de publicar.
- O job pede `id-token: write`, o que indica publicação confiável, sem senha guardada no repositório (deduzido: o workflow não usa nenhum segredo). O `uv publish` está sem destino explícito, e os serviços que usam declaram só o nome e a versão mínima no `pyproject.toml`, sem índice próprio. Em 2026-12-14 o PyPI público tinha as versões 0.1.0, 0.1.2 e 0.1.3 do pacote (conferido no PyPI, não no código). Que o workflow publica lá é deduzido: é o destino padrão do `uv publish`.
- Dependabot (`.github/dependabot.yml`) abre PR semanal para `uv` e `github-actions`.
- Passo a passo em [fluxos/publicacao-do-pacote.md](fluxos/publicacao-do-pacote.md).
