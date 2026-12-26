# 2. Arquitetura de Referência

> **Versão final** (responsável: Letícia Alves)
> Parte 1: locais, subsistemas, normas, fronteiras de confiança, fluxos de dados e DFD de nível 0.
> Parte 2: DFD de nível 1 e modelo de consistência de cada fluxo.
> Parte 3: replicação, deteção de falhas, falhas bizantinas e modelo de serviço cloud.

Esta especificação **não impõe produtos**. Define o "envelope" de arquitetura que qualquer proposta tem de respeitar: que componentes existem, onde ficam, como comunicam e onde estão as fronteiras de confiança. Os nomes de tecnologias só aparecem quando são normas abertas ou quando o componente foi imposto pelo enunciado (Apache Kafka, pressuposto PR-07), e são sempre seguidos de "ou equivalente" nas cláusulas (art. 49.º do CCP).

## 2.1 Vista por locais

| Local | Entidade | Componentes instalados no local | Máquinas |
|---|---|---|---|
| **Porto** (local principal) | ULS Porto Atlântico (pública) | Plataforma de integração · *cluster* de *streaming* (Kafka) · central de monitorização · repositório central de sessões · fornecedor de identidade · SIEM · nó de borda da unidade hospitalar | 30 |
| **Coimbra** | Clínica de Diálise Centro (privada) | Nó de borda · réplica local do repositório de sessões · *gateways* de dispositivos | 120 |
| **Faro** | Clínica de Diálise Sul (privada) | Nó de borda · réplica local do repositório de sessões · *gateways* de dispositivos | 100 |
| **Cloud (região na UE)** | Fornecedor de cloud a contratar | Plataforma de IA (dados pseudonimizados) · cópias de segurança imutáveis | — |
| **Nó UE (carta D1)** | Ponto de Contacto Nacional para a saúde em linha | Troca do *Patient Summary* através da MyHealth@EU | — |

As três unidades ligam-se ao Porto por **ligações dedicadas cifradas** (IPsec site-a-site ou equivalente), com uma **ligação de recurso por outro operador**. Esta é uma exigência direta da carta C2: em Faro, a ligação principal pode falhar durante 72 h.

## 2.2 Subsistemas

O mínimo para um grupo de 3 é de 4 subsistemas que interagem. A arquitetura tem os seguintes:

| ID | Subsistema | Função | Onde |
|---|---|---|---|
| **S1** | *Gateway* de dispositivos | Liga-se às máquinas de diálise e aos sensores de água. Converte os protocolos dos fabricantes, incluindo os das máquinas legadas da carta B1, num formato comum, e cifra os dados a partir desse ponto. | Junto às máquinas, nas 3 unidades |
| **S2** | Nó de borda (*edge*) | *Broker* MQTT 5 local, memória local de telemetria (*store-and-forward*), cópia local das prescrições ativas e réplica local do repositório de sessões. Permite que a unidade **continue a funcionar sem ligação ao Porto**. | Nas 3 unidades (2 por unidade, para redundância) |
| **S3** | *Bus* de *streaming* (Apache Kafka 3.5.x ou equivalente) | Recebe toda a telemetria dos nós de borda e distribui-a para a central, a IA e o arquivo. | Porto |
| **S4** | Plataforma de integração (servidor HL7 FHIR R4) | Converte HL7 v2 ↔ FHIR. Troca prescrições, registos de sessão e resultados entre a ULS, as clínicas e o laboratório. Liga ao nó MyHealth@EU. | Porto |
| **S5** | Repositório de sessões de diálise | Registo clínico de cada sessão (parâmetros, peso, eventos, Kt/V). É **replicado** entre o Porto e cada unidade. | Porto + réplicas nas unidades |
| **S6** | Central de monitorização clínica | Painel em tempo real das sessões e da qualidade da água, com gestão de alarmes. | Porto |
| **S7** | Plataforma de IA de apoio à decisão | Prevê hipotensão intradialítica a partir da telemetria pseudonimizada. É dispositivo médico com marcação CE (PR-13). Entra em produção só no 2.º ano do contrato, por priorização orçamental (PR-15, Fase 7). | Cloud UE |
| **S8** | Fornecedor de identidade federado (IdP) | Autenticação única com MFA para os profissionais da ULS e das clínicas, federada com as identidades das clínicas, e acesso de emergência (*break-glass*). | Porto |
| **S9** | SIEM e registo central de auditoria | Recolhe os eventos de segurança e os registos de acesso de todos os subsistemas e locais. | Porto (com cópia fora do local) |
| **S10** | Cópias de segurança imutáveis | Cópias cifradas, imutáveis e fora de linha dos repositórios. | Cloud UE + Porto |

