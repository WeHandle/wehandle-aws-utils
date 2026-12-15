# ADR 0002: retentativa do download no laço próprio da biblioteca

- **Status:** proposto
- **Data:** 2026-02-26 (commit `073a55e`, PR #5)
- **Decisores:** a confirmar com o time de automação (o commit é de Márcio Dantas)

## Contexto

`download_file_from_s3` já tinha um laço próprio de tentativas com espera crescente desde a primeira versão do módulo. O cliente S3, criado por `get_s3_client` com `S3Config`, também tentava de novo dentro de cada chamada, com `max_attempts=10` no botocore. O PR #5 veio da branch `hotfix/fix-long-waiting-download-s3`, e a mensagem do commit diz que o ajuste era para o download não ficar preso num laço eterno.

## Decisão

Baixar a retentativa do botocore para `S3Config.max_attempts = 1` e deixar a retentativa do download com o laço da biblioteca: até `max_attempts=5` chamadas, espera `base_sleep_seconds * 2 ** (tentativa - 1)` com teto de 30 s, e parada imediata em `NoSuchKey` e `AccessDenied`. Código em `src/wehandle_aws_utils/s3/utils.py`.

## Alternativas

- Manter as duas camadas com valor alto (o estado antes do PR #5): no pior caso, multiplicava as tentativas e o tempo de espera.
- Tirar o laço próprio e confiar só no botocore (deduzido; não há sinal no código de que foi considerada). Perderia a parada imediata em ausência e acesso negado e o log por tentativa.

## Consequências

- O tempo do pior caso do download fica mais previsível, mas ainda soma as duas camadas. O que o `1` quer dizer no botocore está a confirmar: [../memory/s3config-max-attempts-conta-retentativas.md](../memory/s3config-max-attempts-conta-retentativas.md).
- `upload_file_to_s3` e `get_object_metadata` não têm laço próprio, então ficaram só com a retentativa mínima do botocore desde essa mudança (deduzido).
- O ajuste vale para quem usa o cliente padrão. Quem passa `client` ou `config` próprios define a própria retentativa.
