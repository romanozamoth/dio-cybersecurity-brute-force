# Password spraying em SMB

SMB é utilizado para compartilhamento de arquivos e outros recursos de rede. A autenticação depende da implementação e da infraestrutura de identidade utilizada.

## Cenário teórico

Diferentemente de tentativas concentradas em uma única conta, password spraying distribui tentativas de uma ou poucas senhas entre várias identidades. A enumeração de usuários consiste na descoberta de identidades existentes e representa um risco adicional quando informações de contas são expostas indevidamente.

## Indicadores defensivos

Falhas distribuídas entre várias contas, padrões incomuns de autenticação e acessos fora do perfil habitual devem ser correlacionados. A análise precisa considerar o contexto, pois erros legítimos também podem gerar falhas.

## Mitigação

Restringir SMB a redes autorizadas, desativar SMBv1 quando possível, eliminar contas obsoletas, exigir senhas únicas, reduzir exposição de informações de identidade e correlacionar eventos de autenticação. MFA pode ser aplicado a mecanismos de acesso compatíveis, como gateways, sem presumir suporte direto em todo serviço SMB.

**Resultado:** estudo documental; não houve enumeração ou tentativa de acesso.
