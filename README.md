# Vinylla

Player de música para Windows que imita um toca-discos, com filtro de som analógico (chiado, estalos e calor). Toca os arquivos do seu PC.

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

O app não coleta dados. Ele só usa a internet quando você clica em **Ajuda → Verificar atualização**.

Este repositório tem só os instaladores. O código não é público.
