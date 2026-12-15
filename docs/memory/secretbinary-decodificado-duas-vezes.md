---
name: secretbinary-decodificado-duas-vezes
description: fetch_secret_value aplica base64.b64decode no SecretBinary; se o boto3 já entrega os bytes decodificados, o segredo binário sai errado ou dá erro (a confirmar).
type: gotcha
status: active
verified: 2026-12-14
verified_commit: 8b180dde0b2089025c4479c244788b98f204d041
cue: Ao guardar um segredo binário no Secrets Manager e lê-lo com fetch_secret_value ou write_secret_to_file.
sources:
  - 'leitura:src/wehandle_aws_utils/secrets_manager/utils.py'
  - 'leitura:tests/test_secrets_manager.py'
entities:
  - fetch_secret_value
  - fetch_secret_json
  - write_secret_to_file
  - SecretBinary
  - src/wehandle_aws_utils/secrets_manager/utils.py
citations:
  - path: src/wehandle_aws_utils/secrets_manager/utils.py
    anchor: 'return base64.b64decode(secret_binary)'
  - path: tests/test_secrets_manager.py
    anchor: 'encoded = base64.b64encode(b"binary-data")'
---

Quando a resposta não tem `SecretString`, `fetch_secret_value` devolve
`base64.b64decode(secret_binary)` (`src/wehandle_aws_utils/secrets_manager/utils.py`).
O teste `test_fetch_secret_value_decodes_binary` monta um cliente falso que já
entrega o valor em base64, então ele confirma a suposição do código, não o
comportamento do boto3.

No boto3, o campo `SecretBinary` é do tipo blob, e o boto3 costuma entregar blob já
decodificado em bytes. Se for assim, a biblioteca decodifica duas vezes. Esse
comportamento é do boto3, **não foi testado nesta documentação** e fica a confirmar.

**Por quê:** a segunda decodificação dá bytes errados ou lança `binascii.Error`,
que não é uma `SecretsManagerError` e escapa do tratamento de quem chama. Afeta
`fetch_secret_value`, `fetch_secret_json` e `write_secret_to_file`. Segredo em texto
(`SecretString`, o caso do JSON de credencial) não é afetado.

**Como aplicar:**
- Prefira guardar segredos como texto (`SecretString`).
- Antes de usar segredo binário, confira com um segredo de teste se os bytes
  gravados batem com os originais.
- Se confirmar o problema, a correção é tirar o `b64decode` e ajustar o teste para
  um cliente falso que entrega bytes crus.
