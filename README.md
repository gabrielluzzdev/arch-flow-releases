# ArquiteturaLuzBotelho — instaladores

Este repositório guarda **apenas os instaladores** do programa
ArquiteturaLuzBotelho (Windows).

Ele é público por um motivo técnico: o programa instalado precisa conseguir
baixar a atualização sem nenhuma senha. Embutir um token de acesso dentro do
`.exe` não é uma opção — ele seria extraível por qualquer pessoa.

**O código-fonte não está aqui.** Ele fica em um repositório privado separado.
Aqui ficam somente os arquivos gerados pela compilação:

- `ArquiteturaLuzBotelho-Setup-X.Y.Z.exe` — o instalador
- `latest.yml` — o arquivo que diz ao programa qual é a versão mais recente
- `.blockmap` — usado para baixar só as partes que mudaram

Os arquivos são publicados automaticamente pela esteira do repositório privado
a cada nova versão. Não edite nada aqui na mão.

## Instalação

Baixe o `.exe` mais recente em **Releases** e execute. Os dados do programa
ficam fora da pasta de instalação, então atualizar nunca mexe no financeiro.