**Sistemas existentes, que se integram e não se substituem:** o HIS da ULS (E5), os sistemas do laboratório (E6) e as máquinas de diálise e o tratamento de água (E1, E2).

## 2.3 Normas de interoperabilidade

O mínimo para um grupo de 3 é de 3 normas. A especificação usa:

| Norma | Onde é usada | Porquê |
|---|---|---|
| **HL7 FHIR R4** | Prescrições, registos de sessão, resultados e troca com as clínicas (S4) | Norma atual para troca de dados clínicos por API, com recursos de segurança bem definidos (OAuth 2.0 / SMART) |
| **HL7 v2 (MLLP)** | Ligação ao HIS existente da ULS | É o único formato que o HIS atual fala. O MLLP é encapsulado em TLS. |
| **MQTT 5** | Telemetria do *gateway* para o nó de borda (S1 → S2) | Protocolo leve para dispositivos IoT. Tem sessões persistentes e QoS, úteis em ligações instáveis. |
| **IEEE 11073 SDC** | Máquinas de diálise recentes que o suportem (S1) | Norma aberta de comunicação entre dispositivos médicos. As legadas da carta B1 usam a interface do fabricante. |
| **LOINC / SNOMED CT** | Codificação de resultados de análises e de eventos clínicos | Interoperabilidade semântica: os códigos têm o mesmo significado em todos os sistemas |
| **IHE ATNA** (perfil) | Registos de auditoria enviados ao SIEM (S9) | Formato normalizado de registo de acessos a dados clínicos, transportado por syslog sobre TLS |

## 2.4 Fronteiras de confiança

Uma **fronteira de confiança** é um ponto em que os dados passam entre zonas com donos, redes ou níveis de proteção diferentes. É nesses pontos que a especificação impõe controlos: cifra, autenticação mútua, filtragem e registo.

| ID | Fronteira | O que separa | Porque é crítica |
|---|---|---|---|
| **TB1** | Segmento clínico isolado ↔ rede da unidade | Máquinas e sensores, incluindo as legadas sem TLS (carta B1), do resto da rede | As máquinas legadas não se podem atualizar. O *gateway* S1 é o único ponto de passagem. |
| **TB2** | Rede da clínica privada ↔ rede da ULS | Entidades jurídicas diferentes (fronteira público–privado) | Responsabilidades RGPD e NIS2 diferentes. Exige autenticação mútua e contrato. |
| **TB3** | Rede da ULS ↔ utilizadores e serviços externos | A rede interna da ULS da Internet e dos acessos remotos | Ponto de entrada de ataques externos |
| **TB4** | ULS ↔ laboratório externo | Sistema de terceiros | Integridade dos resultados que chegam |
| **TB5** | ULS ↔ infraestrutura nacional e UE | Troca transfronteiriça (carta D1) | Dados de saúde a sair do país, com regras da MyHealth@EU |
| **TB6** | ULS ↔ cloud do fornecedor (UE) | Infraestrutura gerida por terceiro | Modelo de responsabilidade partilhada. Só passam dados pseudonimizados e cópias cifradas. |

A TB6 não aparece no DFD de nível 0, porque a cloud faz parte do sistema a contratar (P0). Aparece no DFD de nível 1.

