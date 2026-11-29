# Projeto TAR — Rede Multi-ISP (Tier 1 / 2 / 3) em GNS3

Projeto da unidade curricular **Tópicos Avançados de Redes** (Engenharia Informática, 3.º ano, 2025/26).

**Autor:** Martim Ribeiro — 2231018

Planeamento, desenho, configuração e documentação de uma rede com vários ISPs interligados em níveis hierárquicos (Tier 1, Tier 2 e Tier 3), com serviços MPLS VPN L3 para um cliente empresarial com Sede e Filiais.

📄 **Enunciado:** [TAR - Projeto - Enunciado_pt_2526.pdf](<TAR - Projeto - Enunciado_pt_2526 (1) (1).pdf>)

![Cenário](<Documento de suporte/Cenário_TAR.png>)

## Estrutura do repositório

| Pasta / ficheiro | Conteúdo |
|---|---|
| `TAR - Projeto - Enunciado_pt_2526 (1) (1).pdf` | Enunciado do projeto |
| `Configurações.txt` | Resumo das tecnologias implementadas por AS/área |
| `Documento de suporte/` | Diagrama (`Cenário_TAR.png`), plano de endereçamento (`Endereçamento.xlsx`), prints de validação (`Prints.pdf`) |
| `Projeto GN3/GNS3_TAR/` | Projeto GNS3 (`projetoTAR.gns3`) com as configurações de todos os routers (Dynamips) |
| `routersTARPROJ/` | Configurações exportadas por AS (AS6002, AS6003, AS6004) e de routers individuais |

## Requisitos do enunciado (resumo)

- Endereçamento IPv4 `10.<XX>.<Tier><N++>.0/24` e IPv6 `2001:XXXX:<AS>::/48`, com link-local manual em todas as interfaces IPv6.
- **IGP:** OSPF multi-área no Tier 1 (backbone, áreas standard e especiais), redistribuição controlada e sumarização.
- **BGP:** iBGP escalável (confederações / route-reflectors), eBGP Multihop, LOCAL_PREFERENCE, MED, WEIGHT e redundância Tier 1 ↔ Tier 2.
- **Segurança BGP:** pelo menos dois mecanismos (MD5, TTL-Security, max-prefix, filtros, …).
- **MPLS:** LDP no core e VPN L3 intra-AS e inter-AS (Option A, VRF-to-VRF).
- **Cliente empresarial:** só IPv4, sites via VPN L3, protocolos PE-CE distintos na Sede e Filial, Internet só pela Sede, QoS.
- **QoS:** classificação, marcação, gestão de congestão e integração com MPLS.

## Implementação

### Tier 1 — AS20

| Área OSPF | Tipo | Routers |
|---|---|---|
| 0 | Backbone | R28, R29, R30, R31 |
| 65010 | Stub | R34 |
| 65020 | Standard | R26, R27 |
| 65030 | Totally Stubby | R32, R33, R35 |
| 65040 | Standard | R23 |
| 65050 | NSSA | R36 |

- OSPFv2, OSPFv3, MPLS LDP e BGP em todas as áreas; a NSSA usa OSPFv3 Address-Families.
- QoS nas áreas 65010 (Stub), 65030 (Totally Stubby) e 65050 (NSSA).
- **R27** (ligação ao AS220): segurança BGP com password MD5 e TTL-Security.
- **R26** (ligação ao AS221) e **R23** (ligação ao AS222): engenharia de tráfego com eBGP Multihop.

### Tier 2 e Tier 3

| AS | IGP / serviços | Políticas BGP | Segurança BGP |
|---|---|---|---|
| AS6001 | OSPFv2, OSPFv3, MPLS, VPN L3 | Local Preference (R1) | — |
| AS6002 | OSPFv3-AF, VPN L3 | MED | — |
| AS6003 | RIP, RIPng, QoS | Weight (R11) | R11: MD5, TTL-Security, max-prefix |
| AS6004 | OSPFv2, OSPFv3, QoS | — | R16: MD5, TTL-Security, max-prefix |

## Como abrir

1. Instalar o [GNS3](https://www.gns3.com/) com Dynamips.
2. Importar as imagens IOS Cisco c7200 / c3725 (não incluídas no repositório por questões de licença).
3. Abrir `Projeto GN3/GNS3_TAR/GNS3_TAR/projetoTAR.gns3`.
