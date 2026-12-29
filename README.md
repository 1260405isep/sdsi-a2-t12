# SDSIMBI 2026/2027 — Assignment 2 — Tema T12

**Rede de hemodiálise com telemetria remota de máquinas de diálise**

Mestrado em Engenharia Biomédica (ISEP) · Sistemas Distribuídos e Segurança Informática

Especificação técnica (cláusulas do Caderno de Encargos) para a aquisição, por concurso público, de uma infraestrutura distribuída de telemetria e monitorização de hemodiálise entre a ULS Porto Atlântico (Porto) e duas clínicas convencionadas (Coimbra e Faro). Todas as entidades, locais, valores e incidentes são **fictícios**.

## Grupo

| Elemento | Nome | N.º |
|---|---|---|
| E1 | Joana Ribeiro | 1260405 |
| E2 | Juliana Rocha | 1260406 |
| E3 | Letícia Alves | 1260407 |

A divisão de domínios e de papéis está em [CONTRIBUTIONS.md](CONTRIBUTIONS.md).

## Cartas, números de dimensionamento e componente

S = 1 260 405 + 1 260 406 + 1 260 407 = **3 781 218**

| Item | Resultado |
|---|---|
| Carta A | **A1**: concurso público com publicação no JOUE; preço base 1,8 M€; 36 meses (implementação e operação) |
| Carta B | **B1**: cerca de 40 % dos equipamentos legados sem TLS e com SO sem suporte (adaptada às máquinas de diálise) |
| Carta C | **C2**: falha regional de energia e telecomunicações de 72 h (região de Faro) |
| Carta D | **D1**: intercâmbio transfronteiriço na UE (MyHealth@EU, diálise de férias) |
| P | 210 000 (reinterpretado como sessões de hemodiálise por ano) |
| U | 300 utilizadores em simultâneo |
| D | 25 TB por ano |
| C | 9 — Apache Kafka, série 3.5.x |

## Estrutura do repositório

| Pasta | Conteúdo |
|---|---|
| `relatorio/` | Secções do relatório por autora (estágios 1 a 7) |
| `anexos/` | Catálogo de requisitos e matriz de rastreabilidade (`Catalogo_Requisitos_T12.xlsx`), diagramas (`diagramas/`) e folhas CVSS v4.0 (`cvss/`) |
| `practical/` | Componente prática: SBOM do Apache Kafka 3.5.x, resultados do *scan* de vulnerabilidades e declarações VEX |
| `ai-log/` | Conversas com ferramentas de IA generativa usadas no trabalho |

## Entrega

Prazo final: 29 de dezembro de 2026, 23:59 (Moodle).