## 2.5 DFD de nível 0 (diagrama de contexto)

![DFD de nível 0](../../anexos/diagramas/dfd-nivel0.png)

*Figura 2.1: DFD de nível 0. O sistema a contratar (P0) é tratado como um único processo. Ficheiro editável: `anexos/diagramas/dfd-nivel0.drawio`.*

## 2.6 Tabela de fluxos de dados

Classificação: **Art. 9.º** = dados de saúde (categoria especial do RGPD). Propriedades exigidas: **C** confidencialidade · **I** integridade · **D** disponibilidade · **Aut** autenticidade da origem · **NR** não-repúdio.

| ID | Origem → Destino | Dados | Protocolo / norma | Fronteira | Classificação | Propriedades |
|---|---|---|---|---|---|---|
| F01 | Máquina recente → *gateway* | Parâmetros da sessão e alarmes | IEEE 11073 SDC | — (dentro de TB1) | Art. 9.º | I, D, Aut |
| F02 | Máquina legada (B1) → *gateway* | Parâmetros da sessão e alarmes | Interface do fabricante, **sem cifra**, em ligação ponto-a-ponto isolada | — (dentro de TB1) | Art. 9.º | I, D |
| F03 | Sensores de água → *gateway* | Condutividade, cloro, pressão, temperatura, caudal, alarmes | Protocolo do controlador (ex.: Modbus TCP) em segmento isolado | — (dentro de TB1) | Não pessoal | I, D |
| F04 | *Gateway* → nó de borda | Telemetria normalizada | MQTT 5 sobre TLS 1.3 com autenticação mútua | TB1 | Art. 9.º | C, I, D, Aut |
| F05 | Nó de borda → Kafka (Porto) | Telemetria e alarmes | Protocolo Kafka sobre TLS 1.3 mútuo, dentro do túnel site-a-site | TB2 | Art. 9.º | C, I, D, Aut |
| F06 | Kafka → IA (cloud UE) | Telemetria **pseudonimizada** | TLS 1.3 mútuo | TB6 | Dados pessoais pseudonimizados | C, I |
| F07 | IA → central de monitorização | Alerta de risco de hipotensão | TLS 1.3 mútuo (FHIR R4) | TB6 | Art. 9.º | I, D, Aut |
| F08 | HIS da ULS → plataforma de integração | Prescrição de diálise | HL7 v2 / MLLP sobre TLS | — (interno à ULS) | Art. 9.º | I, Aut, NR |
| F09 | Plataforma de integração → unidade | Prescrição de diálise, alertas | HL7 FHIR R4 por HTTPS (TLS 1.3 mútuo) com assinatura do prescritor | TB2 | Art. 9.º | C, I, Aut, NR |
| F10 | Unidade → repositório central de sessões | Registo da sessão (peso, Kt/V, eventos) | HL7 FHIR R4 (replicação, ver parte 2) | TB2 | Art. 9.º | C, I, D, NR |
| F10b | Plataforma de integração → HIS | Resumo da sessão | HL7 v2 / MLLP sobre TLS | — (interno à ULS) | Art. 9.º | I |
| F11 | Laboratório → plataforma de integração | Resultados de análises | HL7 FHIR R4 + LOINC | TB4 | Art. 9.º | C, I, Aut |
| F12 | Profissional (*browser*) → central / plataforma | Consultas e ações clínicas | HTTPS (TLS 1.3), OpenID Connect + MFA | TB2 / TB3 | Art. 9.º | C, I, Aut |
| F13 | IdP da ULS ↔ identidades das clínicas | Asserções de identidade e perfis | OpenID Connect / SAML 2.0 | TB2 | Dados pessoais | I, Aut |
| F14 | Todos os subsistemas → SIEM | Eventos de segurança e registos de acesso | Syslog sobre TLS (IHE ATNA) | TB2 | Dados pessoais | I, D, NR |
| F15 | Plataforma de integração ↔ Ponto de Contacto Nacional | *Patient Summary* (diálise de férias) | Especificações MyHealth@EU | TB5 | Art. 9.º | C, I, Aut, NR |
| F16 | Repositórios → cópias imutáveis | Cópias de segurança cifradas | TLS 1.3, cifra feita antes do envio | TB6 | Art. 9.º (cifrado) | C, I, D |

