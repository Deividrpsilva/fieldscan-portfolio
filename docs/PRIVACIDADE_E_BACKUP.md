# Privacidade, armazenamento e backup

O FieldScan é um aplicativo **offline**. No MVP, as informações de cidades, linhas, torres, campanhas, vistorias e fotografias ficam no próprio dispositivo.

## O que o usuário deve saber

- Não existe sincronização automática dos dados com um servidor.
- Desinstalar o aplicativo ou usar **Limpar dados** pode remover informações locais.
- **Exportar relatório** entrega PDFs e fotografias; **Criar backup completo** destina-se à recuperação de dados.
- A restauração **substitui** os dados atuais pelos do arquivo selecionado.
- O ZIP de backup **não possui senha**. Deve ser guardado em local seguro e compartilhado apenas com pessoas autorizadas.
- Antes de trocar de celular, gere e copie um backup completo para outro local.

## O que muda na prévia 2.0

- **Local nas fotos:** é opcional e pede permissão. Quando ligado, fica escrito na imagem e nos dados internos da foto. Quem recebe a foto ou o PDF vê o local.
- **Endereço:** para obtê-lo, as coordenadas são enviadas ao serviço de mapas do Android. O aplicativo avisa antes.
- **Anexos do projeto** entram no backup, que continua **sem senha**.
- **Logo e dados da empresa** usados no relatório não entram no backup.

## Política deste repositório público

Não colocar em commits, issues, screenshots ou discussões públicas:
- Backups ZIP, bases SQLite e registros reais de vistoria.
- Fotos de clientes, estruturas restritas, coordenadas e outras informações sensíveis.
- APKs de distribuição interna, certificado `.p12`, senhas ou chaves de assinatura.
- Dumps de diagnóstico com dados pessoais ou caminhos que revelem segredos.

Capturas de interface para portfólio devem usar **dados fictícios** ou passar por revisão antes da publicação.

## Sobre os testes documentados

O conjunto de demonstração restaurado no Xiaomi foi usado na homologação. O hash SHA-256 entre o arquivo no telefone e no computador confirmou que a transferência do backup não alterou o conteúdo, mas isso não substitui cópias redundantes e testes periódicos de restauração.

Este documento descreve práticas de operação e publicação do portfólio; não é uma política formal de conformidade regulatória.
