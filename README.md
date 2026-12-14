# JARVIS OS · atualizações

Este repositório guarda só os instaladores do JARVIS OS. O código-fonte e os dados pessoais não ficam aqui.

Cada versão é uma *release* com três arquivos:
- `JARVIS-OS-Setup-<versão>.exe`: o instalador;
- `atualizacao.json`: versão, nome do arquivo, SHA-256 e data;
- `atualizacao.json.sig`: assinatura Ed25519 de `atualizacao.json`.

O app só instala uma atualização se a assinatura conferir com a chave pública embutida nele e se o SHA-256 do instalador bater. Para usar a sincronização na nuvem, é preciso um convite.