**Pontos a defender na oral:**
- **F02 é o ponto mais fraco da arquitetura** (carta B1): os dados viajam sem cifra. Por isso, a ligação é ponto-a-ponto num segmento isolado (TB1), e o *gateway* S1 é o único elemento que fala com a máquina.
- **F06 só leva dados pseudonimizados:** a cloud nunca recebe a identidade do doente. Liga ao domínio de tecnologias de proteção da privacidade (Juliana).
- **F09 e F10 atravessam a fronteira público–privado (TB2)** e exigem não-repúdio. Se houver um problema clínico, tem de ser possível provar quem prescreveu e quem registou.


## 2.7 DFD de nível 1

![DFD de nível 1](../../anexos/diagramas/dfd-nivel1.png)

*Figura 2.2: DFD de nível 1. Ficheiro editável: `anexos/diagramas/dfd-nivel1.drawio`.*

O nível 1 abre o processo P0 nos seus componentes e mostra os **armazenamentos de dados** (D1 a D6). Pontos principais:

- **A unidade de diálise é autónoma.** O nó de borda (P2) tem uma cache local (D1) com as prescrições ativas e a telemetria por enviar, e uma réplica local dos registos de sessão (D2). Se a ligação ao Porto falhar, a unidade continua a tratar doentes e a registar. É assim que a arquitetura responde às cartas **C2** (72 h de apagão em Faro) e ao cenário de partição de rede.
- **Há um único ponto de passagem entre as máquinas e a rede (P1).** As máquinas legadas da carta B1 só falam com o *gateway*, dentro do segmento isolado TB1.
- **A cloud (TB6) só recebe dados pseudonimizados (F06) e cópias já cifradas (F16).** As chaves de cifra ficam na ULS.
- **A plataforma de integração (P4) é o único ponto de troca de dados clínicos estruturados** com o HIS, o laboratório, as clínicas e o nó europeu. Isto concentra os controlos de segurança e o registo de auditoria num só sítio.

## 2.8 Modelo de consistência de cada tipo de dados

### Conceitos usados

- **Teorema CAP:** quando há uma **partição** de rede (locais que deixam de comunicar entre si), um sistema distribuído tem de escolher entre **consistência** (todos veem o mesmo valor, nem que tenha de recusar pedidos) e **disponibilidade** (continua a responder, mesmo que alguns locais vejam dados desatualizados). Não é possível ter as duas durante uma partição.
- **PACELC:** acrescenta ao CAP o funcionamento normal. **Se** houver **P**artição, escolhe-se entre **A** e **C**; **E**m funcionamento normal (*else*), escolhe-se entre **L**atência baixa e **C**onsistência.
- A escolha **não é igual para todos os dados**. Depende do risco clínico de cada tipo de dados estar desatualizado ou indisponível.

### Escolha por tipo de dados

