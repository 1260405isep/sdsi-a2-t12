# Análise dos 5 achados (VEX)

Fonte: grype-kafka-3.5.2.json (Grype 0.122.1; base de dados de 2026-12-14; EPSS de 2026-12-13)

| # | CVE | Componente | Gravidade (GHSA) | CVSS v4.0 base | EPSS | KEV | Alcançável? | VEX | CVSS v4.0 ambiental | Ordem final |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | CVE-2025-27817 | kafka-clients 3.5.2 | Medium | 6.2 | 0,664 | Não consta (14/12/2026) | Só por administrador do fornecedor (sem Kafka Connect) | not_affected | 4.3 | 3.º |
| 2 | CVE-2023-44981 | zookeeper 3.6.4 | Critical | 9.1 (construído a partir do v3.1) | 0,018 | Não consta (14/12/2026) | Não (modo KRaft, sem ZooKeeper) | not_affected | 0.0 | 4.º |
| 3 | CVE-2025-12183 | lz4-java 1.8.0 | High | 8.8 | 0,007 | Não consta (14/12/2026) | Sim, a partir de um nó de borda comprometido | affected | 3.9 | 1.º |
| 4 | CVE-2024-56128 | kafka_2.13 3.5.2 | Low | 1.7 | 0,008 | Não consta (14/12/2026) | Não (SCRAM não usado; mTLS) | not_affected | 0.0 | 5.º |
| 5 | CVE-2025-66566 | lz4-java 1.8.0 | High | 8.2 | 0,006 | Não consta (14/12/2026) | Sim, se a plataforma usar a implementação Java (posição conservadora) | affected | 2.1 | 2.º |

Nenhum dos achados consta do catálogo KEV da CISA; a priorização assenta por isso no estado VEX, no CVSS v4.0 ambiental, no EPSS e na criticidade do ativo na arquitetura.
## CVSS v4.0 ambiental e ordenação

Pontuações calculadas na calculadora oficial FIRST (first.org/cvss/calculator/4.0), 17/12/2026.

| CVE | Vetor ambiental | Pontuação | Razão das métricas ambientais |
|---|---|---|---|
| CVE-2025-12183 | CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:H/SC:N/SI:N/SA:N/E:U/CR:H/IR:M/AR:H/MAT:P/MPR:L/MSA:H | 3.9 | MAT:P e MPR:L: o atacante precisa de um nó de borda comprometido com certificado mTLS válido. MSA:H: a indisponibilidade do broker afeta a central e a IA. E:U: não consta do KEV e não se conhece exploit público |
| CVE-2025-66566 | CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:U/CR:H/IR:L/AR:M/MPR:L | 2.1 | MPR:L: exige um produtor autenticado. CR:H: a fuga de memória expõe telemetria de doentes. E:U: não consta do KEV |
| CVE-2025-27817 | CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:U/CR:H/IR:H/AR:M/MAT:P/MPR:H | 4.3 | MPR:H e MAT:P: sem Kafka Connect, só um administrador do fornecedor consegue definir a configuração dos clientes. Este caminho não está ao alcance de um atacante externo (daí not_affected) e é tratado pelo REQ-ACC-04 e pelo REQ-LOG-04 |
| CVE-2024-56128 | CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:L/VA:N/SC:N/SI:N/SA:N/E:U/MVC:N/MVI:N/MVA:N | 0.0 | MVC/MVI/MVA:N: o SCRAM não é usado; a autenticação é por TLS 1.3 mútuo (REQ-COM-01, REQ-COM-03) |
| CVE-2023-44981 | CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:U/MVC:N/MVI:N/MVA:N | 0.0 | MVC/MVI/MVA:N: o ZooKeeper não é executado (modo KRaft, secção 2.9, REQ-DST-03). Vetor base v4.0 construído a partir do v3.1 (9.1), com AT:P porque a autenticação SASL entre nós não está ativa por omissão; CVSS-B v4.0 = 9.1 |

**Regra de ordenação:** (1) estado VEX: os achados alcançáveis por um atacante vêm primeiro; (2) CVSS v4.0 ambiental; (3) EPSS e criticidade do ativo como desempate. O KEV não altera a ordem, porque nenhum achado consta do catálogo.

**Ordem final:** 1.º CVE-2025-12183 · 2.º CVE-2025-66566 · 3.º CVE-2025-27817 · 4.º CVE-2023-44981 · 5.º CVE-2024-56128.

**Comparação com a ordem só por CVSS base** (CVE-2023-44981 9.1 > CVE-2025-12183 8.8 > CVE-2025-66566 8.2 > CVE-2025-27817 6.2 > CVE-2024-56128 1.7): a ordem final é muito diferente. A única vulnerabilidade crítica (CVE-2023-44981) desce do 1.º para o 4.º lugar porque o ZooKeeper não é executado na arquitetura, e as duas vulnerabilidades da lz4-java passam para o topo porque são alcançáveis a partir de um nó de borda comprometido, apesar de terem pontuação ambiental baixa. A CVE-2025-27817 tem o EPSS mais alto (66,4 %), mas fica em 3.º porque, sem Kafka Connect, nenhum atacante externo controla a configuração dos clientes. Se o Kafka Connect vier a ser ativado, esta avaliação tem de ser refeita.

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
## Decisões

### Decisões de arquitetura que afetam a análise (Estágio 2)

