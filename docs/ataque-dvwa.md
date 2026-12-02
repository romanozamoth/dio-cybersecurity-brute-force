# Autenticação web e DVWA

DVWA (Damn Vulnerable Web Application) é uma aplicação deliberadamente vulnerável para educação em segurança. Seu módulo de força bruta permite estudar deficiências de autenticação em ambiente controlado.

## Cenário teórico

Um formulário recebe credenciais e devolve uma resposta de autenticação. Sem controles adequados, tentativas repetidas podem aumentar a probabilidade de descoberta de uma senha previsível. O comportamento depende da versão e do nível de segurança configurado no DVWA.

## Indicadores defensivos

Volume anormal de requisições de login, falhas repetidas, mudanças de origem e sucessos após falhas podem indicar abuso. Respostas HTTP bem-sucedidas não significam necessariamente autenticação aceita.

## Mitigação

Aplicar limitação de tentativas no servidor, mensagens de erro genéricas, MFA quando possível, HTTPS e armazenamento de senhas com algoritmos apropriados, como Argon2id. Tokens CSRF protegem contra falsificação de requisições, mas não substituem controles contra força bruta.

**Resultado:** análise teórica; nenhuma requisição foi executada.
