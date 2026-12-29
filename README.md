# Purple Team Lab

> Hands-on security lab: attack simulation, threat detection with Wazuh, and infrastructure monitoring with Zabbix/Grafana on Oracle.

Laboratório pessoal onde simulo ataques em máquinas próprias, verifico o que foi registrado, crio a detecção e documento a correção.

**Ataque → log gerado → detecção → correção**

## Arquitetura

```mermaid
flowchart LR
    A[Máquina atacante] -->|simulação| B[Alvo Linux]
    B -->|logs| W[Wazuh]
    B -->|métricas| Z[Zabbix]
    W --> G[Grafana]
    Z --> G
```

## Cenários

| # | Cenário | MITRE ATT&CK | Status |
|---|---|---|---|
| 01 | Brute force de SSH | [T1110](https://attack.mitre.org/techniques/T1110/) | Planejado |

## Estrutura

| Pasta | Conteúdo |
|---|---|
| [`infrastructure/`](infrastructure/) | Máquinas, rede e ambiente Oracle |
| [`monitoring/`](monitoring/) | Zabbix, Grafana e Wazuh |
| [`attacks/`](attacks/) | Passo a passo das simulações |
| [`detections/`](detections/) | Regras de detecção |
| [`reports/`](reports/) | Resultado de cada cenário |

## Aviso

Conteúdo educacional. Todas as simulações são feitas em ambiente próprio e isolado. Não execute contra sistemas sem autorização.