| Dados (armazenamento) | Quem escreve | Modelo escolhido | PACELC | O que acontece numa partição (ex.: Faro isolado do Porto) | Justificação |
|---|---|---|---|---|---|
| **Telemetria das máquinas e da água** (D1 → P3 → D4) | Só o *gateway* de cada máquina (um escritor por máquina) | **Eventual.** Ordem garantida por máquina (a chave da mensagem no Kafka é o ID da máquina). Entrega "pelo menos uma vez", com eliminação de duplicados pelo ID do evento. | PA / EL | Fica guardada em D1 e é enviada por ordem quando a ligação volta. A central mostra "sem dados desde hh:mm" para essa unidade. D1 tem de aguentar **72 h** (carta C2): em Faro, 100 máquinas × ~8 KB/s × 72 h ≈ **210 GB**. | A segurança imediata do doente é garantida na própria máquina e na unidade (alarmes locais). A central serve para supervisão: um atraso é aceitável, perder dados não é. |
| **Alarmes clínicos e da água** | Máquinas e sensores | **Tratados localmente** no nó de borda (P2), com envio posterior para a central | PA / EL | Continuam a soar na máquina e a aparecer no posto de enfermagem local. Chegam à central quando a ligação volta. | Um alarme nunca pode depender da ligação ao Porto. |
| **Prescrições de diálise** (mestre na ULS; cópia em D1) | **Só o nefrologista da ULS** (escritor único) | **Linearizável no mestre** (na ULS). As unidades têm **réplicas só de leitura** com número de versão. | PC / EC (escrita) | A unidade usa a **última versão válida**, que aparece com data e número de versão. Alterações urgentes seguem por um canal de recurso (telefone) e ficam num registo local de emergência, marcado para reconciliação manual. **Nada se funde automaticamente.** | Duas versões diferentes de uma prescrição seriam perigosas para o doente. Prefere-se uma versão "antiga mas conhecida" a uma fusão automática. |
| **Registos de sessão** (D2 ↔ D3) | **Só a unidade onde a sessão decorre** | **Consistência causal** dentro de cada sessão. Replicação assíncrona para o Porto. A lista de intercorrências da sessão é um **CRDT do tipo OR-Set** (*add-wins*). | PA / EL | A unidade continua a gravar em D2 e sincroniza com D3 quando volta. Não há conflitos de escrita, porque cada sessão só tem um local de escrita. Eventos registados por profissionais diferentes juntam-se sem perdas. | O tratamento não pode parar por falta de rede, e nenhum evento clínico registado pode perder-se. A ordem causal garante, por exemplo, que um alarme aparece antes da intervenção que o resolveu. |
| **Identidades e permissões** (P7) | Só os administradores da ULS | **Forte no fornecedor de identidade central.** Cache local de credenciais para autenticação offline **com validade limitada (até 72 h)**. | PC no centro; PA local, limitado no tempo | Os profissionais da unidade continuam a autenticar-se localmente, com um segundo fator que funciona offline (ex.: código temporário ou chave física). **Uma revogação feita durante a partição só chega quando a ligação voltar:** é um risco aceite e analisado na Fase 3. | Bloquear o acesso durante um apagão impediria o tratamento. A validade limitada reduz a janela de risco. |
| **Registos de auditoria** (D5) | Todos os subsistemas | **Eventual, só de acrescento** (*append-only*), com encadeamento por *hash*. Relógios sincronizados por NTP autenticado e números de sequência por origem. | PA / EL | Ficam guardados no nó de borda e são enviados depois. Nunca se apagam. | Perder registos impediria a análise forense. A ordem correta entre locais depende de relógios sincronizados. |
| ***Patient Summary*** (F15) | ULS | **Consulta em tempo real, sem réplica** | PC / EC | Fica indisponível. O doente leva uma cópia assinada como recurso. | Os dados transfronteiriços têm de estar atualizados e autenticados. |

### Anomalias que este modelo permite (e porque são aceitáveis)

1. **A central vê a telemetria de Faro com atraso**, até 72 h no cenário C2. É aceitável porque a vigilância imediata está na unidade. Os dados não se perdem, só chegam mais tarde.
2. **A unidade pode usar a versão N de uma prescrição quando, na ULS, já existe a versão N+1** criada durante a partição. É mitigado pelo canal de recurso por telefone, pela indicação visível da versão e da hora da última sincronização, e pela reconciliação obrigatória quando a ligação volta.
3. **Um utilizador revogado durante a partição pode continuar a entrar na unidade isolada** até a ligação voltar ou a cache expirar. É mitigado pela validade limitada da cache, pelo registo de todos os acessos e pela revisão desses acessos após a reconciliação.

**Partição de 6 horas entre locais** (cenário 6 da carta C): a arquitetura funciona sem alterações. D1 precisa de cerca de 17 GB em Faro durante esse período, e nenhuma cache de credenciais expira.

