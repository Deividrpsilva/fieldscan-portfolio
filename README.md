# FieldScan

**Sistema de vistorias de campo offline para linhas de transmissão de energia.**

Aplicativo Android desenvolvido para organizar inspeções de torres, fotografias e relatórios mesmo em locais sem conectividade. O projeto segue em evolução, com uma versão estável já homologada em aparelho físico.

## Versão atual

**FieldScan 1.1.0 (build 2) — etapa 8.4B.1**  
Homologação concluída em **30/11/2026**, no emulador Pixel 6 e no Xiaomi 12.

## O problema

Organizar fotografias e registros de várias torres manualmente consome tempo e aumenta o risco de erros. O FieldScan centraliza esse trabalho em um fluxo de vistoria estruturado.

## Funcionalidades

- Cadastro de cidades, linhas de transmissão e torres.
- Vistorias com fotografias padronizadas e registro de ocorrências.
- Organização de campanhas e histórico de inspeções.
- Painel de acompanhamento com indicadores, atalhos e retomada de vistorias.
- Avisos de inatividade de campanhas, sem encerramento automático.
- Relatórios PDF e exportação organizada em ZIP.
- Backup e restauração local.
- Temas claro, escuro e automático.
- Operação offline, sem necessidade de conta ou servidor.

## Tecnologias

Flutter · Dart · Android · Kotlin · SQLite · Riverpod

## Qualidade e homologação

Resultados registrados para a versão **1.1.0+2**, em 30/11/2026:

| Ambiente | Resultado registrado |
| --- | --- |
| Testes automatizados no Windows | 554/554 aprovados |
| Emulador Android Pixel 6 | 78/78 verificações manuais |
| Xiaomi 12 | 8/8 verificações da atualização de produção |

A atualização foi instalada sobre a versão anterior sem desinstalação. Os dados existentes permaneceram acessíveis durante a homologação. Os procedimentos de backup anterior e posterior à atualização também foram validados.

Esses resultados descrevem os testes executados e não equivalem a uma certificação independente ou garantia de ausência de falhas.

## Histórico de versões

Veja [CHANGELOG.md](CHANGELOG.md).

## Demonstração

Este repositório é um portfólio do projeto. Capturas de tela e vídeos poderão ser incluídos após revisão, usando **apenas dados fictícios**, sem fotografias reais de campo, informações de clientes ou localização sensível.

O aplicativo ainda não está em distribuição comercial. **APKs, backups, bancos de dados e código-fonte proprietário não são publicados aqui.**

## Autor e contato

Desenvolvido por **Deivid Robinson**, com apoio de ferramentas de IA e validação prática pelo autor.

Contato: [perfil no GitHub](https://github.com/Deividrpsilva).

## Direitos autorais

Copyright © 2026 Deivid Robinson. Todos os direitos reservados sobre os materiais de autoria própria. O FieldScan é um software proprietário; seu código-fonte não é disponibilizado neste repositório. Componentes de terceiros permanecem sujeitos às respectivas licenças.
