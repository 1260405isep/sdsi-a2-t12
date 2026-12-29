# Contribuições

## Mapa de domínios (submetido no Moodle a 7 de dezembro de 2026)

Distribuição 4 + 3 + 3: cada domínio tem um só dono e cada elemento tem pelo menos um domínio do bloco A e um do bloco B.

| Elemento | Domínios | Bloco A | Bloco B | Requisitos mínimos |
|---|---|---|---|---|
| **E1 — Joana Ribeiro** (1260405) | Segurança aplicacional · *Logging*, monitorização e IDS · Cloud e IoT | 2 | 1 | 4 + 4 + 3 = 11 |
| **E2 — Juliana Rocha** (1260406) | Criptografia aplicada e gestão de chaves · Tecnologias de proteção da privacidade · Resiliência, DR e gestão de segurança · Regulatório e cadeia de fornecimento | 2 | 2 | 5 + 1 + 4 + 3 = 13 |
| **E3 — Letícia Alves** (1260407) | Comunicações seguras · Controlo de acesso e autenticação · Propriedades de sistemas distribuídos | 2 | 1 | 4 + 4 + 4 = 12 |
| **Total** | | | | **36** |

No catálogo final (`anexos/Catalogo_Requisitos_T12.xlsx`) ficaram **39 requisitos, 12 eliminatórios**: Joana 11, Juliana 14 e Letícia 14 (inclui o REQ-DST-06, acrescentado a 26/12/2026).

## Papéis de cada elemento

| | E1 — Joana Ribeiro | E2 — Juliana Rocha | E3 — Letícia Alves |
|---|---|---|---|
| Papéis específicos | Telemetria das máquinas (Kafka), carta B1 (equipamentos legados), critérios de adjudicação | Carta C2 (falha de 72 h em Faro), cláusulas do contrato (SLAs, notificação de incidentes, plano de saída), proteção de dados (RGPD e AIPD) | Arquitetura e DFDs, carta D1 (MyHealth@EU), integração entre a ULS e as clínicas (FHIR e identidades federadas) |
| Estágios que lidera | 7 e componente prática (SBOM do Kafka) | 5 e 6 | 2 e 3 (consolidação) |
| Riscos CVSS v4.0 | 4 riscos e árvore B1 | 3 riscos (R-08, R-09, R-10) e árvore C2 | 3 riscos (R-01, R-02, R-03) e consolidação |
| Revê o trabalho de | E2 | E3 | E1 |

O Estágio 1 (estudo preliminar), o relatório final e as conclusões são escritos em conjunto. Cada elemento escreve individualmente a sua ficha de defesa.

## Registo de contribuições

| Elemento | Contribuição |
|---|---|
| Todas | Mapa de domínios submetido no Moodle |
| Todas | Estágio 1: estudo preliminar e registo de pressupostos (`relatorio/juliana/01-estudo-preliminar-3.md`) |
| Letícia Alves | Estágio 2: arquitetura de referência, DFD de nível 0 e 1, modelos de consistência e replicação |
| Joana Ribeiro | SBOM do Kafka 3.5.2 (Syft 1.57.2) e *scan* (Grype 0.122.1); decisão de compressão Zstd (fluxo F05) |
| Letícia Alves | Decisão: sem Kafka Connect; terceiros trocam dados só pela plataforma FHIR (S4) |
| Joana Ribeiro | Análise VEX dos 5 achados e CVSS v4.0 ambiental (`practical/analise-vex.md`, `practical/vex/`) |
| Letícia Alves | Estágio 3: STRIDE (69 ameaças), consolidação dos 10 riscos e matrizes |
| Joana Ribeiro | Riscos R-04 a R-07 com CVSS v4.0 e árvore de ataque da carta B1 |
| Juliana Rocha | Riscos R-08 a R-10 com CVSS v4.0 e árvore de falhas da carta C2 |
| Letícia Alves | Riscos R-01 a R-03 com CVSS v4.0 |
| Todas | Estágio 4: catálogo de requisitos e matriz de rastreabilidade, cada uma nos seus domínios |
| Juliana Rocha | Estágio 5: plano de aceitação e verificação (pentest, exercícios EX-C2 e EX-DR) |
| Joana Ribeiro | Estágio 5: testes de registos LG-01 a LG-09 |
| Letícia Alves | Estágio 5: testes de *failover* FO-01 a FO-09 e de interoperabilidade IO-01 a IO-08 |
| Juliana Rocha | Estágio 6: cláusulas de execução do contrato (Cláusulas 1 a 6) |
| Joana Ribeiro | Estágio 7: critérios de adjudicação e preço base |
| Joana Ribeiro | Revisão de coerência do repositório e da redação do prazo de notificação (R-09) |
| Letícia Alves | REQ-DST-06 e teste FO-10; versões finais da arquitetura, riscos e requisitos |
| Juliana Rocha | FO-10 no plano de aceitação; catálogo final (39 requisitos); árvore C2 em PNG |
| Todas | Relatório final, conclusões e fichas de defesa individuais (anexo do relatório) |
