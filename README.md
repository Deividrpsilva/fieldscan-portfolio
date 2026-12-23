<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/2.0/logo_horizontal_escuro.png">
    <img src="docs/assets/2.0/logo_horizontal_claro.png" alt="FieldScan" width="400">
  </picture>
</p>

# FieldScan

**Vistorias de campo offline para Android**

O FieldScan mantém as fotos junto da vistoria que as originou. A equipe pode interromper o trabalho, voltar ao ponto em que parou e entregar os relatórios sem precisar separar as imagens na galeria do celular. Ele nasceu para torres de transmissão, e a versão 2.0 atende vistorias de qualquer tipo.

| Versão | Situação em 23/12/2026 |
| --- | --- |
| **1.1.2 · build 4** | Estável, para torres de transmissão. Validada no Xiaomi 12 |
| **2.0 (prévia)** | Funções concluídas, em avaliação num aplicativo de teste |

[Conheça a 2.0](docs/VERSAO_2_0.md) · [Estado atual](docs/STATUS_ATUAL.md) · [Guia da 1.1.2 com 10 telas](docs/GUIA_VISUAL.md) · [Manual de campo](docs/MANUAL_DO_USUARIO.md) · [Arquitetura](docs/ARQUITETURA_E_DECISOES.md) · [Validação](docs/VALIDACAO_E_QUALIDADE.md)

## FieldScan 2.0

<p align="center">
  <img src="docs/assets/2.0/painel-claro.jpg" width="220" alt="Painel da prévia 2.0 com o botão Iniciar vistoria e os cartões de acompanhamento">
  <img src="docs/assets/2.0/formulario.jpg" width="220" alt="Formulário de vistoria montado a partir de um modelo">
  <img src="docs/assets/2.0/relatorio-capa.jpg" width="330" alt="Primeira página do relatório PDF, com número, revisão e QR">
</p>

- **Modelos próprios:** a equipe monta o formulário de cada tipo de vistoria.
- **Projetos:** cliente, local, período, vistorias previstas e anexos.
- **Fotos com contexto:** legenda, data, hora e local opcional gravados na imagem.
- **Relatório completo:** PDF numerado, com laudo, assinatura e a marca da empresa.
- **Histórico confiável:** revisões, comparativo entre vistorias e conferência por QR sem internet.
- **Nova identidade visual** e painel de acompanhamento.

*Telas do aplicativo de teste, com dados fictícios.* [Ver a 2.0 tela por tela](docs/VERSAO_2_0.md)

## Torres de transmissão: versão 1.1.2

<p align="center">
  <img src="docs/assets/painel-inicial.jpg" width="220" alt="Painel com a vistoria da torre T-24A disponível para retomada">
  <img src="docs/assets/vistoria-fotos.jpg" width="220" alt="Vistoria com as três fotos obrigatórias e uma ocorrência">
  <img src="docs/assets/zip-pronto.jpg" width="220" alt="Pacote de relatórios pronto para salvar ou compartilhar">
</p>

*Da esquerda para a direita, painel inicial, registro fotográfico e entrega do ZIP. As capturas do manual usam dados de teste. A tela de vistoria é de uma versão anterior.*

### Da campanha à vistoria

A **torre** identifica a estrutura. A **vistoria** registra uma visita. A **campanha** reúne as vistorias de um período ou trabalho. Assim, a equipe pode retornar à mesma torre sem perder o histórico da visita anterior.

1. **Preparar a visita.** Em **Cidades e campanhas**, selecione a cidade e escolha uma campanha aberta ou crie uma nova. Localize a torre pela linha de transmissão. Um exemplo do manual é **Canoas → LT 230 kV → T-24A**.
2. **Fotografar.** Registre a **base da torre**, a **vista para trás** e a **vista para frente**. Acrescente fotos de ocorrências como erosão, vegetação ou acesso prejudicado.
3. **Retomar e conferir.** Se precisar parar, use **Continuar vistoria** para recuperar o registro e as fotos salvas. Confira a nitidez das imagens e a identificação da torre antes de concluir.
4. **Revisar o histórico.** Consulte as visitas concluídas e abra uma nova vistoria a cada retorno. Concluir uma vistoria mantém a campanha aberta. O encerramento da campanha é manual.

