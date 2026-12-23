# Arquitetura e decisões técnicas — FieldScan

Visão **de alto nível**, destinada ao portfólio. Não inclui código-fonte, esquemas internos completos, credenciais ou dados de instalações reais.

## Stack e execução

- **Aplicativo:** Flutter e Dart para Android.
- **Persistência:** SQLite local, com armazenamento das fotografias no aparelho.
- **Integração Android:** componentes nativos/Kotlin onde necessário.
- **Testes:** suíte de testes Flutter, análise estática, emulador Android e aparelho físico.
- **Distribuição atual:** APK release assinado, enviado de forma privada para teste controlado.

## Fluxo lógico

```mermaid
flowchart TD
    A["Cidade"] --> B["Linha de transmissão"]
    B --> C["Torre"]
    C --> D["Vistoria"]
    E["Campanha"] --> D
    D --> F["Fotos padrão e ocorrências"]
    D --> G["Histórico / relatório PDF"]
    F --> G
    G --> H["Exportação ZIP"]
    I["Dados e fotos locais"] --> J["Backup completo"]
    J --> K["Restauração confirmada"]
```

**Campanha** agrupa vistorias de um período/contexto; **torre** pode receber múltiplas vistorias. A exportação gera material de entrega, enquanto o backup serve à recuperação do estado local.

## Decisões arquiteturais

| Decisão | Motivação | Consequência |
| --- | --- | --- |
| Offline primeiro | Trabalho em regiões com conectividade limitada | Dados precisam ser protegidos no próprio aparelho |
| Persistência local | Operar sem login, serviço remoto ou conta | Não existe sincronização automática |
| Cadastros estruturados | Evitar fotos sem referência de cidade/linha/torre | Navegação e relatórios mais consistentes |
| Campanhas separadas de vistorias | Permitir acompanhamento por período sem perder inspeções individuais | Encerramento de campanha é ação explícita |
| Fotos padrão + ocorrências | Padronizar o mínimo necessário e preservar flexibilidade | Conferência antes de concluir |
| PDF/ZIP para entrega | Facilitar organização pós-campo | Não substitui cópia de segurança |
| Backup e restauração com confirmação | Reduzir perda acidental de dados | Restauração pode substituir informações existentes |
| Regressão automatizada | Manter confiabilidade entre versões | Testes de software não dispensam validação em campo |

## Prévia 2.0

```mermaid
flowchart TD
    M["Modelo de vistoria"] --> V["Vistoria"]
    P["Projeto"] --> V
    V --> F["Fotos, laudo e assinatura"]
    F --> R["Relatório PDF numerado"]
    R --> X["Revisões e comparativo"]
    R --> Q["Conferência por QR no aplicativo"]
```

| Decisão | Motivação | Consequência |
| --- | --- | --- |
| Dados da 2.0 separados dos de torres | Evoluir sem arriscar vistorias existentes | Os dois módulos convivem; a migração fica para depois |
| Modelo publicado não muda | Preservar o sentido das vistorias antigas | Alterar gera uma nova versão |
| Revisão mantém o número | Corrigir sem apagar o que foi emitido | Cada emissão fica no histórico |
| Conferência por QR sem servidor | Manter o funcionamento offline | Só confere quem tem a vistoria no aparelho |
| Local nas fotos é opcional | Privacidade | Sem permissão ou sinal, a foto é guardada sem local |

## Correção de restauração: SQLite PERSIST

**Problema:** uma instalação em Android deixou um arquivo de journal do SQLite não vazio, mas sem transação ativa. A versão antiga tratou sua existência/tamanho como erro e bloqueou a restauração.

**Ajuste na 1.1.2+4:** processo de recuperação/consolidação pelo próprio SQLite, verificações de arquivos auxiliares, integridade e proteção de rollback.

**Evidência:** 106 casos de restauração dentro de uma suíte total de 757 testes aprovados, além da validação em Xiaomi 12. Isso não garante compatibilidade universal.

## Segurança e limites de publicação

O repositório é um **portfólio documental**. Não inclui código privado, APK, bases SQLite, ZIPs de backup, certificados de assinatura, dados ou fotos reais de campo. Capturas ilustrativas devem ser revisadas antes de publicação.

Para informações práticas, consulte o [manual do usuário](MANUAL_DO_USUARIO.md), a [política de privacidade e backup](PRIVACIDADE_E_BACKUP.md) e o [estado atual](STATUS_ATUAL.md).
