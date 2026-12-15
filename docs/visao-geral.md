# Visão geral

## O que faz

O `wehandle-aws-utils` é uma biblioteca Python (pacote `wehandle_aws_utils`) com dois grupos de funções sobre o boto3:

- **S3**: baixar um objeto para o disco, subir um arquivo do disco e ler os metadados de um objeto (`download_file_from_s3`, `upload_file_to_s3`, `get_object_metadata` em `src/wehandle_aws_utils/s3/utils.py`).
- **Secrets Manager**: ler um segredo como texto, bytes ou JSON e gravar o segredo num arquivo com permissão restrita (`fetch_secret_value`, `fetch_secret_json`, `write_secret_to_file` em `src/wehandle_aws_utils/secrets_manager/utils.py`).

Segundo os docstrings dos dois módulos, o objetivo é tirar dos serviços a lógica repetida de chamar a AWS e tratar falhas comuns. Cada falha conhecida vira uma exceção própria (`S3FileNotFoundError`, `SecretNotFoundError` etc.), e o serviço decide se tenta de novo ou desiste.

A biblioteca não tem ponto de entrada, servidor nem tarefa agendada. Ela só roda dentro do processo de quem a importa.

## Para quem

Para os times que escrevem serviços Python na AWS. O `pyproject.toml` a descreve como "utilitários relacionados a AWS do time de automação".

Uma busca de código na organização em 2026-12-14 achou a dependência `wehandle-aws-utils` no `pyproject.toml` de seis serviços de documentos: `document-optimization-service`, `document-backoffice` e `document-extract-service` (versão mínima 0.1.3), `document-signature-service` e `document-classifier-service` (mínima 0.1.0) e `document-classification-service` (de 0.1.0 até antes de 0.2.0). A lista completa de quem usa é a confirmar.

## Como entra no produto

```mermaid
flowchart LR
  subgraph Servico["Serviço Python (ex.: serviço de documentos)"]
    C[Código do serviço]
    L[wehandle_aws_utils]
  end
  C -->|download_file_from_s3 / upload_file_to_s3| L
  C -->|fetch_secret_json / write_secret_to_file| L
  L -->|boto3 s3| S3[(Amazon S3)]
  L -->|boto3 secretsmanager| SM[(AWS Secrets Manager)]
  L -.->|exceções próprias| C
```

## Contextos

| Contexto | O que resolve | Página |
|---|---|---|
| S3 | Download com retentativa, upload, metadados | [contextos/s3.md](contextos/s3.md) |
| Secrets Manager | Ler segredo e gravar em arquivo | [contextos/secrets-manager.md](contextos/secrets-manager.md) |

## O que fica fora

- Credenciais e região da AWS: a biblioteca usa a cadeia padrão do boto3 (variáveis de ambiente, perfil, papel da máquina). Ela não lê configuração própria.
- Listar, apagar ou copiar objetos no S3, URL assinada, criar ou girar segredo: não existem no código.
- Retentativa no upload e nos metadados: só o download tem laço próprio (ver [adr/0002-retentativa-no-laco-proprio-do-download.md](adr/0002-retentativa-no-laco-proprio-do-download.md)).
- Log no Secrets Manager: o módulo de segredos não registra nada; o de S3 registra bucket, chave e tempo pelo logger `wehandle_aws_utils.s3`.
