# FieldScan — Conheça o aplicativo por dentro

> Este documento é da versão estável **1.1.2**. Para a nova versão, veja a [prévia 2.0](VERSAO_2_0.md).

**Guia visual do FieldScan 1.1.2 (build 4)** · Android · atualização: 10/12/2026

> **MVP validado no Xiaomi 12.** O aplicativo está em preparação para um **beta fechado com testador externo**. As imagens foram extraídas do [manual ilustrado de 11 páginas](MANUAL_DO_USUARIO.md) e incluem telas capturadas durante testes. Algumas capturas usam o nome antigo **TorreCheck** ou pertencem a versões anteriores, conforme indicado no manual original. Elas exemplificam o fluxo; podem não refletir cada detalhe da interface 1.1.2.

## Por que o FieldScan existe?

Fotografias de torres de transmissão precisam estar vinculadas a uma estrutura identificada, uma vistoria e uma campanha. Fazer isso manualmente em galerias ou conversas aumenta o risco de confusão e retrabalho.

O FieldScan reúne **cadastro, inspeção, fotos, histórico e exportação** em um aplicativo Android projetado para funcionar **sem internet**.

**Fluxo do trabalho:**

```text
Cidade → Linha de transmissão → Torre
                   ↓
                Campanha
                   ↓
                Vistoria
                   ↓
       Fotos padrão + ocorrências
                   ↓
         Histórico + PDF/ZIP
```

## 1. Painel inicial: tudo em um lugar

<p align="center">
  <img src="assets/painel-inicial.jpg" width="320" alt="Captura do painel FieldScan com indicadores e atalhos para iniciar vistoria, histórico, cidades e campanhas, exportação e configurações.">
</p>

Na tela principal, é possível **iniciar uma vistoria**, **continuar** um registro em andamento, acessar **cidades e campanhas**, consultar o **histórico**, **exportar relatórios** e abrir as **configurações**. O painel apresenta indicadores de trabalho.

Os temas **claro, escuro e automático** ajudam a adaptar a leitura aos ambientes de campo.

## 2. Cadastros: cidade, linha e torre

<p align="center">
  <img src="assets/cadastro-de-torres.jpg" width="320" alt="Tela de cadastro e seleção de torres usada como exemplo no manual do FieldScan.">
</p>

O cadastro segue a hierarquia **cidade → linha de transmissão → torre**. A identificação da torre é livre, incluindo códigos não sequenciais, e o app procura evitar cadastros duplicados. Uma torre pode receber **mais de uma vistoria** ao longo do tempo.

*Captura de uma versão anterior, identificada no manual como TorreCheck.*

## 3. Campanhas: organizar o período de trabalho

<p align="center">
  <img src="assets/campanha.jpg" width="320" alt="Captura da tela de campanha com vistorias vinculadas, alerta de inatividade e ações de encerramento e exportação.">
</p>

Uma **campanha** agrupa vistorias realizadas em determinado contexto ou período. Ela pode reunir diferentes torres e registros. Há avisos de inatividade, mas **encerrar uma campanha é uma ação manual** — diferente de concluir cada vistoria.

## 4. Vistoria fotográfica: três imagens padrão

<p align="center">
  <img src="assets/vistoria-fotos.jpg" width="320" alt="Captura da vistoria com campos para fotos da base, vista para trás, vista para frente e ocorrências extras.">
</p>

O roteiro fotográfico mínimo contempla:

1. **Base da torre** — enquadrar a base e elementos necessários à identificação.
2. **Vista para trás** — registrar a direção de retorno do alinhamento.
3. **Vista para frente** — registrar a direção de avanço do alinhamento.

Além disso, é possível adicionar **fotos extras** de ocorrências, como erosão, vegetação, danos ou acesso prejudicado, com informações complementares. Antes de concluir, o operador deve conferir enquadramento e nitidez.

*Captura ilustrativa de versão anterior, identificada no manual.*

## 5. Conclusão e histórico

<p align="center">
  <img src="assets/conclusao.jpg" width="320" alt="Captura de campanha mostrando vistorias concluídas e histórico organizado por torre.">
</p>

Uma vistoria pode ser retomada enquanto estiver em andamento. Depois de concluída, permanece consultável no histórico. **Uma nova visita à mesma torre deve gerar uma nova vistoria**, sem reutilizar o registro anterior.

## 6. Exportação: relatório pronto para entregar

<p align="center">
  <img src="assets/exportacao.jpg" width="270" alt="Tela de confirmação antes de exportar relatórios de uma campanha.">
  &nbsp;
  <img src="assets/zip-pronto.jpg" width="270" alt="Tela de ZIP pronto com ações para salvar ou compartilhar o relatório.">
</p>

Ao exportar, o aplicativo prepara um **ZIP com relatórios PDF e fotografias**. O operador confirma o conteúdo e escolhe entre **salvar no aparelho** ou **compartilhar**.

**Atenção:** exportar o relatório **não** substitui o backup completo dos dados do aplicativo.

## 7. Backup completo: proteger o trabalho

<p align="center">
  <img src="assets/configuracoes-backup.jpg" width="270" alt="Tela de configurações com acesso à criação e restauração de backup.">
  &nbsp;
  <img src="assets/backup-pronto.jpg" width="270" alt="Tela de backup pronto com opção de salvar o arquivo.">
</p>

O FieldScan guarda dados e fotos **localmente**; não há nuvem automática. Por isso, o recurso de **backup completo** protege os cadastros e registros para uma eventual recuperação.

É importante salvar o ZIP e manter **uma cópia em outro local seguro**. O arquivo de backup não é protegido por senha: não deve ser enviado para repositórios públicos ou compartilhado sem autorização.

## 8. Restauração: confirmação antes de substituir dados

<p align="center">
  <img src="assets/restauracao.jpg" width="320" alt="Captura da tela de restauração mostrando informações do backup e aviso de substituição dos dados atuais.">
</p>

A restauração permite recuperar um backup completo, mas **substitui os dados atuais** do aplicativo. O usuário precisa verificar a prévia e confirmar a operação. Antes de restaurar, deve salvar outro backup caso existam novos registros no aparelho.

A versão **1.1.2+4** corrigiu um caso de restauração envolvendo o journal do SQLite em modo **PERSIST**, observado no Xiaomi 12. A correção foi coberta por testes automatizados e conferida em dispositivo real, sem representar garantia de compatibilidade com todos os Androids.

## 9. Situação atual e próximo passo

| Verificação | Situação |
| --- | --- |
| Suíte automatizada | **757/757 aprovados** |
| Testes específicos de restauração | **106/106 aprovados**, parte da suíte acima |
| Análise estática | Sem problemas |
| Restauração e persistência no Xiaomi 12 | Verificadas |
| APK release assinado | Disponível para distribuição privada |
| Beta externo de campo | **Em preparação — ainda não concluído** |

O próximo marco é validar instalação, câmera, retomada, exportação, backup e usabilidade em **outro aparelho Android**, com um testador convidado.

## Continuar explorando

- [Manual do usuário completo, em texto](MANUAL_DO_USUARIO.md)
- [Estado atual do projeto](STATUS_ATUAL.md)
- [Como participar do teste beta](TESTE_BETA.md)
- [Arquitetura e decisões técnicas](ARQUITETURA_E_DECISOES.md)
- [Evolução do desenvolvimento](EVOLUCAO_POR_ETAPAS.md)
- [Histórico de versões](../CHANGELOG.md)

---

**Deivid Robinson · FieldScan © 2026.** Capturas de demonstração extraídas do manual do usuário. O código-fonte, os APKs, backups e dados reais de campo não são publicados neste portfólio.
