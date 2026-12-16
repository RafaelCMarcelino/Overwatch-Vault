# Overwatch Vault

Gerencie suas contas de Overwatch em um cofre local criptografado. O Overwatch Vault reúne dados das contas, elos competitivos e informações do modo Stadium em um aplicativo para Windows.

## Download

[![Baixar Overwatch Vault para Windows x64](https://img.shields.io/badge/BAIXAR-Windows%20x64-167D5A?style=for-the-badge&logo=windows)](https://github.com/RafaelCMarcelino/Overwatch-Vault/releases/download/v1.0.0/Overwatch-Vault-v1.0.0-Windows-x64.zip)

[Ver a release v1.0.0 e os detalhes do download](https://github.com/RafaelCMarcelino/Overwatch-Vault/releases/tag/v1.0.0)

## Funcionalidades

- Cofre local protegido por senha mestra e criptografia AES-256-GCM, com derivação de chave PBKDF2-SHA-256.
- Cadastro e organização de contas, BattleTags, plataforma, região, dados de acesso e anotações.
- Registro de elos por função no Competitivo, incluindo 6v6, e acompanhamento de elos no Stadium.
- Busca e filtros para localizar contas e comparar informações rapidamente.
- Consulta manual ou sincronização automática de elos de perfis públicos. A sincronização não envia as credenciais das contas.
- Exportação e importação de backups criptografados.

## Instalação

1. Baixe o ZIP da seção [Releases](https://github.com/RafaelCMarcelino/Overwatch-Vault/releases/latest).
2. Extraia o conteúdo do ZIP para uma pasta.
3. Execute `Overwatch-Vault.exe` ou `INICIAR-APP.cmd`.
4. No primeiro acesso, crie uma senha mestra com pelo menos 12 caracteres e cadastre suas contas.

O runtime do aplicativo está incluído. Não é necessário instalar Node.js.

## Atalhos de teclado

| Atalho | Ação |
| --- | --- |
| `Ctrl` + `Shift` + `L` | Bloquear o cofre |
| `Ctrl` + `Shift` + `V` | Alternar a visualização compacta |

## Segurança e privacidade

O cofre é armazenado no perfil local do Windows e criptografado com AES-256-GCM. A senha mestra não deve ser compartilhada; escolha uma senha forte e mantenha os backups criptografados em local seguro. Se esquecer a senha mestra, não será possível desbloquear o cofre.

A consulta de elos usa dados de perfis públicos e um serviço externo. As credenciais cadastradas no cofre não são transmitidas pela sincronização de elos. Proteja também sua sessão do Windows e os arquivos de backup exportados.

## Independência

Overwatch Vault é um projeto independente, não afiliado, endossado ou patrocinado pela Blizzard Entertainment. Overwatch e as marcas relacionadas pertencem aos seus respectivos titulares.