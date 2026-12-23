# Estado atual do FieldScan

**Referência:** 23 de dezembro de 2026  
**Versão estável:** `1.1.2+4` (Android), homologada no ambiente de desenvolvimento  
**Em avaliação:** [prévia 2.0](VERSAO_2_0.md), num aplicativo de teste separado

> Esta página registra o que já foi verificado e o que ainda precisa de validação. "Homologado" aqui não significa compatibilidade universal ou certificação externa.

## Prévia 2.0

As funções planejadas estão prontas: modelos, projetos, relatório PDF, revisões, comparativo, conferência por QR, painel e nova identidade visual.

| Evidência | Resultado | Limite da evidência |
| --- | --- | --- |
| Suíte automatizada | **1.243/1.243** aprovados em 23/12/2026 | Execução local do projeto |
| Análise estática | `flutter analyze` sem problemas | Não substitui uso real |
| Emulador Android | Fluxos principais conferidos | Ambiente simulado, dados fictícios |
| Xiaomi 12 | PDF, envio, carimbo das fotos e identidade conferidos | Um modelo físico |

**Falta conferir:** leitura do QR com câmera real e endereço no carimbo das fotos. A versão oficial 2.0 ainda não foi gerada.

As seções a seguir descrevem a versão estável **1.1.2+4**.

## Resumo do produto

O FieldScan é um aplicativo Android **offline**, desenvolvido com Flutter/Dart e SQLite, para organizar vistorias de torres de linhas de transmissão.

- Cadastros de cidades, linhas e torres.
- Campanhas e múltiplas vistorias por torre.
- Fotografias obrigatórias (base, vista para trás e vista para frente) e fotos extras de ocorrências.
- Retomada de vistoria e histórico.
- Painel com indicadores e temas claro, escuro e automático.
- Exportação de relatórios PDF e pacotes ZIP com fotografias.
- Backup completo e restauração dos dados e arquivos locais.
- Operação sem login e sem sincronização automática em nuvem.

## Situação de qualidade

| Evidência | Último resultado registrado | Limite da evidência |
| --- | --- | --- |
| Suíte automatizada | **757/757** testes aprovados (`flutter test --concurrency=1`) | Execução local do projeto |
| Testes de restauração | **106/106** aprovados, já incluídos no total acima | Cenários cobertos pela suíte |
| Análise estática | `flutter analyze` sem problemas | Não substitui uso real |
| Versão distribuível | APK release 1.1.2+4 compilado e assinado | Entrega privada, sem publicação pública |
| Emulador Android | Atualização preservou registros e imagens | Ambiente simulado |
| Xiaomi 12 | Restauração e persistência de registros/fotos confirmadas | Um modelo físico já testado |
| Backup pós-migração | Arquivos do celular e PC com SHA-256 igual | Integridade da transferência |

A correção mais recente tratou a identificação incorreta de um arquivo `-journal` do SQLite em modo **PERSIST** como transação pendente. O comportamento foi reproduzido, corrigido e revalidado. Veja [Validação e qualidade](VALIDACAO_E_QUALIDADE.md) e o [histórico de versões](../CHANGELOG.md).

## Onde estamos agora

**Concluído:** MVP funcional, exportação, backup/restauração, temas, navegação, correção da restauração no Xiaomi 12 e geração de APK release assinado.

**Em preparação:** primeiro teste externo, com entrega **privada** do APK e do [manual](MANUAL_DO_USUARIO.md). O resultado dessa vistoria ainda **não foi registrado como concluído**.

**Próximo marco:** receber uma avaliação real em outro aparelho Android antes de ampliar distribuição.

## Critérios para avançar após o beta

1. Instalar e executar o aplicativo em outro Android.
2. Cadastrar dados de teste e verificar as três fotografias padrão.
3. Interromper e retomar o trabalho sem perda de informação.
4. Concluir a vistoria, revisar o histórico e abrir os relatórios PDF/ZIP.
5. Criar e copiar um backup completo para um local autorizado.
6. Registrar problemas e corrigir os reproduzíveis antes de nova entrega.

Consultar [plano do teste beta](TESTE_BETA.md) e [roadmap](ROADMAP.md).

## Limitações atuais

- Não há confirmação de compatibilidade com todos os fabricantes e versões de Android.
- Não há sincronização em nuvem ou conta de usuário.
- Não há homologação de uso amplo em campo; o teste externo está pendente.
- Exportação de relatório não substitui backup completo.
- Código-fonte, APK, bancos SQLite, chaves, dados reais de vistorias e backups **não são públicos**.

**Nota:** as informações da 1.1.2+4 são as registradas em 10/12/2026, e as da 2.0, em 23/12/2026. Esta página deve ser revisada a cada rodada de teste.
