# Memória do repositório

Fatos curtos que não se descobrem lendo um arquivo só: armadilhas, decisões e referências. Servem a quem mantém a biblioteca, a quem a usa nos serviços e aos agentes que trabalham no repo.

## Formato

- **Um fato por arquivo**: `docs/memory/<slug>.md`.
- **Frontmatter YAML**:
  - `name`: igual ao nome do arquivo, sem `.md`.
  - `description`: uma linha.
  - `type`: `gotcha` (armadilha), `project` (decisão ou contexto) ou `reference`.
  - `status`: `active` ou `superseded` (quando o fato deixar de valer).
  - `verified` e `verified_commit`: data e commit em que o fato foi conferido.
  - `cue` (opcional): quando lembrar do fato.
  - `sources`: de onde veio (`pr:<n>`, `commit:<hash>`, `leitura:<arquivo>`).
  - `entities`: funções, classes e arquivos que o fato nomeia.
  - `citations`: lista de `{path, anchor}`. O `anchor` é um trecho literal curto que existe no arquivo citado.
- **Corpo**: o fato curto, depois `**Por quê:**` e `**Como aplicar:**`.

## Citações conferidas

Antes de mudar um arquivo citado, confira se o `anchor` ainda existe. Se sumiu, atualize o fato ou marque `status: superseded`. O que depende do comportamento do boto3 e não foi testado contra a AWS é dito no texto como "a confirmar".

## Fatos

| Fato | Tipo | Resumo |
|---|---|---|
| [download-de-objeto-inexistente-vira-s3downloaderror](download-de-objeto-inexistente-vira-s3downloaderror.md) | gotcha | O download espera `NoSuchKey`; se o boto3 responder `404`, o objeto ausente é tentado 5 vezes e vira `S3DownloadError`. A confirmar. |
| [secretbinary-decodificado-duas-vezes](secretbinary-decodificado-duas-vezes.md) | gotcha | `fetch_secret_value` aplica base64 no `SecretBinary`, que o boto3 pode já entregar decodificado. A confirmar. |
| [s3config-max-attempts-conta-retentativas](s3config-max-attempts-conta-retentativas.md) | gotcha | `max_attempts=1` do cliente S3 foi posto para evitar laço longo; no botocore ele pode contar retentativas, não chamadas. |
| [versao-em-dois-lugares](versao-em-dois-lugares.md) | gotcha | A versão vive no `pyproject.toml` e no `__version__`; nada confere que batem. |
