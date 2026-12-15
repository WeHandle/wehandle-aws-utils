---
name: s3config-max-attempts-conta-retentativas
description: S3Config.max_attempts=1 foi posto para o download não ficar preso em laço; no botocore a chave max_attempts pode contar retentativas, não chamadas, e o laço de download_file_from_s3 multiplica as duas camadas.
type: gotcha
status: active
verified: 2026-12-14
verified_commit: 8b180dde0b2089025c4479c244788b98f204d041
cue: Ao mudar S3Config, max_attempts do download ou o tempo limite do cliente S3.
sources:
  - 'pr:5'
  - 'commit:073a55e (fix: update version to 0.1.2 and adjust S3 client max attempts to 1 so it doesnt get stuck in an eternal loop)'
entities:
  - S3Config
  - download_file_from_s3
  - get_s3_client
  - _DEFAULT_BOTO_CONFIG
  - src/wehandle_aws_utils/s3/utils.py
citations:
  - path: src/wehandle_aws_utils/s3/utils.py
    anchor: 'max_attempts: int = 1'
  - path: src/wehandle_aws_utils/s3/utils.py
    anchor: "retries={'max_attempts': self.max_attempts, 'mode': 'standard'},"
  - path: src/wehandle_aws_utils/s3/utils.py
    anchor: 'max_attempts: int = 5,'
  - path: src/wehandle_aws_utils/s3/utils.py
    anchor: 'delay = min(base_sleep_seconds * (2 ** (attempt - 1)), 30.0)'
---

O download tem duas camadas de retentativa:

1. **Dentro do cliente**: `S3Config.max_attempts` (padrão `1`) vai para o botocore
   como `retries={'max_attempts': ..., 'mode': 'standard'}`.
2. **No laço próprio**: `download_file_from_s3` repete a chamada inteira até
   `max_attempts` (padrão `5`), com espera de até 30 s entre elas.

O `1` do cliente entrou no commit `073a55e` (PR #5, 2026-02-26), cuja mensagem diz
que o ajuste foi para o download não ficar preso num laço eterno. Antes, o valor
era `10`, e o nome da branch do PR falava em download do S3 com espera longa.

Na documentação do botocore, a chave `max_attempts` conta **retentativas**, sem a
primeira chamada; a chave `total_max_attempts` conta chamadas. Se for assim, `1`
quer dizer que cada pedido à AWS pode ir até 2 vezes, em cada uma das 5 tentativas
do laço com os padrões. Esse comportamento é do botocore, **não foi testado
nesta documentação** e fica a confirmar.

**Por quê:** quem lê `max_attempts=1` e `max_attempts=5` pensa em 1 e 5 chamadas.
O tempo total do pior caso é maior do que parece: cada chamada pode esperar até
`read_timeout=120` s.

**Como aplicar:**
- Para limitar o tempo de um download, ajuste as duas camadas e o `read_timeout`
  juntos.
- Para desligar a retentativa do botocore de vez, confirme se o certo é
  `total_max_attempts=1`.
- O upload e os metadados só têm a camada do cliente.
