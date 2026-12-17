# 5. Plano de Aceitação e Verificação — testes de *failover* e de interoperabilidade

> Esta parte do Estágio 5 cobre os pontos **(ii) testes de *failover*** de cada componente replicado ou baseado em consenso e **(v) conformidade de interoperabilidade** do enunciado, e a cobertura dos requisitos COM, ACC e DST. Junta-se ao plano completo do Estágio 5 (teste de intrusão, exercício C2, integridade dos registos).

## 5.A Regras comuns a todos os testes

1. **Segurança do doente primeiro.** Nenhum teste desliga, reinicia ou altera uma máquina de diálise ou o tratamento de água com um doente ligado. Os testes que mexem na rede das unidades são feitos **fora do horário de tratamento** (domingo ou noite, sem sessões a decorrer) ou num **ambiente de pré-produção** igual ao de produção. As máquinas legadas da carta B1 (fluxo F02) ficam **excluídas** dos testes ativos; só se observa o gateway S1.
2. **Duas fases.** Os testes marcados **AP** são feitos antes da **aceitação provisória**; os marcados **AD** repetem-se durante o período de garantia, antes da **aceitação definitiva**, com o sistema em carga real.
3. **Evidência obrigatória.** Cada teste produz um relatório com data, versão do software, registos do sistema (exportados do SIEM) e o resultado de cada critério. O teste só passa se **todos** os critérios passarem.
4. **Quem faz.** O fornecedor executa; a ULS (equipa de sistemas e responsável de segurança) assiste e assina. Um teste falhado repete-se depois da correção, com novo relatório.
5. **Carga de referência.** Quando um teste pede carga, usa-se a telemetria simulada de **≈ 250 máquinas** (PR-04) a ≈ 8 KB/s cada (PR-06) e **300 utilizadores** em simultâneo (número U).

## 5.B Testes de *failover* (ponto ii)

Um teste por cada componente replicado ou baseado em consenso da secção 2.9.

### TA-FO-01 — Controladores do Kafka (quórum KRaft)

| Campo | Conteúdo |
|---|---|
| **Verifica** | REQ-DST-03; secção 2.9 |
| **Procedimento** | Com a carga de referência, desligar à força (sem aviso) o controlador **líder** do quórum de 3. Esperar 10 min e voltar a ligá-lo. Repetir com um controlador seguidor. |
| **Passa se** | Novo líder eleito em **≤ 30 s**; **0 mensagens confirmadas** (acks=all) perdidas, verificado por contagem de números de sequência no produtor e no consumidor; o controlador que volta junta-se ao quórum sem intervenção manual. |
| **Falha também se** | Os produtores ficam bloqueados mais de 30 s ou é preciso reiniciar algum serviço à mão. |
| **Fase** | AP e AD |

### TA-FO-02 — *Brokers* do Kafka (replicação das partições)

| Campo | Conteúdo |
|---|---|
| **Verifica** | REQ-DST-03 (fator 3, min. 2 réplicas sincronizadas) |
| **Procedimento** | Com a carga de referência, desligar à força o *broker* que é líder do maior número de partições. Depois, com esse ainda em baixo, desligar um segundo *broker*. |
| **Passa se** | Com 1 *broker* em baixo: serviço continua, novos líderes em **≤ 30 s**, 0 mensagens confirmadas perdidas. Com 2 em baixo: os produtores **recusam** escritas (não confirmam mensagens que só ficaram numa réplica) e geram alarme; ao voltar um *broker*, o serviço retoma sozinho e as mensagens em espera nos nós de borda são entregues sem perda. |
| **Fase** | AP e AD |

### TA-FO-03 — Plataforma de integração FHIR (S4, ativo-passivo)

| Campo | Conteúdo |
|---|---|
| **Verifica** | Secção 2.9 (comutação ≤ 5 min, RPO ≤ 15 min); REQ-RES-02 (Juliana) |
| **Procedimento** | Durante o envio contínuo de prescrições e resultados de teste (1 mensagem/s), desligar o *host* ativo. |
| **Passa se** | O *host* passivo assume em **≤ 5 min**; perda de dados **≤ 15 min** (idealmente 0, confirmada por reenvio a partir das filas); as mensagens HL7 v2 que chegaram durante a comutação são reenviadas pelo HIS e todas recebem confirmação (ACK). |
| **Fase** | AP |

