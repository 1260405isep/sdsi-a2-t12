# Análise dos 5 achados (VEX)

Fonte: grype-kafka-3.5.2.json (Grype 0.122.1; base de dados de 2026-12-14; EPSS de 2026-12-13)

| # | CVE | Componente | Gravidade (GHSA) | CVSS v4.0 base | EPSS | KEV | Alcançável? | VEX | CVSS v4.0 ambiental | Ordem final |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | CVE-2025-27817 | kafka-clients 3.5.2 | Medium | 6.2 | 0,664 | Não consta (14/12/2026) | a decidir | a decidir | a calcular | |
| 2 | CVE-2023-44981 | zookeeper 3.6.4 | Critical | a construir (só existe v3.1: 9.1) | 0,018 | Não consta (14/12/2026) | a decidir | a decidir | a calcular | |
| 3 | CVE-2025-12183 | lz4-java 1.8.0 | High | 8.8 | 0,007 | Não consta (14/12/2026) | a decidir | a decidir | a calcular | |
| 4 | CVE-2024-56128 | kafka_2.13 3.5.2 | Low | 1.7 | 0,008 | Não consta (14/12/2026) | a decidir | a decidir | a calcular | |
| 5 | CVE-2025-66566 | lz4-java 1.8.0 | High | 8.2 | 0,006 | Não consta (14/12/2026) | a decidir | a decidir | a calcular | |

Nenhum dos achados consta do catálogo KEV da CISA; a priorização assenta por isso no EPSS e na criticidade do ativo na arquitetura.

## Notas por CVE

Fonte das descrições: registos do NVD e do GitHub Advisory incluídos na base de dados do Grype (2026-12-14). A confirmar diretamente no NVD.

### CVE-2025-27817 — kafka-clients 3.5.2
- Condição de exploração: configuração do cliente Kafka (parâmetros SASL/OAUTHBEARER) definida por uma parte não confiável; exemplo dado: Kafka Connect através da API REST.
- Efeito: leitura de ficheiros do disco e pedidos para destinos não previstos (SSRF).
- CVSS v4.0 (GitHub): CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:U (6.2)
- Correção: Kafka 3.9.1
- Fonte: https://github.com/advisories/GHSA-vgq5-3255-v292

### CVE-2023-44981 — zookeeper 3.6.4
- Condição de exploração: ZooKeeper com autenticação SASL entre nós ativada (quorum.auth.enableSasl=true); não está ativa por omissão.
- Efeito: um nó não autorizado pode juntar-se ao cluster e alterar os dados.
- Mitigação alternativa indicada: firewall na comunicação entre nós.
- CVSS v3.1: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N (9.1); vetor v4.0 a construir.
- Correção: ZooKeeper 3.7.2, 3.8.3 ou 3.9.1
- Fonte: https://github.com/advisories/GHSA-7286-pgfv-vxvh

### CVE-2025-12183 — lz4-java 1.8.0
- Condição de exploração: descompressão de dados LZ4 vindos de uma fonte não confiável.
- Efeito: negação de serviço e leitura de memória adjacente.
- CVSS v4.0: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:H/SC:N/SI:N/SA:N (8.8)
- Correção: versão 1.8.1 do fork mantido (yawkat); o projeto original org.lz4 deixou de ser mantido.
- Fonte: https://github.com/advisories/GHSA-vqf4-7m7x-wgfc

### CVE-2024-56128 — kafka_2.13 3.5.2
- Condição de exploração: autenticação SCRAM sem TLS (listeners SASL_PLAINTEXT). Segundo o aviso, instalações com SCRAM sobre TLS não são afetadas.
- Efeito: falha na verificação do nonce na troca SCRAM.
- CVSS v4.0: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:L/VA:N/SC:N/SI:N/SA:N/E:U (1.7)
- Correção: Kafka 3.7.2, 3.8.1 ou 3.9.0
- Fonte: https://github.com/advisories/GHSA-p7c9-8xx8-h74f

### CVE-2025-66566 — lz4-java 1.8.0
- Condição de exploração: uso dos descompressores em Java com reutilização do espaço de saída sem limpeza; as implementações JNI (nativas) não são afetadas.
- Efeito: divulgação de dados de mensagens anteriores.
- CVSS v4.0: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N (8.2)
- Correção: versão 1.10.1 do fork mantido (yawkat); sem correção nas coordenadas originais org.lz4.
- Fonte: https://github.com/advisories/GHSA-cmp6-m4wj-q63q

## Decisões de arquitetura de que depende a análise (Estágio 2)

- O Kafka funciona em modo KRaft ou com ZooKeeper? Se usar ZooKeeper, a autenticação SASL entre nós está ativa?
- Os produtores (gateways) usam compressão LZ4? Com implementação Java ou JNI?
- A autenticação SCRAM, se usada, é sempre feita sobre TLS?
- Existe Kafka Connect ou outra forma de terceiros definirem configurações de clientes Kafka?
