# Histórico de versões — FieldScan

Marcos registrados do aplicativo **FieldScan**, um projeto proprietário apresentado aqui apenas como portfólio. Não são publicados código-fonte, APKs ou dados reais de vistoria.

## [1.1.2+4] — 09/12/2026

**Situação:** release homologado no Xiaomi 12; preparação do beta fechado com testador externo.

### Correções
- Corrigido bloqueio de restauração em Android com journal SQLite no modo **PERSIST**.
- Novo processo de consolidação pelo SQLite, com recuperação de transações, checkpoint WAL, verificação de arquivos auxiliares e recusa se houver banco ocupado ou resíduos com conteúdo.
- Mantidos backup anterior, rollback, fotografias, preferências e formato dos ZIPs.

### Validação
- **757/757 testes automatizados aprovados** com `--concurrency=1`.
- **106/106 testes de restauração aprovados**, incluindo 16 cenários novos preparados para o problema.
- `flutter analyze` sem problemas.
- Atualização em emulador preservou dados e imagens.
- Xiaomi 12: restauração de backup com **2 cidades, 2 linhas, 6 torres, 2 campanhas, 6 vistorias e 21 fotos**; imagens acessíveis e registros persistentes após reiniciar o aplicativo.
- Novo backup pós-migração gerado e transferido ao computador; hashes SHA-256 iguais.

Esses números descrevem o conjunto de testes executado, não o tamanho da suíte além dos 757 casos. A validação em outros modelos de telefone ainda está pendente.

## [1.1.1+3] — 08/12/2026

**Situação:** APK oficial assinado, depois substituído pela correção 1.1.2+4.

- Consolidada a geração de APK release com chave de assinatura oficial.
- Corrigido o link do portfólio na área Sobre/Configurações.
- Validado fluxo de atualização e recuperação de dados no emulador.
- Durante migração no Xiaomi 12, identificada rejeição incorreta do `torrecheck.db-journal` na restauração.
- Backups originais auditados e mantidos íntegros. A correção foi incorporada na versão seguinte.

## [1.1.0+2] — 30/11/2026

**Etapa interna:** 8.4B.1. **Situação:** homologada em dispositivo físico.

- Dashboard com indicadores, atalhos e navegação revisada.
- Temas claro, escuro e automático.
- Campanhas e avisos de inatividade sem encerramento automático.
- Fluxos de vistoria, fotos, relatórios, exportação, backup e restauração revalidados.
- 554/554 testes automatizados; 78/78 verificações manuais no emulador Pixel 6; 8/8 verificações de atualização no Xiaomi 12.
- Atualização sobre 1.0.0+1 com preservação de registros.

## [1.0.0+1] — 27/11/2026

**Etapa interna:** 8.3B.1. **Situação:** base anterior homologada.

- Fluxo offline de vistorias e fotografias.
- Organização de cidades, linhas, torres e campanhas.
- Exportação de relatórios e backups locais.
- 524/524 testes automatizados; 66/66 verificações manuais no emulador Pixel 6; 12/12 verificações no Xiaomi 12.

## Próxima fase

**Beta fechado de campo**, inicialmente com um testador externo, para avaliar usabilidade, desempenho, câmera, fotos, relatórios, backup e compatibilidade em outro Android. Ainda não há resultado dessa etapa.
