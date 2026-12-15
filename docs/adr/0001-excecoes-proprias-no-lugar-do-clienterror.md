# ADR 0001: exceções próprias no lugar do ClientError

- **Status:** proposto
- **Data:** 2025-12-17 (commits `b80c18e` e `0596f25`, que trouxeram os módulos de S3 e de segredos)
- **Decisores:** a confirmar com o time de automação (os commits são de Leonardo Pinheiro)

## Contexto

Os serviços chamam o S3 e o Secrets Manager pelo boto3, que sinaliza quase toda falha com um único `botocore.exceptions.ClientError` e um código em texto dentro da resposta. O docstring do módulo de segredos diz que ele junta a lógica repetida nos serviços, inclusive o tratamento das falhas comuns. O do módulo de S3 diz que o objetivo é centralizar essa lógica e deixar o chamador decidir quando a operação vale nova tentativa.

## Decisão

Cada módulo tem uma exceção base e filhas por tipo de falha, e traduz o `ClientError` nelas, guardando o original em `__cause__`:

- S3 (`src/wehandle_aws_utils/s3/utils.py`): `S3Error` → `S3FileNotFoundError`, `S3AccessDeniedError`, `S3DownloadError`, `S3UploadError`. A tradução usa `_extract_error_code`.
- Secrets Manager (`src/wehandle_aws_utils/secrets_manager/utils.py`): `SecretsManagerError` → `SecretNotFoundError`, `SecretAccessDeniedError`, `SecretDecryptionError`, `SecretRetrievalError`. A tradução fica em `_raise_from_client_error`.

Exceção: `get_object_metadata` não lança; devolve `None` em qualquer erro.

## Alternativas

- Deixar o `ClientError` subir e cada serviço ler o código (o que havia antes, segundo o docstring; deduzido).
- Uma exceção única da biblioteca com o código como atributo (não há sinal no código de que foi considerada; deduzido).

## Consequências

- O serviço trata ausência e acesso negado como falha definitiva e o resto como falha que pode passar, sem conhecer os códigos da AWS.
- A tradução depende de acertar o código que a AWS manda. Código diferente do esperado cai na exceção geral: ver [../memory/download-de-objeto-inexistente-vira-s3downloaderror.md](../memory/download-de-objeto-inexistente-vira-s3downloaderror.md).
- Erros fora do `ClientError` têm tratamento desigual: no download e no upload do S3 viram `S3DownloadError` ou `S3UploadError`; no Secrets Manager sobem como estão.
- `upload_file_to_s3` lança `FileNotFoundError` do Python, fora da hierarquia `S3Error`, quando o arquivo local falta.
