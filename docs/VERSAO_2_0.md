# FieldScan 2.0 — prévia em teste

**Situação em 23/12/2026:** funções concluídas e em avaliação, num aplicativo de teste separado. A versão estável continua sendo a **1.1.2 (build 4)**.

A 2.0 leva a ideia do FieldScan para **vistorias em campo de qualquer tipo**. O módulo de torres de transmissão continua no aplicativo, em área própria.

> As telas são do aplicativo de teste no emulador, com **dados fictícios**. Em algumas delas, as cores foram ajustadas à nova identidade visual depois da captura.

## Nova identidade visual

O símbolo passou a ser um **F com cantos de leitura**, em azul. Ele aparece no aplicativo, no ícone, na abertura e no cabeçalho dos relatórios da 2.0. Os temas claro, escuro e automático foram mantidos.

<p align="center">
  <img src="assets/2.0/painel-claro.jpg" width="260" alt="Painel da prévia 2.0 no tema claro, com o botão Iniciar vistoria e os cartões de acompanhamento">
  &nbsp;
  <img src="assets/2.0/painel-escuro.jpg" width="260" alt="Painel da prévia 2.0 no tema escuro">
</p>

## 1. Modelos de vistoria

A equipe monta o próprio formulário, com campos de texto, número, sim/não, seleção, data e foto. Um modelo publicado não é alterado: a mudança vira uma nova versão, e as vistorias antigas continuam como foram feitas.

## 2. Projetos

Cada projeto reúne cliente, contato, local, período e responsáveis. Também mostra quantas vistorias estão previstas e quantas faltam, e guarda anexos como contrato, ART e planta (PDF, JPEG ou PNG).

<p align="center">
  <img src="assets/2.0/projeto.jpg" width="260" alt="Projeto com dados do cliente e vistorias previstas por modelo">
  &nbsp;
  <img src="assets/2.0/anexos.jpg" width="260" alt="Projeto com um contrato e uma planta anexados">
</p>

## 3. Preenchimento em campo

- Um cartão para cada campo de foto, com a contagem do que falta.
- Data, hora e local gravados numa faixa da imagem. **O local é opcional** e pode ser desligado.
- Legenda por foto.
- Laudo, recomendações, conclusão técnica, responsável e assinatura na tela, todos opcionais.

<p align="center">
  <img src="assets/2.0/formulario.jpg" width="230" alt="Formulário de vistoria de obra civil">
  <img src="assets/2.0/fotos-legendas.jpg" width="230" alt="Fotos da vistoria com legenda, data e local">
  <img src="assets/2.0/laudo-assinatura.jpg" width="230" alt="Assinatura, conclusão técnica e laudo">
</p>

## 4. Relatório PDF

O relatório sai numerado por ano, como `FS-2026-0001`, com sumário, índice de fotos e cor, logo e dados da empresa. O envio pode ser só do PDF ou do PDF com um ZIP das fotos.

<p align="center">
  <img src="assets/2.0/pdf-pronto.jpg" width="250" alt="PDF pronto, com opções para compartilhar ou salvar">
  &nbsp;
  <img src="assets/2.0/relatorio-capa.jpg" width="370" alt="Primeira página do relatório, com número, revisão e QR">
</p>

## 5. Revisões e comparativo

Uma vistoria concluída pode ser reaberta com motivo. O número é mantido, o relatório vira **Rev. 1** e as emissões anteriores ficam no histórico.

O comparativo coloca lado a lado duas vistorias do mesmo projeto e modelo e destaca as respostas que mudaram.

<p align="center">
  <img src="assets/2.0/revisoes.jpg" width="250" alt="Histórico de revisões de uma vistoria">
  &nbsp;
  <img src="assets/2.0/relatorio-comparativo.jpg" width="370" alt="Relatório comparativo com as respostas alteradas em destaque">
</p>

## 6. Conferência por QR

O PDF traz um QR e um código curto. O próprio aplicativo confere, **sem internet**, se o relatório corresponde à vistoria guardada no aparelho.

**Limites:** não é assinatura digital e só funciona no aparelho que tem a vistoria. Os dados mostrados na tela precisam ser comparados com os do papel.

<p align="center">
  <img src="assets/2.0/conferir-relatorio.jpg" width="260" alt="Conferência de um relatório com o resultado Autêntico">
</p>

## 7. Acompanhamento

O painel mostra rascunhos, concluídas, pendentes, ressalvas e não conformidades. Também traz o andamento dos projetos e as conclusões por mês, com filtros por período, cliente, cidade e projeto.

<p align="center">
  <img src="assets/2.0/graficos.jpg" width="300" alt="Andamento dos projetos e gráfico de vistorias concluídas por mês">
</p>

## O que já foi verificado

| Verificação | Resultado |
| --- | --- |
| Suíte automatizada (Windows, 23/12/2026) | **1.243/1.243** testes aprovados |
| Análise estática | `flutter analyze` sem problemas |
| Emulador Android | Fluxos principais conferidos com dados fictícios |
| Xiaomi 12 | PDF, envio, carimbo das fotos e nova identidade conferidos |

## O que falta

- Ler o QR com a câmera de um celular.
- Conferir o endereço no carimbo das fotos em campo.
- Recolher as opiniões de uso e preparar a versão oficial.

[Estado atual](STATUS_ATUAL.md) · [Roadmap](ROADMAP.md) · [Voltar ao início](../README.md)
