# Contextos

A biblioteca tem dois assuntos, um por módulo. Eles não se chamam entre si.

| Contexto | Módulo | Funções públicas | Página |
|---|---|---|---|
| S3 | `src/wehandle_aws_utils/s3/utils.py` | `get_s3_client`, `download_file_from_s3`, `upload_file_to_s3`, `get_object_metadata` | [s3.md](s3.md) |
| Secrets Manager | `src/wehandle_aws_utils/secrets_manager/utils.py` | `get_secrets_manager_client`, `fetch_secret_value`, `fetch_secret_json`, `write_secret_to_file` | [secrets-manager.md](secrets-manager.md) |

O padrão comum aos dois: aceitar um `client` pronto (útil em teste), criar um quando falta, e trocar o `ClientError` do botocore por uma exceção própria com base comum (`S3Error`, `SecretsManagerError`). A decisão está em [../adr/0001-excecoes-proprias-no-lugar-do-clienterror.md](../adr/0001-excecoes-proprias-no-lugar-do-clienterror.md).
