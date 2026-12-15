# Contexto: Secrets Manager

## O que resolve

Ler um segredo do AWS Secrets Manager como texto, bytes ou JSON, e gravar o segredo num arquivo com permissão restrita, para bibliotecas de terceiros que só aceitam credencial em arquivo. O docstring do módulo cita como exemplo o SDK do Google Vertex AI. Código em `src/wehandle_aws_utils/secrets_manager/utils.py`.

## Quem usa

Serviços que guardam credenciais de terceiros no Secrets Manager. O README dá como exemplo uma credencial do Google gravada em `/tmp`.

## Código

| Símbolo | O que faz |
|---|---|
| `get_secrets_manager_client(region_name=None, profile_name=None)` | Devolve o cliente guardado por `_cached_client` para esse par região e perfil |
| `SecretsManagerConfig.create_client()` | Mesmo cliente guardado, a partir de um objeto de configuração |
| `_cached_client(region_name, profile_name)` | Com `lru_cache(maxsize=8)`: cria uma `boto3.session.Session` (com o perfil, se houver) e o cliente `secretsmanager` |
| `fetch_secret_value(secret_id, ..., version_stage=None)` | Chama `get_secret_value`. Devolve `SecretString` (texto) ou `SecretBinary` passado por `base64.b64decode` (bytes) |
| `fetch_secret_json(secret_id, ...)` | Chama `fetch_secret_value`, decodifica bytes em UTF-8 e faz `json.loads`. Exige um objeto JSON |
| `write_secret_to_file(secret_id, destination, ...)` | Chama `fetch_secret_value`, cria a pasta, grava texto ou bytes e aplica `os.chmod` com `0o600` por padrão. Fluxo em [../fluxos/segredo-para-arquivo.md](../fluxos/segredo-para-arquivo.md) |
| `_raise_from_client_error(secret_id, exc)` | Traduz o código do `ClientError` numa exceção própria |

## Regras

| Situação | Resultado |
|---|---|
| Código `ResourceNotFoundException` | `SecretNotFoundError` |
| Código `AccessDeniedException` ou `AccessDenied` | `SecretAccessDeniedError` |
| Código `DecryptionFailureException` | `SecretDecryptionError` |
| Outro `ClientError` | `SecretRetrievalError` |
| Resposta sem `SecretString` e sem `SecretBinary` | `SecretRetrievalError` |
| `fetch_secret_json` com texto que não é JSON | `SecretRetrievalError` |
| `fetch_secret_json` com JSON que não é objeto (lista, número) | `SecretRetrievalError` |
| `version_stage` informado | Vai como `VersionStage` no pedido (ex.: `AWSCURRENT`, como no teste) |
| `file_permissions=None` | Não muda a permissão do arquivo |

Todas as exceções herdam de `SecretsManagerError`. Não há retentativa própria: só a padrão do boto3.

## Pontos de atenção

- **`SecretBinary` é decodificado de base64 pela biblioteca.** Se o boto3 já entrega os bytes decodificados, o segredo binário sai errado ou dá erro. A confirmar: [../memory/secretbinary-decodificado-duas-vezes.md](../memory/secretbinary-decodificado-duas-vezes.md).
- **Quando há `client`, `region_name` e `profile_name` são ignorados.** Eles só valem para escolher o cliente guardado.
- **O cliente guardado vive o processo todo.** A biblioteca não recria o cliente. Se a credencial é temporária, a renovação fica com o provedor de credenciais do boto3 (deduzido do comportamento padrão do boto3, a confirmar).
- **A permissão vem depois da gravação.** O arquivo é escrito e só depois recebe `chmod`. No Windows, `os.chmod` só controla o atributo de somente leitura, e `0o600` não restringe quem lê (deduzido do comportamento do Python).
- O arquivo gravado contém o segredo em claro. Apagar o arquivo é responsabilidade de quem chamou.
- O módulo não registra log nenhum, então o valor do segredo não vai para o log.