<p align="center">
  <img src="docs/assets/campanha.jpg" width="240" alt="Campanha aberta com alerta de inatividade e botão para encerramento manual">
  <img src="docs/assets/conclusao.jpg" width="240" alt="Vistorias concluídas em diferentes torres da mesma campanha">
</p>

*Uma campanha pode continuar aberta mesmo com todas as vistorias concluídas. O aviso de inatividade permite revisar essa decisão.*

### Entrega dos relatórios

Em **Exportar relatórios**, o operador confere o conteúdo antes de tocar em **Gerar ZIP**. Depois, pode salvar o pacote no aparelho ou compartilhá-lo.

<p align="center">
  <img src="docs/assets/exportacao.jpg" width="245" alt="Confirmação de exportação com uma vistoria concluída e outra em andamento">
</p>

**Como ler a confirmação acima** — A campanha tem duas vistorias. A concluída entra no ZIP com relatório individual e três fotos. A vistoria em andamento aparece apenas no relatório geral da campanha. A exportação mantém os registros no aplicativo.

## Trabalho offline e recuperação

O aplicativo funciona sem login e sem internet. Cadastros e vistorias ficam no SQLite local, e as fotos permanecem no aparelho. Não há sincronização automática com a nuvem. Na 2.0, a única consulta externa é opcional: transformar o local da foto em endereço, pelo serviço de mapas do Android.

| Objetivo | Arquivo | Uso |
| --- | --- | --- |
| Entregar a inspeção | ZIP de exportação | Reúne relatórios PDF e fotografias para a equipe. |
| Recuperar o aplicativo | ZIP de backup completo | Preserva cadastros, vistorias e fotos para restauração. |

**O backup não tem senha.** Guarde uma cópia em local seguro fora do celular antes de limpar os dados ou desinstalar o app. A restauração mostra uma prévia e exige confirmação porque substitui os dados atuais. [Cuidados com privacidade e backup](docs/PRIVACIDADE_E_BACKUP.md)

## Engenharia e estágio do projeto

O aplicativo usa **Flutter e Dart** na interface, **Riverpod** no gerenciamento de estado, **SQLite** via `sqflite` na persistência e **Kotlin** nas integrações nativas do Android.

Na versão **1.1.2+4**, o trabalho se concentrou na restauração de backups. No Xiaomi 12 com HyperOS, o SQLite mantinha o arquivo de journal no modo `PERSIST`. A correção passou a delegar ao SQLite a consolidação das transações. Após restaurar o backup de demonstração, foi possível confirmar que as vistorias e as fotos continuavam disponíveis ao reabrir o aplicativo.

| Verificação documentada | Resultado |
| --- | --- |
| Testes automatizados | 757 de 757 aprovados, incluindo 106 de restauração |
| Análise estática | `flutter analyze` sem problemas |
| Atualização no emulador | Vistorias e fotos preservadas |
| Xiaomi 12 | Atualização sem desinstalar e restauração verificadas |
| Teste externo em outro Android | Pendente na última atualização documentada |

A tabela acima é da 1.1.2. A prévia 2.0 tem **1.243 de 1.243** testes automatizados aprovados, e o painel, o PDF e as fotos já foram conferidos no Xiaomi 12.

O próximo passo da 1.1.2 é avaliar câmera, retomada, exportação e recuperação em campo com um testador convidado. [Roteiro do beta fechado](docs/TESTE_BETA.md) · [Próximas etapas](docs/ROADMAP.md)

## Evolução e autoria

[História do projeto](docs/HISTORICO_DO_PROJETO.md) · [Entregas por etapa](docs/EVOLUCAO_POR_ETAPAS.md) · [Histórico de versões](CHANGELOG.md)

**Deivid Robinson** — concepção, arquitetura, desenvolvimento, testes e validação, com apoio de ferramentas de IA.

Este repositório reúne a documentação pública do FieldScan. O código-fonte é proprietário e a distribuição do APK é privada.

© 2026 Deivid Robinson. Todos os direitos reservados sobre os materiais próprios. Componentes de terceiros seguem suas respectivas licenças.
