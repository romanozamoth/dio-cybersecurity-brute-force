# Segurança de autenticação: força bruta e password spraying

Projeto documental desenvolvido para o desafio de Cybersegurança da DIO.

## Objetivo

Compreender os riscos de autenticação em FTP, aplicações web e SMB, estudar a ferramenta Medusa e identificar controles de prevenção e detecção.

## Metodologia e escopo

Este trabalho segue a modalidade exclusivamente documental prevista no desafio. O laboratório descrito é uma proposta de arquitetura, não um ambiente implantado. Não foram executados ataques, validados acessos ou coletadas evidências experimentais. Os resultados discutidos são hipóteses fundamentadas nos conceitos estudados.

## Documentação

- [Arquitetura do laboratório](docs/ambiente-laboratorio.md)
- [Ferramenta Medusa](docs/medusa.md)
- [Força bruta em FTP](docs/ataque-ftp.md)
- [Autenticação web e DVWA](docs/ataque-dvwa.md)
- [Password spraying em SMB](docs/password-spraying-smb.md)
- [Medidas de mitigação](docs/medidas-de-mitigacao.md)
- [Exemplos didáticos de wordlists](wordlists/exemplos-didaticos.txt)

## Comparação dos cenários

| Cenário | Risco estudado | Controle prioritário |
| --- | --- | --- |
| FTP | Tentativas repetidas de autenticação e exposição de credenciais em trânsito | Substituição por SFTP e restrição de acesso |
| DVWA | Ausência de controles adequados contra tentativas repetidas | Limitação de tentativas e MFA |
| SMB | Uso de senhas compartilhadas entre contas | Senhas únicas, monitoramento e segmentação |

## Conclusão

A segurança de autenticação depende de controles complementares. Senhas fortes e únicas reduzem a previsibilidade das credenciais, enquanto limitação de tentativas, monitoramento e autenticação multifator, quando suportada, reduzem a exposição. A criptografia protege o transporte, mas não impede por si só tentativas de adivinhação de senhas. A análise também evidencia a importância de ambientes autorizados e isolados para qualquer validação futura.

## Referências para aprofundamento

- [Kali Linux](https://www.kali.org/docs/)
- [Medusa](https://github.com/jmk-foofus/medusa)
- [DVWA](https://github.com/digininja/DVWA)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [MITRE ATT&CK — Brute Force](https://attack.mitre.org/techniques/T1110/)
- [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html)

Material educacional. Qualquer teste futuro deve ocorrer exclusivamente em sistemas próprios ou expressamente autorizados.
