# Documentação do wehandle-aws-utils

> Biblioteca Python que os serviços da WeHandle importam para baixar e subir arquivos no S3 e para ler segredos do AWS Secrets Manager. Ela troca os erros crus do boto3 por exceções próprias, para o serviço decidir se tenta de novo ou falha de vez. Esta pasta cobre o que a biblioteca faz, como está montada, os dois assuntos que ela trata, os fluxos ponta a ponta e as armadilhas, sempre citando o símbolo e o arquivo do código.

## Leia isto quando

- Precisa saber o que a biblioteca faz e quem usa → [visao-geral.md](visao-geral.md)
- Vai mexer na estrutura, na configuração do boto3 ou na publicação → [arquitetura.md](arquitetura.md)
- Vai usar ou mudar as funções de S3 → [contextos/s3.md](contextos/s3.md)
- Vai usar ou mudar as funções de segredo → [contextos/secrets-manager.md](contextos/secrets-manager.md)
- Quer seguir um download, a gravação de um segredo em disco ou o lançamento de uma versão → [fluxos/index.md](fluxos/index.md)
- Encontrou um termo como `TransferSettings`, `VersionStage` ou `S3DownloadError` → [glossario.md](glossario.md)
- Vai mudar retentativa, tratamento de erro ou versão → [memory/README.md](memory/README.md) e [adr/README.md](adr/README.md)

## Conteúdo

- [visao-geral.md](visao-geral.md): o problema que a biblioteca resolve, quem usa e o que fica fora dela.
- [arquitetura.md](arquitetura.md): módulos, dependências, configuração padrão do boto3, testes, CI e publicação.
- [contextos/index.md](contextos/index.md): os assuntos S3 e Secrets Manager.
- [fluxos/index.md](fluxos/index.md): os fluxos principais com diagrama de sequência.
- [glossario.md](glossario.md): termos e o nome que cada um tem no código.
- [memory/README.md](memory/README.md): armadilhas, um fato por arquivo, com citação conferida.
- [adr/README.md](adr/README.md): decisões achadas no código sem registro anterior.

## Relacionamentos

- Código de S3: `src/wehandle_aws_utils/s3/utils.py`.
- Código de segredos: `src/wehandle_aws_utils/secrets_manager/utils.py`.
- Publicação: `.github/workflows/publish.yml` e a seção "Publicação do Pacote" do [README.md](../README.md).
- Histórico de versões: [CHANGELOG.md](../CHANGELOG.md).

## Opcional

- O grafo do Graphify usado como mapa não fica no repositório. Para gerá-lo de novo: `graphify extract . --code-only` e `graphify cluster-only . --no-label --no-viz` (versão 0.9.104). Em 2026-12-14 ele deu 140 nós, 219 arestas e 13 comunidades; os nós mais ligados foram `download_file_from_s3`, o cliente falso de teste `DummyClient`, `fetch_secret_value` e `upload_file_to_s3`.
