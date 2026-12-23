# Validação e qualidade — FieldScan

**Versão avaliada:** 1.1.2 (build 4) · **Data de referência:** 09/12/2026. A prévia 2.0 tem uma [seção própria](#prévia-20).

## Evidências verificadas

| Área | Resultado | Escopo |
| --- | --- | --- |
| Flutter / Dart | `flutter analyze` sem problemas | Análise estática do projeto |
| Suíte automatizada | **757/757 aprovados** | `flutter test --concurrency=1` |
| Restauração | **106/106 aprovados** | Subconjunto da suíte completa |
| Journal SQLite PERSIST | Reproduzido no código antigo; correção aprovada | Testes automatizados |
| Falhas e recuperação | Casos de WAL, journal quente, banco ocupado e rollback | Testes automatizados |
| Build release | 1.1.2+4, certificado oficial confirmado | Compilação e conferência do APK |
| Emulador | Atualização sem desinstalação preservou vistorias e imagens | `FieldScan_Xiaomi_Restore_Test` |
| Xiaomi 12 | Restauração com fotos, dados e persistência confirmadas | Android 15 / HyperOS |
| Backup pós-migração | ZIP copiado e SHA-256 igual em celular e computador | Integridade de transferência |

## O defeito de restauração corrigido

O aplicativo rejeitava um journal com tamanho superior a zero como se representasse obrigatoriamente uma transação pendente. Em Android com modo de journal **PERSIST**, isso podia gerar falso positivo.

A versão 1.1.2 introduziu um processo de consolidação feito pelo SQLite. A restauração só prossegue se não houver arquivos auxiliares com conteúdo que possam contaminar a troca do banco; mantém verificações de integridade, cópias anteriores e rollback.

## Cenários de teste relevantes

- Journal PERSIST inativo (cabeçalho zerado).
- Journal quente após interrupção de transação.
- Checkpoint WAL.
- Banco ocupado em outra conexão.
- Restauração normal e compatibilidade de backup de banco anterior.
- Recuperação após falhas em etapas da substituição, com conferência de dados e fotos.
- Cancelamento de backup, sem depender de atrasos fixos em testes.

## Validação em dispositivo

A restauração no Xiaomi 12 recuperou um conjunto de demonstração com **2 cidades, 2 linhas, 6 torres, 2 campanhas, 6 vistorias e 21 fotografias**. Foram verificados acesso às fotografias e persistência após reiniciar o aplicativo.

O novo ZIP de backup foi transferido ao computador com **SHA-256 idêntico** ao arquivo original. Isso comprova integridade da cópia; não é uma garantia absoluta contra falhas futuras.

## Prévia 2.0

Referência: 23/12/2026.

| Área | Resultado | Escopo |
| --- | --- | --- |
| Suíte automatizada | **1.243/1.243 aprovados** | Inclui os testes do módulo de torres |
| Análise estática | Sem problemas | `flutter analyze` |
| Emulador | Fluxos principais, backup e restauração | Dados fictícios |
| Xiaomi 12 | PDF, envio, carimbo das fotos e identidade | Atualização sem desinstalar |

Pendentes: leitura do QR com câmera real e endereço no carimbo das fotos.

## Limitações e escopo

- Homologação realizada principalmente no Xiaomi 12 e em emuladores; **outros modelos ainda exigem teste**.
- Os números de testes são execuções locais informadas nos relatórios do projeto, não uma auditoria externa.
- A fase de teste por um usuário externo **está sendo preparada**; não foi concluída.
- Persistência local não equivale a sincronização na nuvem.
- A distribuição está restrita a testes controlados; publicação em loja não faz parte desta homologação.

Para reprodução técnica e manutenção, os arquivos de código, logs e backups detalhados permanecem fora deste repositório público.