### TA-FO-04 — Prescrições: mestre único e réplicas só de leitura

| Campo | Conteúdo |
|---|---|
| **Verifica** | REQ-DST-01 (eliminatório); secção 2.8 (um só escritor) |
| **Procedimento** | (1) Cortar a ligação de uma unidade ao Porto durante 6 h. (2) No Porto, alterar 10 prescrições de doentes dessa unidade. (3) Na unidade, tentar criar ou alterar uma prescrição. (4) Reenviar 50 prescrições já aplicadas e 50 versões antigas. (5) Repor a ligação. |
| **Passa se** | Na unidade isolada **não é possível** criar ou alterar prescrições (só ler, com a versão e a hora da última sincronização visíveis); 100 % das 100 mensagens antigas ou repetidas são **rejeitadas e registadas**; após repor a ligação, as 10 versões novas chegam em **≤ 5 min** e ficam assinaladas para revisão clínica. |
| **Fase** | AP e AD |

### TA-FO-05 — Registos de sessão (réplicas multi-mestre com CRDT)

| Campo | Conteúdo |
|---|---|
| **Verifica** | REQ-DST-02 |
| **Procedimento** | Cortar Faro do Porto durante 72 h (pré-produção, com o volume de um dia normal de Faro, ≈ 270 sessões). Criar eventos nas duas réplicas, incluindo correções concorrentes ao mesmo registo. Repor a ligação. |
| **Passa se** | Réplicas idênticas em **≤ 15 min**; **0 eventos clínicos perdidos** (contagem antes e depois); relatório de reconciliação com todas as correções concorrentes. |
| **Fase** | AP |

### TA-FO-06 — Nó de borda: deteção da falha e modo isolado

| Campo | Conteúdo |
|---|---|
| **Verifica** | REQ-DST-04; REQ-RES-01 (Juliana) |
| **Procedimento** | (1) Corte total da ligação de uma unidade. (2) Noutra ocasião, ligação degradada durante 1 h (latência 2 s, perda 5 %, emulada). (3) Ligações intermitentes: 10 cortes de 20 s em 30 min. |
| **Passa se** | (1) Modo isolado em **≤ 60 s**, evento de segurança gerado, telemetria guardada localmente e entregue sem perda nem duplicados após a reconexão. (2) **0** entradas em modo isolado. (3) Nenhuma perda de telemetria e nenhum alarme repetido mais do que uma vez por corte. |
| **Fase** | AP e AD |

### TA-FO-07 — Fornecedor de identidade (S8) e cache local de credenciais

| Campo | Conteúdo |
|---|---|
| **Verifica** | REQ-ACC-01 (eliminatório); secção 2.9 (cache ≤ 72 h) |
| **Procedimento** | (1) Desligar um nó do cluster do IdP no Porto. (2) Isolar uma unidade e autenticar 10 profissionais com MFA a partir da cache local. (3) Revogar um utilizador no Porto durante o isolamento e repor a ligação. |
| **Passa se** | (1) Autenticação continua sem interrupção percetível (≤ 30 s). (2) 100 % dos 10 entram com MFA; ninguém entra só com palavra-passe. (3) O utilizador revogado deixa de entrar em **≤ 5 min** após a reconexão, e os acessos que fez durante o isolamento aparecem no SIEM para revisão. |
| **Fase** | AP |

### TA-FO-08 — SIEM e registos de auditoria (sem perda durante a falha)

| Campo | Conteúdo |
|---|---|
| **Verifica** | Secção 2.9 (SIEM separado das aplicações); requisitos LOG da Joana |
| **Procedimento** | Desligar o recetor principal do SIEM durante 1 h com geração contínua de eventos em todos os locais. |
| **Passa se** | Os eventos ficam em fila nas fontes e chegam todos depois (**0 perdidos**, contagem por fonte); a cadeia de *hash* dos registos continua válida. |
| **Fase** | AP |

