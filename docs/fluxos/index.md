# Fluxos

| Fluxo | Gatilho | Efeito | Página |
|---|---|---|---|
| Download do S3 | Serviço chama `download_file_from_s3` | Arquivo no disco local, com até 5 tentativas | [download-do-s3.md](download-do-s3.md) |
| Segredo para arquivo | Serviço chama `write_secret_to_file` | Segredo gravado num arquivo com permissão `0o600` | [segredo-para-arquivo.md](segredo-para-arquivo.md) |
| Publicação do pacote | Release publicado no GitHub ou disparo manual | Nova versão do pacote no índice | [publicacao-do-pacote.md](publicacao-do-pacote.md) |

O upload (`upload_file_to_s3`) e a leitura de metadados (`get_object_metadata`) são uma chamada só, sem laço; estão descritos em [../contextos/s3.md](../contextos/s3.md).
