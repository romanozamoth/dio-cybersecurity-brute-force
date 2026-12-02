# Força bruta em FTP

FTP é um protocolo de transferência de arquivos. Na modalidade tradicional, não oferece criptografia para credenciais ou conteúdo em trânsito. Um serviço que aceita senhas previsíveis e não limita tentativas pode permitir acesso indevido.

## Cenário teórico

Uma conta fictícia recebe tentativas repetidas de autenticação. A hipótese é que controles insuficientes permitiriam um volume elevado de falhas sem intervenção. Uma autenticação aceita, caso ocorresse, precisaria ser confirmada por registros autorizados, sem acessar dados desnecessários.

## Indicadores defensivos

Falhas repetidas para uma conta, aumento anormal de conexões e autenticação bem-sucedida após uma sequência de falhas merecem investigação. Esses sinais não provam, isoladamente, atividade maliciosa.

## Mitigação

Preferir SFTP, restringir origens autorizadas, desativar contas desnecessárias e aplicar limitação de tentativas e monitoramento. SFTP protege o transporte, mas ainda exige controles de autenticação.

**Resultado:** hipótese documental; nenhum acesso foi validado.
