# Vinylla

Player de música para Windows que imita um toca-discos, com filtro de som analógico (chiado, estalos e calor). Toca os arquivos do seu PC e CDs de áudio.

![Tela do Vinylla tocando um disco](tela.jpg)

## Baixar

1. Abra a [versão mais nova](https://github.com/hudsonmont/vinylla/releases/latest).
2. Baixe o `Vinylla-<versão>-setup.exe`.
3. Rode o instalador. Não pede administrador.

Precisa do Windows 10 ou mais novo, 64 bits. O instalador não é assinado, então o Windows pode avisar "autor desconhecido".

## Conferir o arquivo

O SHA-256 é um código que muda se o arquivo mudar. No PowerShell, na pasta do download:

```powershell
Get-FileHash .\Vinylla-*-setup.exe -Algorithm SHA256
```

O resultado tem de ser igual ao do arquivo `.sha256` da mesma publicação.

## Privacidade

O app não coleta dados. Ele usa a internet só nestes casos:

- **Ajuda → Verificar atualização** pergunta ao GitHub qual é a versão mais nova.
- **Nomes do CD:** o app envia ao [MusicBrainz](https://musicbrainz.org) o índice do disco (onde cada faixa começa e acaba) e o nome do app, com a versão e o link de download. Se houver capa, o app a pede ao [Cover Art Archive](https://coverartarchive.org), que guarda as imagens no Internet Archive; esse pedido leva o código do álbum achado. Esses sites veem o seu endereço IP e podem registrar o pedido.

A busca de nomes acontece quando você a pede no menu **Arquivo**. Ela só fica automática se você aceitar, na pergunta que aparece no primeiro CD, e dá para desligar no mesmo menu.

Os nomes e as capas ficam só no seu PC.

Este repositório tem só os instaladores. O código não é público.
