# Arquitetura proposta do laboratório

O VirtualBox hospedaria duas máquinas virtuais: Kali Linux, destinado à auditoria, e Metasploitable 2, destinado ao estudo de serviços intencionalmente vulneráveis, incluindo FTP, SMB e DVWA.

```mermaid
flowchart LR
    K[Kali Linux] --- R[Rede host-only]
    R --- M[Metasploitable 2]
    R --- H[Host]
```

A rede host-only permite comunicação entre as VMs e o host. Diferentemente da rede interna do VirtualBox, ela também inclui o host. Não deve ser confundida com o modo bridge, que pode expor os serviços vulneráveis à rede física.

## Requisitos de segurança

- Não expor a VM vulnerável à internet ou à rede de produção.
- Evitar encaminhamento de portas e adaptadores bridge.
- Usar contas fictícias e snapshots para restauração.
- Verificar a ausência de rotas externas e limitar a comunicação com o host.

## Critérios de validação futura

Confirmar isolamento, conectividade entre as VMs e disponibilidade dos serviços previstos. Registrar versões, topologia e limitações observadas. Nenhum desses critérios foi testado neste projeto.