## 5.C Testes de interoperabilidade (ponto v)

Feitos em estilo *Connectathon* IHE: o sistema do fornecedor troca mensagens reais com simuladores dos parceiros (HIS, laboratório, clínicas, Ponto de Contacto Nacional), usando ferramentas públicas de validação (por exemplo, o validador oficial HL7 FHIR e a plataforma IHE Gazelle, ou equivalentes).

| ID | O que se verifica | Como | Passa se |
|---|---|---|---|
| **TA-IO-01** | Recursos HL7 FHIR R4 (prescrição, registo de sessão, resultados) | Validador oficial HL7 FHIR sobre uma amostra de 500 recursos de cada tipo, com os perfis definidos no projeto | **0 erros** de validação; avisos documentados e aceites pela ULS |
| **TA-IO-02** | HL7 v2 com o HIS (fluxos F08, F10b) | 200 mensagens de cada tipo trocadas com o simulador do HIS, por MLLP sobre TLS | 100 % aceites com ACK; 0 mensagens em claro (liga a REQ-COM-01) |
| **TA-IO-03** | Codificação semântica (LOINC, SNOMED CT) | Amostra de 500 resultados de laboratório e 200 eventos clínicos | 100 % com códigos válidos na versão em vigor das terminologias |
| **TA-IO-04** | Autorização SMART on FHIR / OAuth 2.x | Testes de conformidade dos *scopes* e do pedido de *token*; 200 pedidos cruzados entre entidades | *Scopes* aplicados como especificado; 100 % dos pedidos cruzados recusados (TA-ACC-02) |
| **TA-IO-05** | Mensagens de auditoria IHE ATNA | Eventos de acesso a dados clínicos gerados por todos os subsistemas | 100 % no formato do perfil ATNA, enviados por syslog sobre TLS e recebidos no SIEM |
| **TA-IO-06** | Telemetria das máquinas (IEEE 11073 SDC e interfaces do fabricante) → MQTT 5 | Um modelo de cada máquina e de cada controlador de água, em banco de ensaio | 100 % dos parâmetros mapeados para o formato comum, com unidades e carimbo temporal corretos |
| **TA-IO-07** | Troca transfronteiriça MyHealth@EU (carta D1) | Testes de conformidade definidos pelo Ponto de Contacto Nacional **[A CONFIRMAR o procedimento com a SPMS]** | Aprovação antes da entrada em produção; 100 % dos pedidos registados com assinatura (TA-COM-04) e recusados sem consentimento (REQ-REG-04) |

## 5.D Cobertura dos requisitos de Comunicações seguras, Controlo de acesso e Sistemas distribuídos

Todos os eliminatórios têm pelo menos um teste (regra do enunciado).

| Requisito | Tipo | Teste(s) |
|---|---|---|
| REQ-COM-01 | **Eliminatório** | TA-COM-01; TA-IO-02 |
| REQ-COM-02 | Avaliado | TA-COM-02 |
| REQ-COM-03 | Avaliado | TA-COM-03 |
| REQ-COM-04 | Avaliado | TA-COM-04; TA-IO-07 |
| REQ-ACC-01 | **Eliminatório** | TA-ACC-01; TA-FO-07 |
| REQ-ACC-02 | Avaliado | TA-ACC-02; TA-IO-04 |
| REQ-ACC-03 | Avaliado | TA-ACC-03 |
| REQ-ACC-04 | Avaliado | TA-ACC-04 |
| REQ-DST-01 | **Eliminatório** | TA-DST-01; TA-FO-04 |
| REQ-DST-02 | Avaliado | TA-DST-02; TA-FO-05 |
| REQ-DST-03 | Avaliado | TA-DST-03; TA-FO-01; TA-FO-02 |
| REQ-DST-04 | Avaliado | TA-DST-04; TA-FO-06 |
| REQ-DST-05 | Avaliado | TA-DST-05 |

Os testes TA-COM, TA-ACC e TA-DST estão descritos no catálogo (colunas "Método de verificação" e "Critério de aceitação"). Os testes TA-FO e TA-IO acima detalham os que envolvem *failover* e interoperabilidade.
