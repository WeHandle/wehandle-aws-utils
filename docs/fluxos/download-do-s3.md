# Fluxo: download do S3

> Baixa um objeto do S3 para um caminho local, tentando de novo com espera crescente quando a falha parece passageira, e para na hora quando o objeto falta ou o acesso é negado.

## Gatilho

O serviço chama `download_file_from_s3(bucket_name, s3_key, destination)` em `src/wehandle_aws_utils/s3/utils.py`. Parâmetros opcionais: `client`, `transfer_config`, `max_attempts` (padrão 5) e `base_sleep_seconds` (padrão 1.0).

## Passos

1. **Valida os parâmetros.** `max_attempts < 1` ou `base_sleep_seconds <= 0` lançam `ValueError`.
2. **Prepara o cliente e a transferência.** Sem `client`, chama `get_s3_client()`, que cria um cliente com `_DEFAULT_BOTO_CONFIG`. Sem `transfer_config`, usa `_DEFAULT_TRANSFER_CONFIG` (partes de 8 MiB, até 8 em paralelo).
3. **Cria a pasta de destino** com `mkdir(parents=True, exist_ok=True)`.
4. **Tenta baixar** com `client.download_file(bucket, chave, destino, Config=transfer_config)` e registra em `INFO` a tentativa e, no sucesso, o tempo gasto.
5. **No sucesso**, devolve o `Path` do destino.
6. **Na falha**, decide pelo tipo do erro (tabela abaixo). Quando tenta de novo, espera `base_sleep_seconds * 2 ** (tentativa - 1)`, com teto de 30 s. Com os padrões, as esperas são 1, 2, 4 e 8 s: no máximo 15 s de espera antes do erro final, fora o tempo das chamadas.

## Saídas e efeitos

Arquivo gravado em `destination`. Pastas que faltavam ficam criadas mesmo se o download falhar.

## Erros e casos de borda

| Situação | O que acontece |
|---|---|
| `ConnectTimeoutError`, `ReadTimeoutError`, `EndpointConnectionError` | Nova tentativa; na última, `S3DownloadError` "due to connection errors" |
| `ClientError` com código `NoSuchKey` | `S3FileNotFoundError` na hora |
| `ClientError` com código `AccessDenied` | `S3AccessDeniedError` na hora |
| Outro `ClientError` | Nova tentativa; na última, `S3DownloadError` com o código do erro |
| Qualquer outra exceção | Nova tentativa; na última, `S3DownloadError` |
| Objeto que não existe | Esperado: `S3FileNotFoundError`. A confirmar se o boto3 responde `NoSuchKey` nesse caso ([../memory/download-de-objeto-inexistente-vira-s3downloaderror.md](../memory/download-de-objeto-inexistente-vira-s3downloaderror.md)) |

Cada chamada a `client.download_file` ainda tem a retentativa interna do botocore, configurada em `S3Config.max_attempts` ([../memory/s3config-max-attempts-conta-retentativas.md](../memory/s3config-max-attempts-conta-retentativas.md)).

## Diagrama

```mermaid
sequenceDiagram
  participant S as Serviço
  participant D as download_file_from_s3
  participant C as Cliente boto3 S3
  participant A as Amazon S3
  S->>D: download_file_from_s3(bucket, chave, destino)
  D->>D: valida max_attempts e base_sleep_seconds
  D->>D: get_s3_client() (se não veio client)
  D->>D: mkdir da pasta de destino
  loop até max_attempts
    D->>C: download_file(bucket, chave, destino, Config)
    C->>A: GET (com retentativa interna do botocore)
    alt sucesso
      A-->>C: conteúdo
      C-->>D: ok
      D-->>S: Path do destino
    else NoSuchKey ou AccessDenied
      C-->>D: ClientError
      D-->>S: S3FileNotFoundError ou S3AccessDeniedError
    else outra falha
      C-->>D: erro
      D->>D: espera min(base * 2^(n-1), 30 s)
    end
  end
  D-->>S: S3DownloadError (tentativas esgotadas)
```
