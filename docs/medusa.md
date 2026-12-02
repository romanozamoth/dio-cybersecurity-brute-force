# Medusa

Medusa é uma ferramenta de auditoria de autenticação em serviços de rede. Sua arquitetura modular permite trabalhar com diferentes protocolos, dependendo dos módulos disponíveis na versão instalada. A ferramenta pode automatizar verificações de credenciais e executar tarefas em paralelo.

## Conceitos relacionados

- Força bruta: exploração de um espaço de combinações de credenciais.
- Ataque de dicionário: uso de candidatos previamente selecionados.
- Password spraying: tentativa de uma ou poucas senhas em várias contas.
- Credential stuffing: reutilização de credenciais previamente expostas.

Uma auditoria deve definir autorização, escopo, limites de tentativas, critérios de interrupção e proteção dos registros. Paralelismo pode aumentar a carga sobre serviços e provocar bloqueios ou indisponibilidade.

A ferramenta foi estudada conceitualmente. Não houve execução nem verificação de compatibilidade de módulos com os serviços propostos.