| Decisão | Fonte na especificação | Estado |
|---|---|---|
| Kafka em modo KRaft com 3 controladores, sem ZooKeeper | Secção 2.9; REQ-DST-03 | Escrito (falta explicitar "sem ZooKeeper" na 2.9 ou no PR-07) |
| Telemetria: gateway → MQTT 5 → nó de borda → Kafka; os gateways não ligam diretamente ao Kafka | Secção 2.2 (S1, S2); fluxos F04 e F05 | Escrito |
| Autenticação no Kafka por TLS 1.3 mútuo (mTLS), sem SCRAM | REQ-COM-01 (F05); REQ-COM-03 | Escrito para o F05; falta incluir os fluxos internos do Kafka (Kafka → central, Kafka → arquivo, comunicação entre brokers e controladores) |
| Sem Kafka Connect; terceiros trocam dados apenas pela plataforma FHIR (S4) | Mensagem da Letícia Alves (14/12/2026) | Por escrever na especificação (proposta: requisito de desativação de componentes não usados) |

### Decisão de compressão (fluxo F05) — Joana Ribeiro, 14/12/2026

**Decisão (Estágio 2):** a telemetria enviada pelos nós de borda para o Kafka é comprimida com Zstd (ou algoritmo equivalente cuja biblioteca seja mantida e não tenha vulnerabilidades conhecidas por corrigir).

**Justificação (com base no Estágio 1 e em critérios de desenho):**
1. Orçamento de dados: pelo PR-06, a telemetria ocupa quase todo o crescimento anual de D = 25 TB; sem compressão, não há margem para os restantes dados.
2. Critério de manutenção: a biblioteca de compressão escolhida deve ser mantida ativamente e não ter vulnerabilidades conhecidas por corrigir.
3. O fator de compressão real e o custo de processamento devem ser medidos com amostras de telemetria durante a implementação.

**Confirmação pela análise SBOM (componente prática):**
- O scan do Kafka 3.5.2 confirma o critério 2: zstd-jni 1.5.5-1 sem correspondências; lz4-java 1.8.0 com 8 (projeto original sem manutenção); snappy-java 1.1.10.5 com 3.
- A análise mostra também que a decisão não basta: o broker aceita e descomprime lotes LZ4 enviados por qualquer produtor autenticado (ver Verificações V1 e V2), pelo que a lz4-java continua alcançável e tem de ser corrigida por via contratual (Estágio 6).

## Verificações (fontes consultadas em 14/12/2026)

### V1. O broker descomprime os lotes recebidos?
Sim. O broker descomprime os lotes comprimidos para validar cada registo antes de os gravar (por exemplo, verificar que os offsets são crescentes). A validação é feita pela classe LogValidator.
- Fonte: Apache Kafka, KAFKA-15418 "Update statement on decompression location", https://issues.apache.org/jira/browse/KAFKA-15418
- Fonte: Apache Kafka, KAFKA-14629 "Performance improvement for Zstd compressed workload", https://issues.apache.org/jira/browse/KAFKA-14629

### V2. O broker pode recusar um algoritmo de compressão?
Não foi encontrada essa opção. A configuração de tópico compression.type aceita uncompressed, zstd, lz4, snappy, gzip ou producer (manter o algoritmo do produtor). Nenhum valor recusa um algoritmo. Se o tópico usar um algoritmo diferente do produtor, o broker descomprime o lote por completo e volta a comprimi-lo.
- Fonte: Documentação Apache Kafka 3.5, Topic-Level Configs, https://kafka.apache.org/35/configuration/topic-level-configs/
- Fonte: KAFKA-15418 (ver V1)

Conclusão: um produtor autenticado (nó de borda) pode enviar um lote LZ4, e o broker executa o código da lz4-java para o validar, mesmo que a configuração normal use Zstd.

### V3. O Kafka 3.5.2 usa a implementação Java ou JNI do LZ4?
A classe KafkaLZ4BlockInputStream (Kafka 3.5.2) cria o descompressor com LZ4Factory.fastestInstance().safeDecompressor(). O fastestInstance() usa a implementação nativa (JNI) se esta carregar na plataforma e a implementação Java caso contrário. A classe reutiliza o mesmo espaço de descompressão entre blocos e não o limpa explicitamente.
- Fonte: Apache Kafka 3.5.2, KafkaLZ4BlockInputStream.java, https://github.com/apache/kafka/blob/3.5.2/clients/src/main/java/org/apache/kafka/common/compress/KafkaLZ4BlockInputStream.java

Conclusão: a condição da CVE-2025-66566 (reutilização do espaço de saída sem limpeza) verifica-se no Kafka. A exploração depende de a plataforma usar a implementação Java. Como a especificação não fixa a plataforma do concorrente, assume-se o caso mais desfavorável.

### Consequência para o estado VEX

| CVE | Estado VEX | Justificação |
|---|---|---|
| CVE-2025-12183 (lz4-java) | affected | Código alcançável por um produtor autenticado (V1, V2); exige comprometer um nó de borda com certificado válido |
| CVE-2025-66566 (lz4-java) | affected (posição conservadora) | Condição verificada no código (V3); a implementação usada depende da plataforma, não fixada pela especificação |
| CVE-2025-27817 (kafka-clients) | not_affected — vulnerable_code_cannot_be_controlled_by_adversary | Sem Kafka Connect; configuração dos clientes controlada só pelo fornecedor (pendente de ficar escrito) |
| CVE-2024-56128 (kafka_2.13) | not_affected — vulnerable_code_not_in_execute_path | SCRAM não é usado; TLS 1.3 mútuo obrigatório (pendente da inclusão dos fluxos internos do Kafka no REQ-COM-01) |
| CVE-2023-44981 (zookeeper) | not_affected — vulnerable_code_not_in_execute_path | Kafka em modo KRaft, sem ZooKeeper (secção 2.9, REQ-DST-03) |

Ação contratual derivada (Estágio 6, Cláusula 6, n.º 5): o fornecedor deve substituir a lz4-java 1.8.0 por versão corrigida (fork mantido) ou atualizar o Kafka para versão que a inclua; a escolha do Zstd não dispensa esta correção.
