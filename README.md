# FieldScan

**Sistema de vistorias de campo offline para linhas de transmissão de energia.**

Aplicativo Android para organizar inspeções de torres, campanhas, registros fotográficos e relatórios, inclusive em locais sem internet. Desenvolvido em Flutter/Dart, com persistência local em SQLite.

> **Estado em 10/12/2026:** MVP **1.1.2 (build 4)** homologado no Xiaomi 12; preparação de um **beta fechado com um testador externo em campo**. A validação nesse segundo aparelho ainda não aconteceu.

## Por que o FieldScan existe?

Na rotina de inspeção, fotografias de várias torres acabam misturadas em galerias e conversas. Depois é preciso identificar, renomear e organizar os arquivos manualmente. O FieldScan propõe um fluxo contínuo:

**Cidade → linha de transmissão → torre → campanha/vistoria → fotos → relatório.**

O aplicativo não depende de login ou conexão para executar a vistoria.

## Funcionalidades do MVP

- Cadastro e organização de cidades, linhas de transmissão e torres com identificação livre.
- Campanhas de vistoria, retomada de trabalho e histórico.
- Três fotografias padrão por vistoria: **base**, **vista para trás** e **vista para frente**.
- Fotografias extras para ocorrências, como vegetação, erosão e dificuldades de acesso.
- Painel inicial com indicadores, atalhos e tema **claro / escuro / automático**.
- Exportação de relatórios **PDF** e pacotes **ZIP** com fotografias.
- Backup completo e restauração dos dados locais, com confirmação antes de substituir informações.
- Operação **offline**, sem conta e sem sincronização automática em nuvem.

## Estado atual: 1.1.2+4

A versão 1.1.2 corrigiu uma incompatibilidade na verificação do journal SQLite em aparelhos Android que utilizam **PERSIST**, observada no Xiaomi 12 com HyperOS. Agora a consolidação e a recuperação de transações são delegadas ao próprio SQLite, com proteção para WAL/journal e rollback.

O APK release foi compilado com a assinatura oficial. A atualização foi testada por cima da versão anterior, sem desinstalação. No Xiaomi, um backup de demonstração voltou a exibir vistorias e fotografias, inclusive após fechar e reabrir o aplicativo.

| Verificação | Evidência |
| --- | --- |
| Testes automatizados | **757/757 aprovados** (`flutter test --concurrency=1`) |
| Testes específicos de restauração | **106/106 aprovados** (incluídos na suíte) |
| Análise estática | `flutter analyze` sem problemas |
| Migração em emulador | atualização preservou vistorias e fotografias |
| Restauração no Xiaomi 12 | dados e fotos recuperados; persistência confirmada |
| Backup pós-migração | cópia do celular e do PC com SHA-256 idêntico |

Resultados de testes locais; não constituem certificação independente nem garantia de ausência de falhas.

## Documentação

- **[Manual do usuário — guia de campo](docs/MANUAL_DO_USUARIO.md)** — primeiro acesso, cadastros, campanhas, fotos, exportação e backup.
- **[Estado atual do projeto](docs/STATUS_ATUAL.md)** — versão 1.1.2+4, validação e fase do beta fechado.
- [Evolução por etapas](docs/EVOLUCAO_POR_ETAPAS.md) — entregas da primeira versão até a correção mais recente.
- [Arquitetura e decisões técnicas](docs/ARQUITETURA_E_DECISOES.md) — visão do fluxo offline e escolhas de engenharia.
- [História do desenvolvimento](docs/HISTORICO_DO_PROJETO.md) — evolução do conceito ao MVP.
- [Validação e qualidade](docs/VALIDACAO_E_QUALIDADE.md) — evidências, escopo e limitações dos testes.
- [Roteiro de teste beta](docs/TESTE_BETA.md) — instruções para o primeiro testador externo.
- [Privacidade e backups](docs/PRIVACIDADE_E_BACKUP.md) — cuidados com dados locais.
- [Roadmap](docs/ROADMAP.md) — próximos marcos.
- [Histórico de versões](CHANGELOG.md) — versões homologadas e correções.

Existe também uma edição **ilustrada em PDF (11 páginas)** do manual, preparada em dezembro/2026. Ela será incorporada ao repositório após a publicação do arquivo binário e conferência final das imagens.

## Tecnologias

**Flutter · Dart · Android · Kotlin · SQLite (`sqflite`) · Riverpod · testes automatizados Flutter.**

## Distribuição e código

Este repositório apresenta o **portfólio e a documentação** do produto. O aplicativo está em teste controlado e **não é um projeto open source**.

**Não são publicados aqui:** APKs, código-fonte proprietário, bancos de dados, ZIPs de backup, fotos reais de campo, credenciais ou chaves de assinatura. Exemplos e capturas devem ser revisados para evitar exposição de informações de terceiros.

## Autoria

**Deivid Robinson** — concepção, arquitetura, desenvolvimento, testes e homologação, com apoio de ferramentas de IA.

Copyright © 2026 Deivid Robinson. Todos os direitos reservados sobre os materiais próprios; componentes de terceiros seguem as respectivas licenças.
