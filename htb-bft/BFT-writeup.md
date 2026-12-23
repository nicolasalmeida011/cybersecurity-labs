# Hack The Box – Sherlock BFT (forense de MFT)

## Cenário
Usuário recebeu um link por e-mail, baixou um ZIP e um script
malicioso se conectou a um servidor de comando e controle (C2).

## Ferramentas
MFTECmd, Timeline Explorer e PowerShell

## Linha do tempo (13/02/2024, UTC)
- 16:34:40 - ZIP inicial aparece em Downloads
- 16:38:39 - invoice.bat é criado no disco

## Cadeia do ataque
E-mail > Google Drive > ZIP > invoices.zip > invoice.bat > PowerShell > C2

## IOCs
- Arquivo: invoice.bat
- C2: 43[.]204[.]110[.]203:6666
- ZIP inicial: Stage-20240213T093324Z-001.zip
- Origem: hxxps://storage.googleapis[.]com/drive-bulk-export-anonymous/...

## Detecção e resposta
- Alertar PowerShell oculto, com bypass, baixando e executando código
- Isolar a máquina, bloquear o IOC e trocar as credenciais

## O que aprendi
- A MFT registra os arquivos do disco e ajuda a reconstruir
  a linha do tempo de um ataque.
- O Zone.Identifier mostra de onde um arquivo baixado veio.
- Arquivos muito pequenos podem ficar dentro da própria MFT,
  então consegui ler o script mesmo ele tendo o comando de se apagar.
- Minha maior dificuldade foi preparar o ambiente e filtrar
  muitos dados até chegar ao arquivo certo.
- Em um alerta parecido, eu verificaria a origem do arquivo,
  os comandos do PowerShell e as conexões de rede.
