# Plano de teste beta fechado — FieldScan 1.1.2+4

**Objetivo:** validar o fluxo de inspeção num outro aparelho Android e obter feedback de quem trabalha em campo. Inicialmente, apenas um testador convidado.

## Preparação

- Receber o APK oficial em canal privado diretamente do desenvolvedor; não baixar APK de fonte desconhecida.
- Informar **marca, modelo e versão do Android**.
- Testar preferencialmente primeiro com **dados fictícios** e fotos autorizadas.
- Verificar câmera, bateria, espaço livre e funcionamento offline.
- Seguir as regras da empresa/equipe para fotografar estruturas e compartilhar relatórios.

## Cenário mínimo de teste

1. Instalar e abrir o aplicativo, concedendo permissão à câmera.
2. Cadastrar uma cidade, uma linha e uma torre de teste.
3. Criar ou selecionar uma campanha aberta.
4. Iniciar uma vistoria da torre.
5. Registrar **base**, **vista para trás** e **vista para frente**.
6. Adicionar pelo menos uma foto extra com ocorrência, quando aplicável.
7. Fechar e abrir o app; conferir registros e fotografias.
8. Concluir a vistoria e consultá-la no histórico.
9. Gerar um ZIP de relatório, abri-lo e conferir PDFs e imagens.
10. Criar um backup completo e copiar o ZIP para um local seguro e autorizado.

**Teste adicional:** repetir as etapas essenciais em modo avião, sem arriscar dados reais.

## Registro de problemas

Copie e preencha este modelo ao comunicar um erro:

```text
FieldScan: 1.1.2 (build 4)
Aparelho / Android:
Data e horário aproximado:
Tela / operação:
O que fiz:
O que esperava:
O que aconteceu:
Acontece novamente?:
Print sem dados sensíveis (se possível):
```

**Não envie:** dados de clientes, coordenadas sensíveis, banco SQLite, backup ZIP, arquivos com fotografias não autorizadas, credenciais ou certificados em canais públicos.

## Critérios para concluir o beta

- Dados e fotos acessíveis após reiniciar o aplicativo.
- Sem perda de fotografias durante a vistoria.
- ZIP gerado e verificado.
- Backup completo gerado e copiado.
- Principais dificuldades de navegação registradas.
- Eventuais bugs classificados antes de distribuir para mais pessoas.

O beta só deve ser marcado como **concluído** depois da execução real e do retorno do testador.

Consulte também o [manual do usuário](MANUAL_DO_USUARIO.md).
