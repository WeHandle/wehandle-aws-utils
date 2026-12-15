# Glossário

| Termo | No código | O que é |
|---|---|---|
| Bucket | `bucket_name` | Nome do bucket no S3 |
| Chave do objeto | `s3_key` | Caminho do objeto dentro do bucket |
| Destino | `destination` | Caminho local onde o arquivo baixado ou o segredo é gravado |
| Configuração do cliente S3 | `S3Config`, `to_botocore_config()`, `_DEFAULT_BOTO_CONFIG` | Retentativa interna, tempos limite e conexões do cliente boto3 |
| Transferência em partes (multipart) | `TransferSettings`, `to_transfer_config()`, `_DEFAULT_TRANSFER_CONFIG` | Divide arquivos acima de 8 MiB em partes enviadas ou baixadas em paralelo |
| Tentativa | `max_attempts` | No download, número total de chamadas do laço próprio. Em `S3Config`, valor passado ao botocore (ver [memory/s3config-max-attempts-conta-retentativas.md](memory/s3config-max-attempts-conta-retentativas.md)) |
| Espera crescente (backoff exponencial) | `base_sleep_seconds` | Espera de 1, 2, 4, 8 s... entre tentativas do download, com teto de 30 s |
| Metadados do objeto | `get_object_metadata`, `head_object` | Resposta do `HeadObject`: tamanho, tipo, data etc., sem baixar o arquivo |
| Código de erro da AWS | `_extract_error_code`, `response['Error']['Code']` | Texto como `NoSuchKey`, `AccessDenied`, `ResourceNotFoundException` |
| Exceção própria | `S3Error`, `SecretsManagerError` e filhas | Erro da biblioteca que diz se a falha é ausência, acesso negado ou falha geral |
| Segredo | `secret_id` | Nome ou ARN do segredo no Secrets Manager |
| Estágio da versão | `version_stage`, `VersionStage` | Qual versão do segredo ler, por exemplo `AWSCURRENT` |
| Segredo em texto | `SecretString` | Campo da resposta com o segredo em texto (às vezes JSON) |
| Segredo binário | `SecretBinary` | Campo da resposta com o segredo em bytes |
| Perfil da AWS | `profile_name` | Perfil local de credenciais usado para criar a sessão do boto3 |
| Cliente guardado | `_cached_client` | Cliente de Secrets Manager reaproveitado por par região e perfil (`lru_cache`) |
| Permissão do arquivo | `file_permissions` | Modo Unix aplicado com `os.chmod`; padrão `0o600` (só o dono lê e escreve) |
