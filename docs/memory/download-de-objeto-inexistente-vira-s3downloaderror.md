---
name: download-de-objeto-inexistente-vira-s3downloaderror
description: download_file_from_s3 só reconhece objeto ausente pelo código NoSuchKey; se o boto3 responder 404, o objeto ausente é tentado de novo até esgotar e vira S3DownloadError (a confirmar).
type: gotcha
status: active
verified: 2026-12-14
verified_commit: 8b180dde0b2089025c4479c244788b98f204d041
cue: Ao tratar objeto ausente depois de download_file_from_s3, ou ao mexer no mapeamento de erros do download.
sources:
  - 'leitura:src/wehandle_aws_utils/s3/utils.py'
  - 'leitura:tests/test_s3_utils.py'
entities:
  - download_file_from_s3
  - S3FileNotFoundError
  - S3DownloadError
  - S3AccessDeniedError
  - src/wehandle_aws_utils/s3/utils.py
citations:
  - path: src/wehandle_aws_utils/s3/utils.py
    anchor: "if code == 'NoSuchKey':"
  - path: src/wehandle_aws_utils/s3/utils.py
    anchor: "if code == 'AccessDenied':"
  - path: src/wehandle_aws_utils/s3/utils.py
    anchor: 'Download failed after {max_attempts} attempts (last error: {code or exc})'
  - path: tests/test_s3_utils.py
    anchor: "client.download_file = Mock(side_effect=make_client_error('NoSuchKey'))"
---

`download_file_from_s3` só lança `S3FileNotFoundError` quando o `ClientError` traz o
código `NoSuchKey`, e só lança `S3AccessDeniedError` com o código `AccessDenied`
(`src/wehandle_aws_utils/s3/utils.py`). Qualquer outro código cai no ramo de nova
tentativa e, esgotadas as tentativas, vira `S3DownloadError`.

O único teste do caso (`test_download_file_convert_no_such_key`) usa um cliente falso
que lança `NoSuchKey` à mão. **Não há teste contra a AWS.** O `client.download_file`
do boto3 costuma consultar o objeto com `HeadObject` antes de baixar, e essa consulta
responde com o código `404` (e `403` para acesso negado), não `NoSuchKey`. Esse
comportamento é do boto3, **não foi testado nesta documentação** e fica a confirmar.

**Por quê:** se o boto3 responder `404`, um objeto que não existe é tentado 5 vezes
(com os padrões, cerca de 15 s de espera) e chega ao serviço como `S3DownloadError`,
que parece falha passageira. Quem usa a biblioteca pode reprocessar sem fim algo que
nunca vai existir.

**Como aplicar:**
- Antes de confiar em `S3FileNotFoundError`, confirme o código real com um objeto
  ausente num bucket de teste.
- Se o código for `404`/`403`, a correção é aceitar esses códigos junto de
  `NoSuchKey`/`AccessDenied` no mapeamento e cobrir com teste.
- Enquanto isso, quem chama pode olhar `__cause__` do `S3DownloadError` para
  separar ausência de falha de rede.
