# Medidas de mitigação

| Controle | Finalidade | Critério de avaliação futura |
| --- | --- | --- |
| Senhas fortes e únicas | Reduzir previsibilidade e reutilização | Política e bloqueio de senhas comprometidas |
| Limitação de tentativas | Reduzir abuso automatizado | Resposta controlada a falhas repetidas |
| MFA | Reduzir dependência exclusiva da senha | Exigência de fator adicional onde suportado |
| Segmentação | Restringir exposição dos serviços | Acesso apenas por origens autorizadas |
| Logs e alertas | Detectar padrões suspeitos | Correlação de falhas por conta, origem e serviço |
| Privilégio mínimo | Limitar impacto de acessos indevidos | Permissões compatíveis com a função |

Bloqueios rígidos podem causar indisponibilidade para usuários legítimos. Limites progressivos e controles baseados em risco devem considerar esse efeito.

## Exemplo de lógica defensiva (pseudocódigo)

```text
para cada evento de autenticacao:
    se evento indica falha:
        atualizar indicadores por conta, origem e servico
        se indicadores excedem limites definidos pela politica:
            gerar alerta para analise
```

A lógica é ilustrativa e não foi implementada. Limites reais devem ser calibrados conforme o ambiente, a frequência de uso e o risco.

## Resposta a incidentes

Investigar alertas, preservar registros, revisar acessos suspeitos, revogar sessões comprometidas quando aplicável e redefinir credenciais afetadas. Avaliar a causa e ajustar controles para reduzir recorrência.