## 2.9 Estratégia de replicação

A replicação é escolhida **por tipo de dado**, coerente com o modelo de consistência da secção 2.8. Não há uma solução única para tudo.

| Dado / componente | Estratégia | Parâmetros mínimos exigidos | Justificação |
|---|---|---|---|
| Barramento de eventos (S3, Apache Kafka 3.5.x ou equivalente) no centro de dados da ULS | Replicação de partições com líder e seguidores; metadados geridos por quórum **Raft (modo KRaft)** | **3 controladores KRaft** (número ímpar, tolera a falha de 1); 3 *brokers*; fator de replicação = 3; `min.insync.replicas` = 2; produtores com `acks=all` e idempotência ativa; cada controlador e cada *broker* num servidor físico distinto (anti-afinidade, REQ-DST-03) | Um quórum Raft precisa de maioria. Com 3 nós a maioria é 2, portanto aguenta 1 falha. Um número par (ex.: 4) não aumenta a tolerância (continua a aguentar só 1) e cria risco de empate, por isso exige-se número ímpar. |
| Telemetria nas unidades (S2, nó *edge*) | **Store-and-forward**: fila local persistente, envio assíncrono para o centro quando há ligação | Capacidade local para ≥ 72 h de telemetria (≈ 210 GB em Faro, ≈ 311 GB com a margem de 50 %, REQ-CLD-02); **2 nós de borda por unidade** (ativo-passivo, em equipamentos físicos distintos); reenvio por ordem; deduplicação por identificador de mensagem | Cumpre o cenário C2 sem perder dados; a vigilância imediata continua local. |
| Prescrições | **Primário–cópia (*primary-backup*)**: escrita só no sistema mestre da ULS; réplicas só de leitura nas unidades | Cada versão com número e assinatura; réplica indica versão e hora da última sincronização | Um único escritor evita conflitos de prescrição (dado crítico para a segurança do doente). |
| Registos de sessão (S5) | **Multi-mestre com CRDT** (OR-Set, *add-wins*), réplica local em cada unidade e réplica central | Fusão automática quando a ligação volta; relatório de reconciliação para revisão clínica | Cada unidade continua a registar sessões durante partições; nenhuma entrada é apagada por engano na fusão. |
| Plataforma de integração FHIR (S4) | Primário–cópia ativo-passivo em dois *hosts* distintos da ULS | Comutação automática em ≤ 5 min; RPO ≤ 15 min; as duas instâncias em servidores físicos distintos (REQ-DST-06) | Serviço central, sem necessidade de escrita em vários locais. |
| Fornecedor de identidade (S8) | Cluster central + cache local de credenciais nas unidades | Cache válida até 72 h; revogações propagadas logo que a ligação volta | Permite autenticação local durante o cenário C2 (ver anomalia 3 na secção 2.8). |
| Registos de auditoria (S9) | Envio para SIEM **num servidor separado** das aplicações; cópia imutável (WORM) | Encadeamento por *hash*; retenção conforme a secção de logging | Um atacante que compromete uma aplicação não consegue apagar os registos dessa aplicação. |
| Cópias de segurança (S10) | Regra 3-2-1-1-0: 3 cópias, 2 suportes, 1 fora do local, 1 imutável/*offline*, 0 erros na verificação de restauro | Cópia imutável com bloqueio de objeto; teste de restauro trimestral | Protege contra *ransomware* que cifre os sistemas e as cópias ligadas. |

**Objetivos de recuperação.** Para cada serviço é exigido um RTO (tempo máximo até voltar a funcionar) e um RPO (perda máxima de dados medida em tempo). Para os serviços críticos (alarmes, prescrições, registos de sessão), o RPO deve ser **próximo de zero**, porque a perda de dados clínicos é mais grave do que alguns minutos de indisponibilidade. RTO e RPO medem coisas diferentes (tempo parado e dados perdidos) e são fixados de forma independente. Os valores concretos estão no requisito REQ-RES-02 (Fase 4): RTO ≤ 4 h e RPO ≤ 15 min para a prescrição e a monitorização central.

**Dois testes diferentes:** o *teste de restauro trimestral* (S10) verifica que cada cópia de segurança pode ser recuperada; o *teste de recuperação de desastre semestral* (REQ-RES-04) verifica que toda a plataforma volta a funcionar noutro local e serve os 300 utilizadores. Os dois são exigidos.

## 2.10 Deteção de falhas

Num sistema distribuído não é possível distinguir com certeza um nó **lento** de um nó **avariado**. Por isso, a deteção de falhas usa tempos limite e é sempre uma suspeita, não uma certeza. A arquitetura exige três níveis:

| Nível | O que se vigia | Mecanismo | Limiares mínimos |
|---|---|---|---|
| Dentro do cluster Kafka | *Brokers* e controladores | *Heartbeats* do protocolo Raft/KRaft e sessões dos *brokers* | Sessão de *broker* expira em ≤ 18 s; eleição de novo líder automática |
| Entre locais (unidade ↔ ULS) | Ligação IPsec e serviços do nó *edge* | *Heartbeat* aplicacional a cada 10 s + detetor adaptativo **φ-accrual** (calcula a probabilidade de falha a partir do histórico de atrasos) | Suspeita com φ ≥ 8; passagem para **modo isolado** após 60 s sem resposta; alarme ao centro de monitorização |
| Equipamentos (máquinas e sensores de água) | Gateways S1 | Mensagem de vida (MQTT *keep-alive*) + verificação de valores parados | Máquina sem dados há > 30 s durante uma sessão gera alerta local |

**Modo isolado.** Quando a unidade conclui que perdeu a ligação: (1) a telemetria passa a ser guardada localmente; (2) as prescrições passam a ser lidas da réplica com aviso visível da versão; (3) a autenticação passa à cache local; (4) é gerado um evento de segurança. Quando a ligação volta, a reconciliação é automática e o resultado fica registado. Isto evita que uma falha seja tratada como ataque, ou o contrário, sem deixar rasto.

**Falsos positivos.** Um tempo limite curto deteta mais depressa mas gera falsos alarmes em ligações lentas (ex.: Faro em contingência por rede móvel). Por isso o detetor φ-accrual adapta-se ao atraso real de cada ligação, em vez de usar um valor fixo igual para todos os locais.

## 2.11 Falhas bizantinas

Uma falha **bizantina** é quando um componente não pára, mas **envia dados errados ou contraditórios**, por avaria ou porque foi comprometido. No tema T12 há dois casos realistas:

1. **Sensor de água avariado ou adulterado** (ex.: condutividade ou cloro total a reportar valores normais quando a água está contaminada). É o caso mais grave, porque água mal tratada afeta todos os doentes da unidade.
2. **Máquina ou gateway comprometido** (relevante pela carta B1: cerca de 40 % das máquinas e os controladores de água de Faro não suportam TLS e usam sistemas sem suporte), que pode injetar telemetria falsa.

**Não se exige um protocolo de consenso tolerante a falhas bizantinas (BFT)** em toda a infraestrutura: seria caro e exigiria pelo menos 3f+1 réplicas para tolerar f nós maliciosos. Em vez disso exigem-se medidas proporcionais:

| Medida | Aplicação |
|---|---|
| **Redundância de sensores críticos** e votação | Pelo menos 2 sensores independentes para condutividade e cloro total na saída do tratamento de água; se discordarem acima de uma tolerância definida, gera-se alarme e o valor não é considerado fiável. |
| **Verificação de plausibilidade** | O nó *edge* rejeita ou marca valores fora dos limites físicos, saltos impossíveis ou valores parados (o mesmo número durante demasiado tempo). |
| **Identidade e integridade na origem** | Cada gateway S1 tem certificado próprio e assina as mensagens; para equipamentos sem TLS (B1), o gateway faz a terminação segura junto da máquina, num segmento isolado (TB1). |
| **Medição de referência manual** | As análises periódicas da água em laboratório (ISO 23500) servem de verificação independente dos sensores. |
| **Sem decisões automáticas só com um valor** | Nenhuma ação clínica automática se baseia num único sensor ou numa única mensagem; o alarme pede sempre confirmação humana. |

Assim, um sensor ou máquina "mentiroso" é detetado por comparação com outras fontes, sem necessidade de BFT em toda a rede.

## 2.12 Modelo de serviço cloud

O enunciado obriga a justificar o modelo de serviço de cada componente em cloud. A regra é: **quanto mais o fornecedor gere, menos controlo a ULS tem**, mas a ULS continua sempre responsável pelos dados (RGPD, art. 24.º e 28.º) e pela conformidade NIS2. Todos os componentes cloud ficam **em região da União Europeia**, com chaves de cifra geridas pela ULS.

| Componente | Modelo | Porquê | O que fica com a ULS (responsabilidade partilhada) |
|---|---|---|---|
| S7 Plataforma de IA (análise preditiva de complicações) | **PaaS** | O algoritmo é comprado com marcação CE (pressuposto PR-13); a ULS precisa de controlar a pseudonimização e o acesso, mas não quer gerir sistemas operativos | Pseudonimização antes do envio; gestão de chaves; controlo de acessos; avaliação de impacto (DPIA); validação clínica |
| S10 Cópias de segurança imutáveis (cópia fora do local) | **IaaS** (armazenamento de objetos com bloqueio de objeto) | A ULS quer controlo total sobre a cifra e a retenção; o fornecedor só disponibiliza armazenamento | Cifra antes de enviar, chaves na ULS, política de retenção, testes de restauro |
| Portal do doente / relatórios para clínicas (se a proposta o colocar em cloud) | **SaaS** admissível | Funcionalidade normalizada, sem necessidade de personalização profunda | Configuração, gestão de utilizadores, contrato com cláusulas de art. 28.º do RGPD e plano de saída |
| S3 Kafka, S4 Integração, S5 Sessões, S8 Identidades, S9 SIEM | **Locais (centro de dados da ULS)**, não cloud | Dados clínicos em tempo real e serviços críticos para o funcionamento durante partições; dependência mínima de terceiros | Tudo |

**Requisitos comuns a todos os serviços cloud:** região UE e sem transferências para países terceiros sem base legal; acordo de subcontratação (art. 28.º RGPD); registos exportáveis para o SIEM da ULS; plano de saída com exportação de dados em formato aberto; notificação de incidentes à ULS nos prazos da Cláusula 1 (aviso inicial em 2 h, aviso de fim do impacto em 8 h, relatório final em 20 dias úteis após o fim do impacto), para que a ULS cumpra os prazos do DL 125/2025 e do Regulamento CNCS n.º 756/2026 (notificação inicial em 24 h, notificação do fim do impacto em 24 h e relatório final em 30 dias úteis após esta).

## 2.13 Resumo para a defesa oral

- **Porque KRaft com 3 controladores?** Raft precisa de maioria; com número ímpar aproveita-se cada nó. 3 nós toleram 1 falha.
- **Porque não replicação síncrona entre Porto, Coimbra e Faro?** Porque durante uma partição (C2, 72 h; *what-if* 6, 6 h) a unidade ficaria parada. Preferimos disponibilidade local (PA/EL) para a telemetria e sessões, e consistência forte só onde é indispensável (prescrições, no mestre).
- **Como sabemos que Faro caiu?** *Heartbeats* com detetor φ-accrual; após 60 s sem resposta, a unidade entra em modo isolado.
- **E se um sensor mentir?** Sensores redundantes, verificação de plausibilidade, análises laboratoriais e nenhuma decisão automática baseada num só valor.
- **Porque PaaS para a IA e IaaS para as cópias?** A IA é um produto comprado; nas cópias queremos controlo total da cifra e da retenção.
