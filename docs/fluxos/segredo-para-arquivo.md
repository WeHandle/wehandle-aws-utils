# Fluxo: segredo para arquivo

> Lê um segredo do Secrets Manager e grava o conteúdo num arquivo local com permissão restrita, para SDKs que só aceitam credencial em arquivo.

## Gatilho

O serviço chama `write_secret_to_file(secret_id, destination)` em `src/wehandle_aws_utils/secrets_manager/utils.py`. Parâmetros opcionais: `client`, `region_name`, `profile_name`, `version_stage`, `encoding` (padrão `utf-8`) e `file_permissions` (padrão `0o600`).

## Passos

1. **Busca o segredo** com `fetch_secret_value`:
   1. Sem `client`, pega o cliente guardado de `get_secrets_manager_client(region_name, profile_name)`.
   2. Monta o pedido com `SecretId` e, se houver, `VersionStage`.
   3. Chama `client.get_secret_value`. Em `ClientError`, `_raise_from_client_error` lança a exceção própria.
   4. Devolve `SecretString` como texto; senão, `SecretBinary` passado por `base64.b64decode`; senão, `SecretRetrievalError`.
2. **Cria a pasta de destino** com `mkdir(parents=True, exist_ok=True)`.
3. **Grava**: bytes com `write_bytes`, texto com `write_text(encoding=...)`.
4. **Restringe a permissão** com `os.chmod(destino, file_permissions)`, se `file_permissions` não for `None`.
5. **Devolve** o `Path` do arquivo.

## Saídas e efeitos

Arquivo com o segredo em claro no caminho pedido. Arquivo que já existia é sobrescrito.

## Erros e casos de borda

| Situação | O que acontece |
|---|---|
| Segredo não existe | `SecretNotFoundError`, nada é gravado |
| Acesso negado | `SecretAccessDeniedError`, nada é gravado |
| Falha ao decifrar | `SecretDecryptionError`, nada é gravado |
| Outro erro da AWS ou resposta vazia | `SecretRetrievalError`, nada é gravado |
| Segredo binário | Passa por `base64.b64decode` antes de gravar; a confirmar se isso está certo ([../memory/secretbinary-decodificado-duas-vezes.md](../memory/secretbinary-decodificado-duas-vezes.md)) |
| Windows | `os.chmod` com `0o600` não restringe a leitura (deduzido) |

## Diagrama

```mermaid
sequenceDiagram
  participant S as Serviço
  participant W as write_secret_to_file
  participant F as fetch_secret_value
  participant C as Cliente secretsmanager (guardado)
  participant SM as AWS Secrets Manager
  participant D as Disco local
  S->>W: write_secret_to_file(secret_id, destino)
  W->>F: fetch_secret_value(secret_id, ...)
  F->>F: get_secrets_manager_client(região, perfil), se não veio client
  F->>C: get_secret_value(SecretId, VersionStage?)
  C->>SM: GetSecretValue
  alt erro da AWS
    SM-->>C: ClientError
    F-->>S: SecretNotFoundError / SecretAccessDeniedError / SecretDecryptionError / SecretRetrievalError
  else sucesso
    SM-->>C: SecretString ou SecretBinary
    F-->>W: texto ou bytes
    W->>D: mkdir, write_text ou write_bytes
    W->>D: chmod 0o600
    W-->>S: Path do arquivo
  end
```
