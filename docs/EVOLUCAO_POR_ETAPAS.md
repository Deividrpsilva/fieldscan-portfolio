# Linha do tempo de desenvolvimento — FieldScan

Registro resumido da evolução do antigo **TorreCheck** até a **prévia 2.0**. Os resultados foram obtidos em testes locais, em emulador e, quando indicado, em dispositivo físico. Não representam auditoria independente.

| Período / etapa | Entrega principal | Situação registrada |
| --- | --- | --- |
| 17/11 · Etapa 1 | Preparação de Flutter/Android, projeto e primeiros testes | Validada |
| 17/11 · Etapa 2 | Cadastros de cidades, linhas e torres; persistência SQLite | Validada no PC e Xiaomi 12 |
| 18/11 · Etapa 3 | Registro de vistorias e integração com câmera | 100 testes no Windows e validação em aparelho |
| 18/11 · Etapa 4 | Fluxo de inspeção e fotografias padrão | 123 testes e validação em aparelho |
| 18/11 · Etapa 5 | Exportação ZIP e organização das imagens | ZIP conferido no Windows |
| 18–19/11 · Etapas 6–7 | Relatórios PDF, campanhas, navegação, marca FieldScan e temas | 230 testes; verificações em Xiaomi 12 |
| 19–21/11 · Etapas 8.1A–B | Backup completo e restauração com segurança | Testes automatizados e restauração em emulador |
| 23–24/11 · Etapas 8.2–8.3 | Migração de dados, campanhas, relatório por campanha e proteção de estado | Validações progressivas |
| 27/11 · Etapa 8.3B.1 | Base estabilizada | 524 testes |
| 27–30/11 · Etapa 8.4B.1 | Dashboard, indicadores, atalhos e ajustes de navegação | 554 testes; validação em emulador e aparelho |
| 08/12 · 1.1.1+3 | APK release assinado e testes de atualização | Defeito de journal identificado em migração real |
| 09/12 · 1.1.2+4 | Correção da restauração SQLite PERSIST, rollback e revalidação | 757 testes; 106 de restauração; Xiaomi 12 validado |
| 17–18/12 · Prévia 2.0 | Modelos, projetos, tela inicial nova e backup da 2.0 | 918 testes; emulador |
| 21/12 · Prévia 2.0 | Laudo, assinatura, PDF, envio e data/local nas fotos | 1.007 testes; conferido no Xiaomi 12 |
| 22/12 · Prévia 2.0 | Numeração, painel, anexos, revisões, comparativo e QR | 1.228 testes; emulador |
| 23/12 · Prévia 2.0 | Nova identidade visual | 1.243 testes; conferida no Xiaomi 12 |
| A partir de 10/12 · Beta externo | Testar o aplicativo com um vistoriador convidado em outro Android | **Em preparação, ainda não concluído** |

## Decisões de produto que permaneceram

- Priorizar **uso offline** em locais sem internet.
- Manter **identificação livre** das torres, sem obrigar sequência numérica.
- Permitir **várias vistorias da mesma torre** sem apagar histórico.
- Exigir fotografias **base / trás / frente**, com ocorrências opcionais.
- Diferenciar **concluir uma vistoria** de **encerrar uma campanha**.
- Não encerrar campanhas automaticamente por inatividade.
- Separar **exportar relatório** de **criar backup completo**.
- Exigir confirmação antes de restaurar ou substituir dados.

## Aprendizados técnicos

### Persistência e migração
As primeiras etapas consolidaram estrutura local e cenários de atualização do banco. Testes de migração e restauração evitaram que novas versões simplesmente apagassem cadastros ou fotografias de uma instalação anterior.

### SQLite no Android
Na versão 1.1.1+3, a verificação de um `torrecheck.db-journal` com conteúdo impedia uma restauração legítima. Em journal **PERSIST**, tamanho do arquivo não é prova suficiente de transação ativa. A versão 1.1.2+4 passou a deixar a recuperação/consolidação sob responsabilidade do SQLite e expandiu os testes para WAL, interrupções e rollback.

### Segurança dos dados
A aplicação trabalha sem nuvem automática. Por isso, backup, cópia para outro armazenamento e validação de restauração são partes fundamentais do produto, não simples extras.

## Documentos relacionados

- [História do projeto](HISTORICO_DO_PROJETO.md) — problema de campo e evolução do MVP.
- [Arquitetura e decisões](ARQUITETURA_E_DECISOES.md) — visão técnica de alto nível.
- [Validação e qualidade](VALIDACAO_E_QUALIDADE.md) — resultados e limitações.
- [Changelog](../CHANGELOG.md) — marcos das versões homologadas.
- [Estado atual](STATUS_ATUAL.md) — fase vigente.
