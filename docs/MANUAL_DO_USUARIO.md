# Manual do usuário — FieldScan 1.1.2 (build 4)

> Este documento é da versão estável **1.1.2**. Para a nova versão, veja a [prévia 2.0](VERSAO_2_0.md).

**Guia rápido para teste beta fechado em campo** · Atualizado em dezembro/2026.

Este guia acompanha o **manual ilustrado em PDF, de 11 páginas**, produzido para o primeiro testador externo. Esta versão em Markdown pode ser lida diretamente no GitHub. As capturas do PDF incluem algumas telas de versões anteriores (TorreCheck), identificadas como tal: os conceitos e fluxos foram preservados, mas nomes e detalhes visuais podem variar.

> **Importante:** os dados ficam no telefone. Exportar relatórios não equivale a criar um backup completo.

## 1. Instalação e primeiro acesso

1. Receba o APK oficial diretamente do desenvolvedor por canal confiável.
2. Abra o arquivo no Android e, quando necessário, autorize temporariamente a instalação por essa fonte.
3. Abra o FieldScan. Quando for fotografar, permita o acesso à câmera.
4. Confira bateria, espaço livre, câmera e armazenamento antes de ir a campo.
5. Após instalar, você pode revogar a permissão de instalação por fontes externas.

O aplicativo funciona **sem internet**, sem login e sem nuvem automática. Não desinstale o aplicativo nem use **Limpar dados** sem antes salvar um backup completo em outro local.

## 2. Entendendo a tela inicial

A tela inicial concentra os atalhos:

| Opção | Para que serve |
| --- | --- |
| **INICIAR VISTORIA** | Abre o fluxo para escolher ou cadastrar cidade, linha, torre e campanha. |
| **Continuar vistoria** | Retoma um registro em andamento, quando disponível. |
| **Cidades e campanhas** | Consulta e organiza locais e trabalhos cadastrados. |
| **Histórico de vistorias** | Acessa os registros e seus estados. |
| **Exportar relatórios** | Gera pacotes ZIP com PDFs e fotos. |
| **Configurações** | Tema, backup, restauração e informações do aplicativo. |

**Dica:** sob sol forte, use o tema **Claro** se melhorar a leitura.

## 3. Cidades, linhas e torres

O FieldScan organiza o trabalho assim:

**Cidade → Linha de transmissão → Torre → Vistoria**

Exemplo demonstrativo: **Canoas → LT 230 kV → T-24A → Vistoria do dia**.

1. Em **Cidades e campanhas** ou em **Iniciar vistoria**, selecione ou cadastre a cidade.
2. Dentro da cidade, selecione ou crie a linha de transmissão.
3. Selecione ou cadastre a torre com a identificação usada pela equipe.
4. Confira se a torre já existe antes de criar outra.

Uma mesma torre pode receber **múltiplas vistorias** em datas diferentes.

## 4. Campanhas

Uma campanha agrupa inspeções realizadas em um mesmo contexto ou período.

1. Selecione a cidade.
2. Escolha uma campanha aberta ou crie uma nova quando o aplicativo oferecer essa opção.
3. Escolha a linha e a torre.
4. Inicie a vistoria.

**Não encerre a campanha** enquanto ela ainda estiver sendo utilizada. Concluir uma vistoria e encerrar uma campanha são ações diferentes.

## 5. Fotografando a torre

Cada vistoria prevê três fotos padrão:

1. **Base da torre:** registre a base e os elementos relevantes à identificação.
2. **Vista para trás:** fotografe no sentido de retorno do alinhamento da linha.
3. **Vista para frente:** fotografe no sentido de avanço do alinhamento.

Para ocorrências, use as **fotos extras**. Exemplos: erosão, vegetação, dificuldade de acesso e danos. Inclua categoria e observação quando houver campo disponível.

Antes de sair da torre, abra as fotos e confirme **enquadramento e nitidez**. Refaça fotos inadequadas enquanto ainda estiver no local.

## 6. Concluir, retomar e consultar

- Se interromper o trabalho, volte ao painel e use **Continuar vistoria**, quando disponível.
- Antes de concluir, confira a torre, as três fotos padrão e as ocorrências.
- Uma vistoria concluída mantém o histórico; uma inspeção futura deve gerar **outra vistoria**.
- Para consultar registros, abra **Histórico de vistorias** ou acesse a campanha correspondente.

**Checklist:** torre correta · três fotos padrão · ocorrências revisadas · fotos legíveis · conclusão confirmada.

## 7. Exportar relatórios

1. Abra **Exportar relatórios** no painel ou a opção de exportação na campanha.
2. Confira as informações que serão incluídas.
3. Toque em **Gerar ZIP**.
4. Na tela de conclusão, escolha **Salvar no aparelho** ou **Compartilhar**.
5. Abra o ZIP e confira se os PDFs e as imagens estão presentes.

**Exportar não apaga os dados do aplicativo**, mas também **não substitui o backup completo**.

## 8. Criar um backup completo

1. Abra **Configurações → Criar backup completo**.
2. Aguarde o processamento e escolha **Salvar no aparelho**.
3. Copie o ZIP para um segundo local seguro (computador ou armazenamento autorizado).
4. Confira o arquivo copiado antes de depender dele.

O ZIP de backup **não é protegido por senha**. Não o envie a terceiros nem o inclua em repositórios públicos.

## 9. Restaurar um backup

**A restauração substitui os dados atuais do aplicativo pelos dados do ZIP selecionado.**

1. Se houver dados recentes no telefone, faça primeiro um backup atualizado.
2. Abra **Configurações → Restaurar backup**.
3. Selecione o ZIP correto e confira a prévia, incluindo os contadores de vistorias e fotos.
4. Confirme somente se quiser substituir os dados locais.
5. Depois, abra algumas vistorias e imagens e reinicie o aplicativo para conferir a persistência.

**Não restaure um backup apenas para visualizar um relatório.** Use o ZIP exportado para isso.

## 10. Checklist do primeiro teste beta

**Antes de sair:** APK oficial instalado; câmera autorizada; bateria e espaço suficientes; cidade, linha e campanha conferidas.

**Antes de entregar:** três fotos padrão revisadas; ocorrências registradas; vistoria concluída; ZIP gerado e aberto; backup completo salvo fora do celular.

**Se encontrar um problema:** não desinstale nem limpe dados; registre uma captura de tela, descreva os passos, anote o modelo do celular e a versão do Android e procure o desenvolvedor. Evite incluir dados confidenciais de clientes ou instalações nas capturas.

Veja também o [roteiro de teste beta](TESTE_BETA.md).

---

**Autoria:** Deivid Robinson · © 2026 FieldScan. Versão de documentação para teste controlado; não substitui os procedimentos de segurança da equipe nem autoriza a coleta/divulgação de informações restritas.
