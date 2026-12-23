# Evolução do projeto FieldScan

Este histórico documenta **decisões de produto e marcos validados**, não substitui o código-fonte privado.

## Novembro/2026 — O problema observado em campo

A ideia surgiu da necessidade de organizar fotografias de inspeções de torres de transmissão. O fluxo anterior dependia de fotos compartilhadas em conversas e organização manual posterior, com risco de identificação equivocada.

O MVP foi delimitado como um **aplicativo Android offline**, com fotos padrão por torre, ocorrências extras e exportação organizada para reduzir o trabalho pós-campo.

## Projeto do fluxo de dados

Estrutura de trabalho: **cidade → linha → torre → campanha/vistoria → fotos**.

Decisões importantes:
- Identificação livre das torres, incluindo nomes não sequenciais.
- Possibilidade de várias vistorias para a mesma torre ao longo do tempo.
- Três fotografias padrão e fotos extras categorizadas.
- Armazenamento local, sem depender de acesso à rede.
- Separação entre exportação de relatório e backup para recuperação.
- Tratamento de erros e confirmação antes de ações que substituem dados.

## Primeiras versões e homologação

- **27/11 — 1.0.0+1:** estrutura offline, vistorias/fotos e exportação; base homologada.
- **30/11 — 1.1.0+2:** identidade FieldScan, painel inicial, temas e campanhas; homologação de atualização no Xiaomi 12.
- **08/12 — 1.1.1+3:** APK release assinado, correção de link do portfólio e testes de restauração em emulador. O uso real identificou incompatibilidade na checagem de journal em aparelho Android.

## Dezembro/2026 — Resolução de um bug real

Na migração do Xiaomi 12, o processo de restauração impediu a troca do banco porque encontrou um arquivo `torrecheck.db-journal` não vazio. Em modos SQLite como **PERSIST**, um journal não vazio pode já estar finalizado, com o cabeçalho zerado. O aplicativo estava confundindo tamanho de arquivo com transação pendente.

A correção **1.1.2+4** passou a delegar recuperação e consolidação ao SQLite, com testes de journal PERSIST, transação interrompida, WAL, banco ocupado, falha e rollback.

### Evidências da correção

- 16 testes novos relacionados ao problema.
- 106/106 casos do grupo de restauração aprovados.
- Suíte completa 757/757 (`--concurrency=1`) e análise estática sem problemas.
- APK release assinado e atualização preservando dados de demonstração no emulador.
- No Xiaomi físico, backup restaurado e fotos verificadas após fechar e reabrir o aplicativo.
- Backup pós-migração salvo no computador, com SHA-256 idêntico ao arquivo do telefone.

## Dezembro/2026 — De torres para qualquer vistoria

O problema que deu origem ao FieldScan, fotos soltas e relatórios montados à mão, existe em outros tipos de vistoria. A **2.0** separou o fluxo da ideia de linha de energia: a equipe cria o modelo, organiza por projeto e entrega um relatório numerado. As torres continuam em área própria.

O símbolo com a torre deixou de representar o produto e deu lugar a um **F com cantos de leitura**. A [prévia 2.0](VERSAO_2_0.md) está em avaliação.

## Beta fechado da 1.1.2

A versão **1.1.2+4** foi homologada **para o ambiente já testado**. A próxima etapa é colocar o aplicativo com um usuário externo em vistoria real, com acompanhamento e coleta estruturada de feedback.

**Não afirmar ainda:** compatibilidade com todos os Androids, aprovação pela Play Store, uso comercial generalizado ou teste de campo externo concluído.

## Sobre o repositório

Este repositório publica narrativa técnica e documentação do portfólio. Código privado, APKs, backups, certificados e dados de inspeções reais permanecem fora dele.
