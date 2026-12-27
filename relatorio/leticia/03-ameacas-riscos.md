# 3. Modelação de Ameaças e Avaliação de Risco

> STRIDE; 10 riscos: R-01 a R-03 (Letícia), R-04 a R-07 e árvore B1 (Joana), R-08 a R-10 e árvore C2 (Juliana); matrizes de risco (responsável pela fase e pela consolidação: Letícia Alves)
> Parte 1: método e análise STRIDE por elemento do DFD de nível 1.
> Parte 2: árvores de ataque/falha (B1: Joana Ribeiro; C2: Juliana Rocha) e registo dos 10 riscos com CVSS v4.0 e impacto clínico (Joana 4, Juliana 3, Letícia 3).
> Parte 3: matrizes de risco inerente e residual (consolidação: Letícia Alves).

## 3.1 Método

A modelação de ameaças segue quatro passos:

1. **STRIDE por elemento** do DFD de nível 1 (secção 2.7). Cada elemento só é analisado nas categorias que lhe fazem sentido:

| Tipo de elemento | S | T | R | I | D | E |
|---|---|---|---|---|---|---|
| Entidade externa (E) | ✓ | | ✓ | | | |
| Processo (P) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Armazenamento de dados (D) | | ✓ | ✓\* | ✓ | ✓ | |
| Fluxo de dados (F) | | ✓ | | ✓ | ✓ | |

\* Repúdio só nos armazenamentos que guardam registos de auditoria ou dados com valor de prova (D3, D5).

Legenda STRIDE: **S** *Spoofing* (falsificação de identidade) · **T** *Tampering* (alteração de dados) · **R** *Repudiation* (negar uma ação) · **I** *Information disclosure* (fuga de informação) · **D** *Denial of service* (indisponibilidade) · **E** *Elevation of privilege* (elevação de privilégios).

2. **Árvores de ataque/falha** para os dois cenários mais graves: as máquinas legadas sem TLS (carta B1) e a crise regional de 72 h em Faro (carta C2), esta modelada de ponta a ponta.
3. **Registo de riscos**: as ameaças mais graves passam a riscos, cada um com vetor CVSS v4.0 completo (métricas base, de ameaça e ambientais), estimativa de impacto clínico e ligação a um conceito da unidade curricular.
4. **Matrizes de risco** probabilidade × impacto, antes (inerente) e depois (residual) do cumprimento das cláusulas da Fase 4.

Cada ameaça recebe um identificador **AM-xx**. A última coluna das tabelas indica o que lhe acontece: **→ R-xx** passa ao registo de riscos (parte 2); **Req.** é tratada diretamente por um requisito da Fase 4, sem ser um dos 10 riscos principais.

## 3.2 STRIDE: processos

| Elemento | STRIDE | Ameaça | Destino |
|---|---|---|---|
| **P1 Gateway de dispositivos** (S1) | S | Equipamento falso ligado ao segmento clínico finge ser uma máquina e injeta telemetria (**AM-01**) | → **R-04** |
| | T | Alteração de parâmetros entre a máquina legada e o *gateway*, porque F02 não tem cifra (**AM-02**) | → **R-04** |
| | R | Sem registo de qual máquina enviou que dados (**AM-03**) | Req. |
| | I | Leitura dos dados de F02 em claro por quem tenha acesso físico ao segmento (**AM-04**) | Req. |
| | D | Inundação do *gateway* com tráfego, perdendo alarmes (**AM-05**) | Req. |
| | E | Exploração do SO sem suporte das máquinas legadas para saltar do segmento TB1 para a rede da unidade (**AM-06**) | → **R-04** |
| | T | Vulnerabilidade no software do próprio *gateway* explorada a partir do segmento clínico (**AM-68**) | Req. (REQ-APP-03, REQ-APP-04) |
| | E | Atualização de *firmware* maliciosa instalada no *gateway* (**AM-69**) | Req. (REQ-CLD-03) |
| **P2 Nó de borda** (S2) | S | Cliente MQTT não autorizado publica num tópico de alarmes (**AM-07**) | Req. |
| | T | Durante uma partição, prescrição antiga reenviada ou usada como se fosse a atual, porque a réplica local é só eventualmente consistente (**AM-08**) | → **R-01** |
| | R | Profissional da clínica nega ter alterado um registo de sessão feito em modo isolado (**AM-09**) | Req. |
| | I | Furto do equipamento da unidade com a cache D1 e a réplica D2 não cifradas (**AM-10**) | Req. |
| | D | Memória local cheia durante o apagão de 72 h, perdendo telemetria (**AM-11**) | Req. (REQ-RES-01) |
| | E | Conta local de administração com palavra-passe por omissão (**AM-12**) | Req. |
| **P3 Bus Kafka 3.5.x** (S3) | S | Produtor não autenticado publica eventos falsos num tópico (**AM-13**) | Req. |
| | T | Alteração de mensagens nos tópicos por um *broker* comprometido (**AM-14**) | Req. |
| | R | Sem registo de quem alterou ACLs ou tópicos (**AM-15**) | Req. |
| | I | Consumidor com ACL demasiado larga lê telemetria identificada (**AM-16**) | Req. |
| | D | Perda do quórum KRaft (2 de 3 controladores em falha) pára todo o *bus* (**AM-17**) | Req. |
| | E | Vulnerabilidade conhecida da versão 3.5.x explorada para executar código no *broker* (**AM-18**) | → **R-05** |
| **P4 Plataforma de integração FHIR** (S4) | S | Clínica ou aplicação usa *token* roubado para chamar a API (**AM-19**) | Req. |
| | T | Alteração de uma prescrição em trânsito entre HL7 v2 e FHIR (**AM-20**) | → **R-08** |
| | R | Prescritor nega ter emitido a prescrição (**AM-21**) | Req. |
| | I | *Scope* OAuth 2.x demasiado largo deixa uma clínica ler doentes de outra (**AM-22**) | → **R-02** |
| | D | Pedidos em massa à API esgotam a plataforma (**AM-23**) | Req. |
| | E | Falha de autorização ao nível do objeto (BOLA) dá acesso a recursos de outros doentes (**AM-24**) | → **R-02** |
| **P5 Central de monitorização** (S6) | S | *Phishing* para obter credenciais de um profissional da ULS (**AM-25**) | Req. |
| | T | Alarme apagado ou silenciado sem autorização (**AM-26**) | Req. |
| | R | Ninguém sabe quem reconheceu um alarme (**AM-27**) | Req. |
| | I | Painel visível em ecrã público com dados de doentes (**AM-28**) | Req. |
| | D | Central sem dados de Faro durante a crise C2 (**AM-29**) | Req. (REQ-RES-01) |
| | E | Utilizador de consulta consegue alterar configurações de alarme (**AM-30**) | Req. |
| **P6 IA de apoio à decisão** (S7) | S | Serviço falso na cloud recebe a telemetria (**AM-31**) | Req. |
| | T | Envenenamento dos dados de treino ou do modelo (**AM-32**) | Req. (REQ-LOG-01, REQ-REG-02; cláusula de atualização do modelo no Estágio 6) |
| | R | Sem registo da versão do modelo que gerou um alerta (**AM-33**) | Req. |
| | I | Reidentificação de doentes a partir dos dados pseudonimizados (**AM-34**) | Req. (REQ-PET-01) |
| | D | Indisponibilidade do fornecedor cloud (**AM-35**) | Req. |
| | E | Conta de administração cloud mal configurada (**AM-36**) | Req. |
| **P7 Identidade federada** (S8) | S | Asserção SAML/OIDC forjada ou reutilizada vinda de uma clínica (**AM-37**) | Req. |
| | T | Alteração de perfis/atributos na federação (**AM-38**) | Req. |
| | R | Uso do acesso de emergência (*break-glass*) sem justificação registada (**AM-39**) | Req. |
| | I | Fuga de atributos pessoais dos profissionais (**AM-40**) | Req. |
| | D | IdP central em baixo impede entradas (mitigado pela cache local de 72 h) (**AM-41**) | Req. |
| | E | Utilizador revogado continua a entrar numa unidade isolada durante a partição (cache de credenciais) (**AM-42**) | Req. |
| **P8 SIEM** (S9) | S | Fonte falsa envia eventos para esconder um ataque (**AM-43**) | Req. |
| | T | Atacante apaga os registos que provam a intrusão (**AM-44**) | → **R-06** |
| | R | — (ver D5) | |
| | I | Registos de acesso expõem nomes de doentes a quem não devia (**AM-45**) | Req. |
| | D | SIEM saturado de eventos não deteta o ataque real (**AM-46**) | Req. |
| | E | Analista do SIEM com acesso de escrita aos registos (**AM-47**) | → **R-09** |

## 3.3 STRIDE: armazenamentos de dados

| Elemento | STRIDE | Ameaça | Destino |
|---|---|---|---|
| **D1 Cache local** (prescrições + telemetria em espera) | T | Alteração da prescrição guardada localmente (**AM-48**) | → **R-08** |
| | I | Leitura da cache em disco não cifrado (= AM-10) | Req. |
| | D | Disco cheio ou avariado durante o apagão (= AM-11) | Req. (REQ-RES-01) |
| **D2 Réplica local de sessões** | T | Conflito na fusão após a partição que apaga um evento clínico (**AM-49**) | Req. (CRDT *add-wins*) |
| | I | Furto da réplica (= AM-10) | Req. |
| | D | Corrupção da réplica sem cópia local (**AM-50**) | Req. |
| **D3 Repositório central de sessões** (S5) | T | *Ransomware* cifra o repositório (**AM-51**) | → **R-10** |
| | R | Alterações sem autor identificado (**AM-52**) | Req. |
| | I | Exportação em massa de registos clínicos (**AM-53**) | → **R-09** |
| | D | Indisponibilidade do repositório (= AM-51) | → **R-10** |
| **D4 Arquivo de telemetria** | T | Alteração de dados históricos usados em auditorias clínicas (**AM-54**) | Req. |
| | I | Arquivo com telemetria identificada guardado mais tempo do que o necessário (**AM-55**) | Req. |
| | D | Arquivo cheio (25 TB/ano) (**AM-56**) | Req. |
| **D5 Registos de auditoria** | T | Apagamento ou alteração de registos (= AM-44) | → **R-06** |
| | R | Relógios dessincronizados entre Porto, Coimbra e Faro impedem provar a ordem dos acontecimentos (**AM-57**) | Req. (NTP autenticado) |
| | I | Registos com dados pessoais acessíveis a muitos utilizadores (= AM-45) | Req. |
| | D | Perda dos registos por falta de espaço (**AM-58**) | Req. |
| **D6 Cópias imutáveis** (S10) | T | Atacante com credenciais cloud apaga as cópias antes do *ransomware* (**AM-59**) | → **R-10** |
| | I | Cópias acessíveis porque a chave de cifra ficou na cloud (**AM-60**) | → **R-09** |
| | D | Restauro mais lento do que o RTO definido (**AM-61**) | → **R-10** |

## 3.4 STRIDE: fluxos de dados

Só se mostram os fluxos que atravessam uma fronteira de confiança (TB1 a TB6), onde o risco é maior. Os fluxos internos herdam os controlos do processo de onde partem.

| Fluxo | Fronteira | T | I | D | Destino |
|---|---|---|---|---|---|
| F04 Gateway → nó de borda (MQTT 5) | TB1 | Injeção de mensagens no *broker* | Leitura se o TLS estiver mal configurado | Perda de ligação local | Req. |
| F05 Nó de borda → Kafka | TB2 | Repetição (*replay*) de mensagens antigas ao reconectar | — (TLS mútuo) | **Corte regional de 72 h (C2)** | Req. (REQ-RES-01) |
| F06 Kafka → IA (cloud) | TB6 | — | Reidentificação (= AM-34) | Cloud indisponível | Req. (REQ-PET-01) |
| F07 IA → central de monitorização (FHIR) | TB6 | Alerta de risco de hipotensão alterado ou falso em trânsito | Reidentificação do doente a partir do alerta pseudonimizado (= AM-34) | IA indisponível: a central fica sem previsão, mas os alarmes das máquinas continuam locais | Req. (REQ-COM-01) |
| F09 Prescrições → unidade (FHIR) | TB2 | Alteração em trânsito ou repetição de uma versão antiga (= AM-08) | Leitura por clínica errada (= AM-22) | Unidade sem prescrição atualizada | → **R-01** |
| F10 Replicação de sessões | TB2 | Perda de atualizações na fusão (*lost update*) (= AM-49) | — | Atraso na consolidação | Req. |
| F11 Laboratório → plataforma de integração (FHIR + LOINC) | TB4 | Resultado de análise alterado em trânsito (ex.: potássio errado que leva a um banho errado) ou laboratório falso | Leitura dos resultados em claro se o TLS estiver mal configurado | Resultados atrasados | Req. (REQ-COM-01) |
| F12 Profissional → central (*browser*) | TB2/TB3 | Sequestro de sessão | Fuga por *browser* partilhado | — | Req. |
| F13 Federação de identidades | TB2 | Asserção forjada (= AM-37) | Fuga de atributos | IdP indisponível | Req. |
| F14 Eventos → SIEM | TB2 | Eventos apagados em trânsito | — | Perda de eventos durante a partição | Req. (armazenamento local e reenvio) |
| **F15 Patient Summary ↔ MyHealth@EU** | TB5 | Alteração do resumo enviado | **Acesso transfronteiriço com identidade do profissional ou do doente mal verificada** (**AM-62**) | Nó nacional indisponível | → **R-03** |
| F16 Cópias → cloud | TB6 | — | Cópia não cifrada antes do envio | Ligação lenta impede concluir a cópia | Req. |

## 3.5 STRIDE: entidades externas

| Entidade | S | R | Destino |
|---|---|---|---|
| E1 Máquinas de diálise | Máquina clonada ou substituída por equipamento não autorizado (= AM-01) | — | → **R-04** |
| E2 Sensores de água | Sensor falso ou adulterado reporta valores normais (**falha bizantina**, secção 2.11) (**AM-63**) | — | → **R-07** |
| E3 Profissionais da clínica | Credenciais partilhadas entre colegas (**AM-64**) | Negar um registo feito com credenciais partilhadas | Req. |
| E4 Profissionais da ULS | *Phishing* (= AM-25) | Negar o acesso a um processo clínico | Req. |
| E5 HIS da ULS | Mensagem HL7 v2 injetada por sistema interno comprometido (**AM-65**) | — | Req. |
| E6 Laboratório (LIS) | Resultados falsos enviados em nome do laboratório (**AM-66**) | Laboratório nega ter enviado um resultado errado | Req. |
| E7 Ponto de Contacto Nacional | Nó falso a fingir ser o PCN de outro Estado-Membro (**AM-67**) | Estado-Membro nega ter pedido os dados | → **R-03** |

## 3.6 Ameaças que passam a risco (resumo da parte 1)

Das 69 ameaças identificadas (AM-68 e AM-69, sobre o *gateway*, foram acrescentadas pela Joana Ribeiro), as que passam ao registo de riscos (parte 2) são as seguintes, agrupadas pela dona de cada risco:

| Risco | Ameaças de origem | Dona | Conceito da unidade curricular |
|---|---|---|---|
| **R-01** Uso ou repetição de prescrição desatualizada durante a partição | AM-08, F09-T | Letícia | Modelo de consistência eventual, *replay*, partição (CAP/PACELC) |
| **R-02** Exposição de recursos FHIR por *scope* OAuth 2.x demasiado largo / BOLA | AM-22, AM-24 | Letícia | OAuth 2.x, controlo de acesso, OWASP API Security |
| **R-03** Acesso transfronteiriço MyHealth@EU com identidade mal verificada | AM-62, AM-67 | Letícia | Identidade federada, autenticação mútua entre nós |
| **R-04** Equipamento legado usado para alterar dados ou entrar na rede (carta B1) | AM-01, AM-02, AM-06 | Joana | Fronteiras de confiança, segmentação, controlos compensatórios (IEC 80001-1) |
| **R-05** Vulnerabilidade do Kafka 3.5.x explorada por um produtor autenticado | AM-18 (liga a AM-13) | Joana | SBOM/VEX, cadeia de fornecimento, defesa em profundidade |
| **R-06** Registos de segurança apagados ou alterados para esconder um ataque | AM-44, AM-43 | Joana | Integridade e separação dos registos, sincronização de relógios, Biba |
| **R-07** Sensor de água falsificado ou avariado (falha bizantina) | AM-63 | Joana | Falhas bizantinas, redundância e votação, IoT |
| **R-08** Prescrição alterada em trânsito (*man-in-the-middle*) | AM-20, AM-48 | Juliana | Assinaturas digitais, MitM, não-repúdio |
| **R-09** *Insider* privilegiado que exfiltra dados | AM-47, AM-53, AM-60 (toca AM-44) | Juliana | Guarda de chaves (HSM), separação de funções, PAM |
| **R-10** *Ransomware* que apaga as cópias de segurança | AM-51, AM-59, AM-61 | Juliana | Cópias 3-2-1-1-0, RTO/RPO, DR |

As restantes ameaças (marcadas "Req.") não entram nos 10 riscos, mas cada uma terá pelo menos um requisito na Fase 4 que a trata. Esta rastreabilidade (ameaça → requisito) será verificada na consolidação final.

## 3.7 Registo de riscos

### 3.7.1 Como se preenche cada risco (formato comum às três autoras)

Cada risco tem obrigatoriamente os seguintes campos:

| Campo | O que se escreve |
|---|---|
| **ID, título e dona** | R-xx, frase curta, autora responsável |
| **Origem** | Ameaças AM-xx da secção 3.2 a 3.5 e elemento do DFD |
| **Cenário** | Como acontece, passo a passo, em 3 a 5 frases |
| **Conceito da unidade curricular** | O conceito que explica o risco (ex.: consistência eventual, OAuth 2.x, sincronização de relógios) |
| **Vetor CVSS v4.0** | Vetor completo: métricas base + ameaça (E) + ambientais (CR/IR/AR e métricas modificadas) + suplementares (S, R) quando úteis; indicar a pontuação **CVSS-BTE** e a pontuação só base (CVSS-B) |
| **Justificação do vetor** | Uma frase por cada métrica que não seja óbvia |
| **Impacto clínico** | Doentes afetados, sessões atrasadas ou alteradas, consequência para a segurança do doente, com as contas feitas a partir dos pressupostos PR-xx |
| **Probabilidade e impacto inerentes** | Escala 1 a 5 cada (ver secção 3.9) |
| **Tratamento** | Requisitos da Fase 4 que reduzem o risco (REQ-xx, numeração final na Fase 4) |
| **Probabilidade e impacto residuais** | Depois de o adjudicatário cumprir esses requisitos |

**Notas sobre o CVSS v4.0** (para todas): as pontuações foram calculadas com a especificação FIRST CVSS v4.0. Quando a métrica de ameaça E não é definida, o CVSS v4.0 assume o pior caso (E:A). Quando o risco pode afetar a segurança física do doente, usa-se a métrica ambiental **MSI:S** e/ou **MSA:S** (impacto de segurança no sistema subsequente) e a métrica suplementar **S:P** (*Safety: Present*). O enunciado só aceita riscos **altos ou críticos** (CVSS-BTE ≥ 7,0).

**Escala de impacto clínico usada por todas:**

| Nível | Impacto clínico |
|---|---|
| 1 | Sem efeito no doente; incómodo administrativo |
| 2 | Atraso de sessões sem consequência clínica; exposição de dados de poucos doentes |
| 3 | Sessões adiadas ou encurtadas; exposição de dados de dezenas de doentes |
| 4 | Dano clínico reversível (ex.: hipotensão grave, hipercaliemia) ou exposição de centenas de doentes |
| 5 | Risco de morte ou dano permanente, ou exposição de todos os doentes da rede |

---

### R-01: Uso ou repetição de uma versão antiga (válida) da prescrição de diálise durante uma partição

| Campo | Conteúdo |
|---|---|
| **Dona** | Letícia Alves (domínio: sistemas distribuídos) |
| **Origem** | AM-08 (P2 nó de borda), ameaça T sobre F09; armazenamento D1 |
| **Cenário** | Durante uma partição entre uma unidade e o Porto (6 h no *what-if* 6; até 72 h na carta C2 em Faro), o nefrologista da ULS altera a prescrição de um doente: peso seco, dose de heparina ou concentração de potássio do banho. A unidade isolada não recebe a nova versão e continua a usar a réplica local (versão N). Na variante maliciosa, alguém com acesso à rede da clínica guarda uma mensagem FHIR antiga e válida e **reenvia-a** depois (ataque de repetição). Se a mensagem não tiver número de versão e prazo de validade verificados, a unidade aceita-a como atual. |
| **Conceito da UC** | **Modelo de consistência eventual e teorema CAP/PACELC**: para manter a unidade disponível durante a partição (PA), aceita-se que a réplica fique desatualizada. Um modelo fraco sem controlo de versões permite **perda de atualização (*lost update*) e ataques de *replay***. |
| **Vetor CVSS v4.0** | `CVSS:4.0/AV:A/AC:L/AT:P/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:H/SA:N/E:P/CR:M/IR:H/AR:H/MSI:S/S:P/R:U` |
| **Pontuação** | CVSS-B 6,9 → **CVSS-BTE 7,0 (Alta)** |
| **Justificação do vetor** | **AV:A**: o atacante tem de estar na rede da clínica ou no túnel entre locais. **AT:P**: só é possível quando existe partição ou quando o atacante consegue capturar uma mensagem válida. **PR:L**: precisa de acesso à rede interna, não de privilégios clínicos. **VI:H**: a prescrição aplicada é a errada. **SI:H / MSI:S**: o sistema subsequente é a máquina de diálise e o doente; um peso seco errado ou um banho de potássio errado pode causar dano físico. **E:P**: as técnicas de *replay* são públicas, mas não se conhece ataque real contra este sistema. **IR:H, AR:H**: a integridade e a disponibilidade da prescrição são críticas. **CR:M**: a confidencialidade da prescrição é importante, mas não é o foco deste risco. |
| **Impacto clínico** | Pela PR-03, há cerca de 210 000 sessões por ano em 6 dias por semana, ou seja cerca de 673 sessões por dia na rede. Faro tem 40 % das máquinas (PR-04), cerca de 270 sessões por dia, e **≈ 810 sessões em 72 h**. Admitindo que cerca de 5 % das prescrições são alteradas nesse período (ajustes de peso seco após análises), **≈ 40 sessões** em Faro podem ser feitas com uma prescrição desatualizada. Consequências possíveis: ultrafiltração excessiva com hipotensão intradialítica e cãibras; dose de heparina errada com risco hemorrágico; potássio errado com risco de arritmia. **Impacto 4** (dano reversível, potencialmente grave). |
| **Probabilidade × impacto inerentes** | P = 4 (as partições são esperadas: C2 e *what-if* 6) × I = 4 → **16** |
| **Tratamento (Fase 4)** | **REQ-DST-01** (eliminatório), REQ-DST-02, REQ-DST-04; CRY-04 (Juliana). Prescrições com **número de versão, carimbo temporal e assinatura do prescritor**, verificados pela unidade; rejeição de versões repetidas ou mais antigas do que a já aplicada (proteção contra *replay*, *nonce*); escrita só no mestre da ULS (um único escritor); indicação visível na unidade da versão e da hora da última sincronização; canal de recurso por telefone com registo para alterações urgentes durante a partição; reconciliação obrigatória e revisão clínica quando a ligação volta. |
| **Probabilidade × impacto residuais** | P = 2 (a alteração urgente passa pelo canal de recurso; o *replay* é rejeitado) × I = 3 → **6** |

---

### R-02: Exposição de dados clínicos na plataforma FHIR por *scopes* OAuth 2.x demasiado largos ou autorização por objeto em falta

| Campo | Conteúdo |
|---|---|
| **Dona** | Letícia Alves (domínio: controlo de acesso) |
| **Origem** | AM-22 e AM-24 (P4 plataforma de integração FHIR), fluxo F09 |
| **Cenário** | A clínica CDC (Coimbra) recebe da ULS um *token* OAuth 2.x com o *scope* genérico `system/*.read` ou `user/Patient.read`, em vez de um *scope* limitado aos seus doentes. Um utilizador da clínica, ou um atacante que comprometa a aplicação da clínica, muda o identificador do doente no pedido (`GET /Patient/12345` → `/Patient/12346`) e a plataforma devolve dados de doentes da CDS (Faro) ou da própria ULS. Esta é a falha **BOLA** (*Broken Object Level Authorization*). |
| **Conceito da UC** | **OAuth 2.x e SMART on FHIR** (*scopes*); princípio do **menor privilégio**; **OWASP API Security Top 10**, categoria API1 (BOLA); fronteira de confiança público–privado TB2. |
| **Vetor CVSS v4.0** | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:A/CR:H/IR:M/AR:L/S:N/R:U` |
| **Pontuação** | CVSS-B 7,1 → **CVSS-BTE 7,0 (Alta)** |
| **Justificação do vetor** | **AV:N**: a API é acessível pela rede entre a ULS e as clínicas. **AC:L / AT:N**: basta mudar um identificador no pedido. **PR:L**: precisa de uma conta válida de clínica. **VC:H**: acesso a dados de saúde (art. 9.º do RGPD) de doentes de outra entidade. **VI:L**: com *scopes* de escrita largos seria possível alterar alguns recursos. **E:A**: a categoria BOLA é das mais exploradas em APIs reais; por prudência assume-se que é atacada. **CR:H**: dados de categoria especial. **S:N**: o impacto principal é na privacidade, não na segurança física. |
| **Impacto clínico** | Pela PR-03, a rede tem **≈ 1 350 doentes** em diálise; com acesso a todo o servidor FHIR, todos podem ser expostos (diagnósticos, serologias VIH/hepatites, resultados). Não há dano físico direto, mas há perda de confiança e dever de notificação: violação de dados pessoais à CNPD em 72 h (art. 33.º RGPD) e, sendo incidente significativo de uma entidade essencial, notificação inicial ao CNCS em 24 h, notificação do fim do impacto em 24 h e relatório final em 30 dias úteis após o fim do impacto (DL 125/2025 e Regulamento CNCS n.º 756/2026). **Impacto 5** (exposição de todos os doentes da rede). |
| **Probabilidade × impacto inerentes** | P = 3 (erro de configuração frequente em integrações FHIR) × I = 5 → **15** |
| **Tratamento (Fase 4)** | **REQ-ACC-02**, REQ-ACC-01 (eliminatório), REQ-COM-01 (eliminatório). *Scopes* SMART on FHIR mínimos por clínica e por perfil; verificação de autorização **em cada recurso** (o doente pertence à clínica que pede?), não só no *token*; *tokens* de curta duração com audiência definida e ligados a certificado (mTLS); testes de autorização (incluindo BOLA) no plano de testes de aceitação e em teste de intrusão anual; registo de todos os acessos no formato IHE ATNA com alerta para padrões de enumeração. |
| **Probabilidade × impacto residuais** | P = 1 × I = 5 → **5** |

---

### R-03: Acesso transfronteiriço MyHealth@EU com identidade do profissional ou do doente mal verificada (diálise de férias)

| Campo | Conteúdo |
|---|---|
| **Dona** | Letícia Alves (domínio: comunicações seguras; carta D1) |
| **Origem** | AM-62 (fluxo F15, fronteira TB5) e AM-67 (entidade E7) |
| **Cenário** | Um doente de Faro vai fazer diálise de férias a Espanha (PR-11). A unidade espanhola pede o *Patient Summary* através do seu Ponto de Contacto Nacional, que fala com o PCN português e este com a plataforma de integração da ULS. Se a ligação entre a plataforma e o PCN não usar **autenticação mútua** e se a identificação do doente (documento + confirmação) for fraca, pode acontecer: (a) um pedido com identificação errada devolve o resumo **de outro doente** (troca de doentes); (b) um nó ou utilizador não autorizado obtém resumos de doentes portugueses. |
| **Conceito da UC** | **Identidade federada e confiança entre domínios** (cada Estado-Membro confia na autenticação do outro); **TLS com autenticação mútua** entre nós; **não-repúdio** (quem pediu e com que justificação). |
| **Vetor CVSS v4.0** | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:L/VA:N/SC:H/SI:L/SA:N/E:P/CR:H/IR:H/AR:L/MSI:S/S:P` |
| **Pontuação** | CVSS-B 7,1 → **CVSS-BTE 7,3 (Alta)** |
| **Justificação do vetor** | **AV:N**: troca pela rede europeia. **AT:P**: exige uma falha de configuração na ligação ao PCN ou uma identificação fraca do doente. **PR:L**: o pedido é feito por um profissional autenticado noutro país. **VC:H / SC:H**: os dados saem da ULS e chegam a um sistema de outro país. **VI:L / SI:L / MSI:S**: um resumo do doente errado (alergias, peso seco, medicação) pode levar a unidade estrangeira a dialisar com parâmetros errados. **E:P**: não se conhece ataque real contra este serviço. **CR:H, IR:H**: dados de saúde e decisão clínica noutro país. |
| **Impacto clínico** | O número de episódios de diálise de férias é baixo (estimativa: **algumas dezenas a uma centena de doentes por ano**, nos dois sentidos, sobretudo em Faro; estimativa do grupo, a rever com a CDS antes do lançamento do concurso). Por cada troca de doentes, um doente pode ser dialisado com o peso seco ou a medicação de outro (hipotensão, reação alérgica). Se a falha for na ligação ao PCN, ficam expostos os resumos de todos os doentes com consentimento para partilha. **Impacto 4**. |
| **Probabilidade × impacto inerentes** | P = 3 × I = 4 → **12** |
| **Tratamento (Fase 4)** | **REQ-COM-04**, REQ-COM-01 (eliminatório), REQ-COM-03; parte legal: REQ-REG-04 (Juliana). Ligação plataforma ↔ PCN com **TLS 1.3 e autenticação mútua** por certificados geridos pela ULS; cumprimento das especificações e dos testes de conformidade MyHealth@EU; identificação do doente com pelo menos dois identificadores e confirmação presencial na unidade estrangeira; consentimento do doente registado antes da partilha; registo de cada pedido transfronteiriço (quem, de onde, quando, com que finalidade) com assinatura, para não-repúdio; partilha só do conjunto mínimo de dados (*Patient Summary* + resumo dialítico acordado). |
| **Probabilidade × impacto residuais** | P = 1 × I = 4 → **4** |

---

### R-04: Equipamento legado usado para alterar dados ou entrar na rede da clínica (carta B1)

| Campo | Conteúdo |
|---|---|
| **Dona** | Joana Ribeiro |
| **Origem** | AM-01, AM-02, AM-06 (P1 gateway; E1 máquinas; fluxos F02 e F03); ligado ao AM-63; árvore B1 (secção 3.8.2) |
| **Cenário** | Cerca de 40 % das máquinas de diálise e os controladores de água de Faro não suportam TLS e correm sistemas sem suporte (PR-02). Um atacante com acesso à rede da clínica (técnico externo, equipamento ligado a uma tomada de rede ou posto administrativo comprometido) entra num destes equipamentos com as credenciais de manutenção, fixas e conhecidas, ou explorando o sistema operativo, que já não é corrigido. Pode então alterar a telemetria e os alarmes que viajam sem cifra (F02, F03), incluindo os valores da água, ou usar o equipamento como ponto de apoio para atacar o resto da rede (início dos cenários R-08 e R-10). |
| **Conceito da UC** | Fronteiras de confiança e segmentação (defesa em profundidade); controlos compensatórios para dispositivos que não podem ser atualizados (IEC 80001-1); segurança de dispositivos IoT (aula de Cloud e IoT) |
| **Vetor CVSS v4.0** | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:H/IR:H/AR:H/MSI:S/MSA:S/S:P` |
| **Pontuação** | CVSS-B 9,4 → **CVSS-BTE 9,4 (Crítica)**, calculadora oficial FIRST |
| **Justificação do vetor** | AV:A: o atacante tem de estar na rede da clínica. AT:N / PR:N: as credenciais de manutenção são conhecidas; não precisa de condições especiais nem de conta própria. VC/VI/VA:H: controla o equipamento e os dados que envia. SC/SI/SA:H: a partir dele atinge outros sistemas da rede. MSI:S / MSA:S e S:P: valores de água ou alarmes falsificados podem causar dano físico a vários doentes ao mesmo tempo. E:P: técnicas públicas para sistemas sem suporte, sem ataque real conhecido contra esta rede. CR/IR/AR:H: dados de saúde e funções de segurança do doente. |
| **Impacto clínico** | Pelos PR-03 e PR-04: ≈ 673 sessões/dia na rede (210 000 ÷ 312, como no R-01); ≈ 40 % em máquinas legadas → ≈ 270 sessões/dia expostas. Os controladores de água de Faro abastecem todas as sessões de Faro: uma falha na água afeta vários doentes ao mesmo tempo (Estudo Preliminar, 1.2). Impacto 5. |
| **Probabilidade × impacto inerentes** | P = 4 × I = 5 → **20** (crítico) |
| **Tratamento (Fase 4)** | REQ-CLD-01 (isolamento dos equipamentos legados; eliminatório); REQ-LOG-03 (IDS passivo); REQ-APP-04 (componentes não usados e credenciais de origem no gateway); REQ-APP-03 (teste de intrusão; eliminatório); REQ-COM-01 e REQ-COM-03 (Letícia); REQ-DST-05 (Letícia); REQ-REG-03 (Juliana) |
| **Probabilidade × impacto residuais** | P = 2 × I = 4 → **8** (médio) |

---

### R-05: Vulnerabilidade conhecida do Kafka 3.5.x explorada através de um produtor autenticado

| Campo | Conteúdo |
|---|---|
| **Dona** | Joana Ribeiro |
| **Origem** | AM-18 (P3 Kafka); ligado ao AM-13 e à árvore B1 (ramo D, gateway ou nó de borda comprometido) |
| **Cenário** | O Kafka 3.5.x (PR-07) é uma série antiga com vulnerabilidades publicadas no próprio Kafka e nas bibliotecas que traz. Um atacante compromete um nó de borda numa clínica, por exemplo a partir de um equipamento legado (R-04). Com o certificado válido desse nó, envia para o barramento lotes preparados para explorar uma dessas vulnerabilidades e consegue executar código no broker (AM-18). A partir daí pode alterar ou apagar a telemetria e os alarmes que seguem para a central de monitorização, a IA e o arquivo, ler a telemetria identificada de todas as unidades ou parar o barramento, que é único e central. |
| **Conceito da UC** | Gestão de vulnerabilidades na cadeia de fornecimento (SBOM, VEX, CRA); defesa em profundidade (um produtor autenticado não é necessariamente confiável); disponibilidade de um componente central (replicação e tolerância a falhas) |
| **Vetor CVSS v4.0** | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:H/SA:H/E:P/CR:H/IR:H/AR:H` |
| **Pontuação** | CVSS-B 8,9 → **CVSS-BTE 7,4 (Alta)**, calculadora oficial FIRST |
| **Justificação do vetor** | AV:N: o broker recebe dados pela rede a partir das unidades. AT:P: exige uma vulnerabilidade explorável na versão instalada e o controlo de um produtor. PR:L: precisa do certificado de um nó de borda (identidade normal, não de administração). VC:H: acesso à telemetria identificada de todas as unidades (art. 9.º). VI:H: com execução de código no broker, o atacante altera as mensagens (AM-18). VA:H: pode parar o barramento. SI:H: a central, a IA e o arquivo recebem dados alterados. SA:H: deixam de receber dados. SC:N: os sistemas seguintes não expõem dados adicionais. SI sem MSI:S: os alarmes continuam locais nas unidades (secção 2.8). E:P: vulnerabilidades públicas, sem ataque real conhecido contra esta rede. CR:H, IR:H, AR:H: dados de saúde, integridade e disponibilidade da supervisão central. |
| **Impacto clínico** | Pelos PR-03 e PR-04: ≈ 673 sessões/dia em ≈ 250 máquinas. Com o broker comprometido, a supervisão central e a previsão de hipotensão da IA de todas as unidades ficam paradas ou passam a receber dados alterados; as sessões continuam com alarmes locais. A telemetria identificada de centenas de doentes fica exposta. Impacto 4. |
| **Probabilidade × impacto inerentes** | P = 3 × I = 4 → **12** (alto) |
| **Tratamento (Fase 4)** | REQ-REG-01 (SBOM, Juliana); cláusulas de correção por gravidade e por KEV (Estágio 6, a partir da componente SBOM); REQ-APP-01 (SAST e DAST antes de cada versão); REQ-APP-03 (teste de intrusão); REQ-APP-04 (componentes não usados); REQ-CLD-03 (atualizações assinadas nos nós de borda); REQ-LOG-03 (IDS); REQ-COM-01 e REQ-COM-03 (mTLS e revogação, Letícia); REQ-DST-03 (replicação, Letícia) |
| **Probabilidade × impacto residuais** | P = 2 × I = 3 → **6** (médio) |

---

### R-06: Registos de segurança apagados ou alterados para esconder um ataque

| Campo | Conteúdo |
|---|---|
| **Dona** | Joana Ribeiro |
| **Origem** | AM-44 (P8 SIEM e D5 registos de auditoria, categoria T); AM-43 (fonte falsa de eventos); fluxo F14 (T: eventos apagados em trânsito; D: eventos retidos no nó de borda durante a partição) |
| **Cenário** | Depois de entrar num sistema (por exemplo, um nó de borda a partir de um equipamento legado, R-04, ou um servidor da ULS com uma credencial roubada, R-10), o atacante obtém privilégios de administração nesse sistema. Antes de agir, apaga ou altera os registos locais e envia eventos falsos, para que o SIEM não receba sinais do ataque. Em Faro, durante uma partição (até 72 h na carta C2), os registos ficam retidos no nó de borda até a ligação voltar (secção 2.8), o que dá ao atacante uma janela para os alterar antes de chegarem ao SIEM. Sem registos fiáveis, a ULS não deteta o ataque a tempo e não consegue reconstruir a ordem dos acontecimentos para cumprir as notificações ao CNCS e à CNPD. |
| **Conceito da UC** | Logging e monitorização: integridade e separação dos registos, encadeamento por hash, sincronização de relógios entre locais; modelo de consistência eventual, só de acrescento, dos registos de auditoria (secção 2.8); modelo Biba para o repositório D5 (secção 4.3) |
| **Vetor CVSS v4.0** | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:L/VI:H/VA:H/SC:N/SI:H/SA:L/E:A/CR:M/IR:H/AR:H` |
| **Pontuação** | CVSS-B 8,4 → **CVSS-BTE 8,3 (Alta)**, calculadora oficial FIRST |
| **Justificação do vetor** | AV:N: a administração dos sistemas faz-se pela rede. PR:H: o atacante já tem privilégios de administração no sistema onde estão os registos. VC:L: os registos têm alguns dados pessoais (art. 9.º limitado). VI:H / VA:H: os registos do sistema afetado são alterados ou apagados. SI:H: a integridade do SIEM (sistema subsequente) fica comprometida com eventos falsos ou em falta. SA:L: o SIEM continua a funcionar, mas sem a informação do ataque. E:A: a remoção de indícios é uma técnica usada ativamente em ataques reais (MITRE ATT&CK T1070, Indicator Removal). IR:H, AR:H: os registos são a prova para a análise forense e para as notificações obrigatórias. CR:M: a confidencialidade dos registos não é o foco deste risco. |
| **Impacto clínico** | Sem dano físico direto. Um ataque que esconda os registos pode continuar sem ser detetado: falsificação de telemetria (R-04), alteração de prescrições (R-08) ou exfiltração de dados dos ≈ 1 350 doentes da rede (PR-03). A ULS deixa de conseguir cumprir com rigor os prazos de notificação ao CNCS (notificação inicial em 24 h, fim do impacto em 24 h, relatório final em 30 dias úteis após o fim do impacto, DL 125/2025) e à CNPD (72 h, RGPD art. 33.º). Impacto 4 (exposição de centenas de doentes por um ataque que continua sem ser detetado). |
| **Probabilidade × impacto inerentes** | P = 4 × I = 4 → **16** (alto) |
| **Tratamento (Fase 4)** | REQ-LOG-02 (registos à prova de alteração; eliminatório); REQ-LOG-01 (recolha centralizada com NTP autenticado e números de sequência, incluindo o modo isolado); REQ-LOG-04 (comportamento anómalo de contas privilegiadas); REQ-ACC-04 (PAM, Letícia); REQ-ACC-01 (MFA, Letícia) |
| **Probabilidade × impacto residuais** | P = 2 × I = 3 → **6** (médio) |

---

### R-07: Sensor de água falsificado ou avariado reporta valores normais (falha bizantina)

| Campo | Conteúdo |
|---|---|
| **Dona** | Joana Ribeiro |
| **Origem** | AM-63 (E2 sensores de água; fluxo F03); ligado ao ramo A4 da árvore B1 e ao PR-02 (controladores de água legados de Faro) |
| **Cenário** | Um sensor de condutividade ou de cloro total na saída do tratamento de água, ou o controlador legado de Faro (carta B1), passa a reportar valores normais quando a água está fora dos limites da ISO 23500, por avaria ou por adulteração. O alarme local não dispara e a central também não deteta o problema. A água fora dos limites é usada na preparação do dialisado de todas as sessões dessa unidade até à próxima análise laboratorial. |
| **Conceito da UC** | Falhas bizantinas (um componente que não para, mas envia valores errados) e tolerância por redundância e votação, em vez de consenso bizantino completo (secção 2.11); segurança de dispositivos IoT (aula de Cloud e IoT) |
| **Vetor CVSS v4.0** | `CVSS:4.0/AV:A/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:H/SA:N/E:P/CR:L/IR:H/AR:H/MSI:S/S:P` |
| **Pontuação** | CVSS-B 7,0 → **CVSS-BTE 7,1 (Alta)**, calculadora oficial FIRST |
| **Justificação do vetor** | AV:A: a adulteração exige acesso ao segmento da clínica. AT:P: exige um sensor sem redundância ou que os dois sensores falhem da mesma forma. PR:N: os controladores legados não exigem autenticação (carta B1). VI:H: o valor reportado é falso. SI:H / MSI:S: a água usada no dialisado pode causar dano físico aos doentes. VC:N / VA:N: o sistema continua a funcionar e não há fuga de dados. E:P: técnicas conhecidas, sem ataque real contra esta rede. IR:H, AR:H: a integridade e a disponibilidade dos valores da água são críticas; CR:L: os valores da água não são dados pessoais. S:P: consequência possível para a segurança do doente. |
| **Impacto clínico** | Os controladores de água abastecem todas as máquinas de uma unidade. Faro tem 100 das ≈ 250 máquinas da rede (PR-04), ou seja ≈ 40 % das ≈ 673 sessões/dia (PR-03, como no R-01): ≈ 270 sessões/dia. Água fora dos limites da ISO 23500 (cloraminas, contaminação, condutividade errada) afeta vários doentes ao mesmo tempo (Estudo Preliminar, 1.2). Impacto 5 (risco de dano grave a vários doentes). |
| **Probabilidade × impacto inerentes** | P = 3 × I = 5 → **15** (alto) |
| **Tratamento (Fase 4)** | REQ-DST-05 (pelo menos 2 sensores independentes e alarme por divergência ou por valores parados, Letícia); verificação de plausibilidade no nó de borda (secção 2.11); REQ-CLD-01 (isolamento do segmento dos equipamentos legados); REQ-LOG-03 (IDS passivo no segmento); análises laboratoriais periódicas da água (ISO 23500) |
| **Probabilidade × impacto residuais** | P = 1 × I = 5 → **5** (médio) |

---

### R-08: Prescrição de diálise alterada em trânsito (man-in-the-middle)

| Campo                             | Conteúdo                                                                                                                                                                                                                                                                                                                                                                                                                                |
|-----------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Dona                              | Juliana Rocha (domínio: criptografia aplicada e gestão de chaves)                                                                                                                                                                                                                                                                                                                                                                       |
| Origem                            | AM-20 (P4 plataforma de integração), AM-48 (D1 cache local); ameaça T sobre o fluxo F09                                                                                                                                                                                                                                                                                                                                                 |
| Cenário                           | O nefrologista da ULS emite a prescrição de um doente, que segue para a unidade pelo fluxo F09. Um atacante com acesso à rede da clínica coloca-se no meio da comunicação (por exemplo, a partir de um equipamento legado da carta B1). Altera o peso seco, a duração da sessão ou o potássio do banho antes de a prescrição chegar. Sem assinatura do prescritor verificada pela unidade, a alteração passa para a máquina de diálise. |
| Conceito da UC                    | Integridade e assinaturas digitais (Criptografia aplicada); ataque man-in-the-middle (Comunicações seguras); não-repúdio na fronteira público–privado TB2.                                                                                                                                                                                                                                                                              |
| Vetor CVSS v4.0                   | CVSS:4.0/AV:A/AC:L/AT:P/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:H/SA:N/E:P/CR:M/IR:H/AR:M/MSI:S/S:P                                                                                                                                                                                                                                                                                                                                            |
| Pontuação                         | CVSS-B 7,0 → CVSS-BTE 7,1 (Alta), calculadora oficial FIRST                                                                                                                                                                                                                                                                                                                                                                             |
| Justificação do vetor             | AV:A: o atacante tem de estar na rede da clínica. AT:P: tem de se colocar no meio da comunicação. PR:N: não precisa de conta. VI:H / SI:H / MSI:S: a alteração chega à máquina e ao doente. E:P: as técnicas de MitM são públicas, sem ataque real conhecido a este sistema. IR:H: na prescrição importa sobretudo a integridade. S:P: não altera a nota, por isso o impacto clínico é estimado à parte.                                |
| Impacto clínico                   | Faro tem 100 das ≈ 250 máquinas da rede (PR-04), ou seja ≈ 40 % das ≈ 673 sessões/dia (PR-03): ≈ 270 sessões por dia. Um atacante na rede da CDS pode alterar as prescrições enviadas nesse dia. Peso seco errado causa hipotensão grave (ultrafiltração excessiva) ou edema pulmonar (insuficiente); duração encurtada causa subdiálise e risco de hipercaliemia. Impacto 4 (dano reversível, potencialmente grave).                                                                     |
| Probabilidade × impacto inerentes | P = 3 (redes planas das clínicas e equipamentos legados, carta B1) × I = 4 → 12 (alto)                                                                                                                                                                                                                                                                                                                                                  |
| Tratamento (Fase 4)               | REQ-CRY-04 (eliminatório): assinatura ECDSA P-256 + SHA-256 do prescritor, rejeição de assinatura inválida. REQ-DST-01 (Letícia): versão crescente contra repetição. REQ-COM-01 e REQ-COM-02 (Letícia): TLS 1.3 mútuo e IPsec entre locais.                                                                                                                                                                                             |
| Probabilidade × impacto residuais | P = 1 × I = 2 → 2 (baixo): a prescrição alterada é rejeitada; fica só o atraso até o médico a reenviar.                                                                                                                                                                                                                                                                                                                                 |

---

### R-09: Insider privilegiado que exfiltra dados durante semanas

| Campo                             | Conteúdo                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|-----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Dona                              | Juliana Rocha (domínio: criptografia aplicada e gestão de chaves); what-if w = 5                                                                                                                                                                                                                                                                                                                                                                                                     |
| Origem                            | AM-47 (analista do SIEM com escrita nos registos), AM-53 (exportação em massa de registos clínicos), AM-60 (chave de cifra acessível); toca a AM-44 (apagamento de registos, R-06)                                                                                                                                                                                                                                                                              |
| Cenário                           | Um administrador do fornecedor tem acesso legítimo aos servidores da ULS. Copia as chaves de cifra e exporta dados de doentes aos poucos, durante semanas, para não ser notado. Para escapar à monitorização, altera ou apaga os registos e os alertas que o denunciariam. Com as chaves, consegue também decifrar as cópias de segurança e os dados na cloud.                                                                                                                       |
| Conceito da UC                    | Guarda das chaves e separação de funções (Criptografia aplicada; HSM FIPS 140-3); privilégio mínimo e gestão de acessos privilegiados (Controlo de acesso); integridade dos registos (Logging).                                                                                                                                                                                                                                                                                      |
| Vetor CVSS v4.0                   | CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:N/VA:N/SC:H/SI:H/SA:N/E:P/CR:H/IR:M/AR:M                                                                                                                                                                                                                                                                                                                                                                                                   |
| Pontuação                         | CVSS-B 8,3 → CVSS-BTE 7,0 (Alta), calculadora oficial FIRST                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Justificação do vetor             | AV:N: administração remota. PR:H: o atacante já é administrador. VC:H / SC:H: com as chaves decifra também as cópias e a cloud. SI:H: o cenário (carta C, opção 5) diz que escapa à monitorização, o que obriga a alterar a plataforma de registos; sem SI:H a nota baixava para 6,8. E:P: técnica conhecida, sem uso real conhecido contra este sistema. CR:H: a confidencialidade é o que mais importa. A nota completa é menor do que a base porque E:P e IR/AR médios a reduzem. |
| Impacto clínico                   | Sem dano físico direto. Ficam expostos os dados de saúde de ≈ 1 350 doentes (PR-03), categoria especial do art. 9.º do RGPD. Obriga a notificar a CNPD em 72 h (RGPD art. 33.º) e, sendo incidente significativo, o CNCS (notificação inicial em 24 h, fim do impacto em 24 h, relatório final em 30 dias úteis após o fim do impacto, DL 125/2025). Impacto 5 (exposição de todos os doentes da rede).                                                                                                                                                                                   |
| Probabilidade × impacto inerentes | P = 3 (possível: uma vez em 1 a 3 anos) × I = 5 → 15 (alto)                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Tratamento (Fase 4)               | REQ-CRY-02 (eliminatório): chaves mestras em HSM, não exportáveis em claro. REQ-CRY-03: rotação de chaves. REQ-ACC-04 (Letícia): PAM com aprovação de segunda pessoa e sessões gravadas. REQ-ACC-01 (Letícia): MFA resistente a phishing. LOG-02 e LOG-04 (Joana): registos à prova de alteração e deteção de comportamento anómalo.                                                                                                                                                 |
| Probabilidade × impacto residuais | P = 2 × I = 4 → 8 (médio): as chaves não saem do HSM e cada sessão de administração fica gravada, mas um administrador ainda pode ler dados pela aplicação até ser detetado. É um risco que atravessa domínios.                                                                                                                                                                                                                                                                      |

---

### R-10: Ransomware que apaga também as cópias de segurança

| Campo                             | Conteúdo                                                                                                                                                                                                                                                                                                                                                                       |
|-----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Dona                              | Juliana Rocha (domínio: resiliência, DR e gestão de segurança)                                                                                                                                                                                                                                                                                                                 |
| Origem                            | AM-51 (ransomware cifra o repositório D3), AM-59 (atacante com credenciais cloud apaga as cópias D6), AM-61 (restauro mais lento do que o RTO)                                                                                                                                                                                                                                 |
| Cenário                           | Um atacante entra na rede com uma credencial roubada, por exemplo a de um técnico de uma clínica. Escala privilégios e procura as cópias de segurança. Apaga primeiro as cópias ligadas e as da cloud, para impedir a recuperação. Depois cifra o repositório central de sessões e os servidores da ULS e pede resgate.                                                        |
| Conceito da UC                    | Estratégia de cópias 3-2-1-1-0 com cópia imutável ou fora de linha; RTO e RPO; plano de recuperação de desastres testado (Planos de segurança e DR).                                                                                                                                                                                                                           |
| Vetor CVSS v4.0                   | CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:A/CR:H/IR:H/AR:H/MSA:S/S:P                                                                                                                                                                                                                                                                                   |
| Pontuação                         | CVSS-B 9,4 → CVSS-BTE 9,8 (Crítica), calculadora oficial FIRST                                                                                                                                                                                                                                                                                                                 |
| Justificação do vetor             | PR:L: usa a conta de um utilizador normal. VC/VI/VA:H: lê, cifra e torna tudo indisponível. SC/SI/SA:H: atinge também as cópias e os sistemas ligados. E:A: o ransomware contra serviços de saúde é usado ativamente (por exemplo, o ataque de *ransomware* Conti ao serviço nacional de saúde da Irlanda, HSE, em maio de 2021, que parou os sistemas informáticos dos hospitais durante semanas). MSA:S: sem o sistema central, as prescrições podem não chegar e as sessões atrasam-se. |
| Impacto clínico                   | Toda a rede: ≈ 1 350 doentes e ≈ 673 sessões por dia (PR-03). Um doente em hemodiálise não pode falhar mais de 2 ou 3 dias seguidos sem risco grave (sobrecarga de volume, hipercaliemia). Impacto 5.                                                                                                                                                                          |
| Probabilidade × impacto inerentes | P = 4 (provável: o ransomware é a ameaça mais frequente no setor da saúde) × I = 5 → 20 (crítico)                                                                                                                                                                                                                                                                              |
| Tratamento (Fase 4)               | REQ-RES-03: cópia imutável durante 90 dias. REQ-RES-02 (eliminatório): RTO ≤ 4 h, RPO ≤ 15 min. REQ-RES-01 (eliminatório): unidades autónomas durante 72 h. REQ-RES-04: teste de DR semestral. REQ-CRY-02: chaves fora do alcance do atacante. REQ-ACC-01 e REQ-ACC-04 (Letícia): MFA e PAM.                                                                                   |
| Probabilidade × impacto residuais | P = 3 × I = 2 → 6 (médio): o ataque continua possível, mas as unidades continuam a dializar em modo isolado e a ULS recupera em ≤ 4 h a partir da cópia imutável.                                                                                                                                                                                                              |

## 3.8 Árvores de ataque e de falha

### 3.8.1 Árvore de falhas da carta C2 (Juliana Rocha)

Num apagão de 72 h em Faro, a clínica deixa de conseguir tratar os
doentes se qualquer um dos quatro ramos falhar. Nos ramos A, C e D
(porta E), o evento causado pela C2 acontece de certeza, por isso só o
evento a amarelo ou verde desse ramo impede a falha; o ramo B (porta OU) é o mais
frágil.

![Árvore de falhas da carta C2](../../anexos/diagramas/arvore-C2.png)

*Figura 3.1: Árvore de falhas da carta C2 (4 ramos, 8 eventos básicos). Autora: Juliana Rocha. Ficheiro editável: `anexos/diagramas/arvore-C2.drawio`.*

| Evento básico                     | Proteção na especificação                         | Ação                                                                          |
|-----------------------------------|---------------------------------------------------|-------------------------------------------------------------------------------|
| Gerador ou UPS não chega às 72 h  | Pressuposto PR-08 (responsabilidade das clínicas) | Cláusula no Estágio 6: gerador com combustível para 72 h, testado mensalmente |
| Osmose inversa sem energia        | Pressuposto PR-08                                 | Mesma cláusula: o gerador alimenta também o tratamento de água                |
| Sensores de água sem alarme local | REQ-DST-05 (Letícia): alarme local mesmo sem ligação ao Porto | Parcialmente coberto; o Estágio 6 garante a alimentação elétrica do alarme |
| Sem cópia local das prescrições   | RES-01                                            | Coberto                                                                       |
| Sem canal de emergência           | Nenhuma                                           | Cláusula no Estágio 6: canal alternativo (ex.: telefone por satélite)         |

Nota clínica: com 3 sessões por semana, cada doente arrisca falhar pelo
menos uma sessão num apagão de 72 h, por isso a clínica tem de continuar
a dializar e não pode esperar que a rede volte.

### 3.8.2 Árvore de ataque da carta B1 (Joana Ribeiro)

Topo: comprometer o tratamento ou a rede de uma clínica através de uma máquina de diálise ou de um controlador de água legado (carta B1). A árvore descreve a situação atual (risco inerente); a coluna "Proteção" indica as cláusulas que reduzem cada evento (risco residual). O ramo B é o ponto de entrada dos riscos R-08 e R-10.

![Árvore de ataque da carta B1](../../anexos/diagramas/arvore_B1.drawio.png)

*Figura 3.2: Árvore de ataque da carta B1 (4 ramos). Autora: Joana Ribeiro. Ficheiro editável: `anexos/diagramas/arvore-B1-3.drawio`.*

| Ramo (porta) | Evento básico | Ameaça (STRIDE) | Proteção na especificação | Ação / requisito | Estado |
|---|---|---|---|---|---|
| A. Falsificar ou alterar telemetria/alarmes (E) | A1 Acesso ao segmento TB1 (físico ou rede plana) | AM-01 | Segmentação TB1; gateway S1 como único ponto de passagem (secção 2.4) | REQ-CLD-01 (isolamento e ligação ponto-a-ponto) | Coberto |
| A. Falsificar ou alterar telemetria/alarmes (E) | A2 F02 sem cifra nem autenticação (facto da carta B1) | AM-02 | Não corrigível na máquina; REQ-COM-01 excetua F01–F03 | Controlo compensatório: isolamento físico e lógico (REQ-CLD-01) | Causado pela carta B1 |
| A. Falsificar ou alterar telemetria/alarmes (E) | A3 Equipamento falso ou alteração em trânsito | AM-01, AM-02 | Plausibilidade no nó de borda (secção 2.11); identidade do gateway | REQ-LOG-03 (IDS passivo); certificados dos gateways (REQ-COM-03, Letícia) | Coberto |
| A. Falsificar ou alterar telemetria/alarmes (E) | A4 Valores de sensor ou controlador de água falsificados (F03) | AM-63 | Sensores redundantes e votação (REQ-DST-05, Letícia); plausibilidade (secção 2.11) | Coberto pelo REQ-DST-05; risco dedicado R-07 | Coberto |
| B. Usar a máquina para entrar na rede (E) | B1a Credenciais de manutenção fixas (porta OU com B1b) | AM-06 | Nenhuma na máquina (não alteráveis) | Isolamento (REQ-CLD-01); deteção (REQ-LOG-03); dossiê IEC 80001-1 (REQ-REG-03, Juliana) | Causado pela carta B1 |
| B. Usar a máquina para entrar na rede (E) | B1b Exploração do SO sem suporte | AM-06 | Nenhuma na máquina (fabricante não corrige) | Isolamento (REQ-CLD-01); deteção (REQ-LOG-03) | Causado pela carta B1 |
| B. Usar a máquina para entrar na rede (E) | B2 Saltar do segmento para a rede da clínica | AM-06 | Gateway é o único elemento que fala com a máquina | REQ-CLD-01 | Coberto |
| C. Ler dados de saúde em claro (E) | C1 Acesso ao segmento TB1 | AM-04 | Segmentação TB1 | REQ-CLD-01 | Coberto |
| C. Ler dados de saúde em claro (E) | C2 F02 sem cifra (facto da carta B1) | AM-04 | Não corrigível na máquina | Isolamento (REQ-CLD-01) | Causado pela carta B1 |
| D. Comprometer o gateway S1 (OU) | D1 Vulnerabilidade no software do gateway | AM-68 | TLS 1.3 mútuo e certificados (REQ-COM-01 e 03, Letícia) | REQ-APP-04 (componentes não usados); REQ-APP-03 (teste de intrusão) | Coberto |
| D. Comprometer o gateway S1 (OU) | D2 Atualização de firmware maliciosa | AM-69 | Nenhuma por agora | REQ-CLD-03 (só atualizações assinadas) | Coberto |


## 3.9 Escala de probabilidade (para as matrizes da parte 3)

| Nível | Probabilidade |
|---|---|
| 1 | Rara: menos de uma vez em 10 anos |
| 2 | Improvável: uma vez em 3 a 10 anos |
| 3 | Possível: uma vez em 1 a 3 anos |
| 4 | Provável: uma ou mais vezes por ano |
| 5 | Quase certa: várias vezes por ano |

Classificação do produto P × I: **1–4 baixo**, **5–9 médio**, **10–16 alto**, **20–25 crítico**.

## 3.10 Registo consolidado e matrizes de risco

### 3.10.1 Os 10 riscos

| ID | Risco | Dona | CVSS-BTE | P × I inerente | P × I residual | Principais requisitos |
|---|---|---|---|---|---|---|
| R-01 | Versão antiga da prescrição usada ou repetida durante uma partição | Letícia | 7,0 Alta | 4 × 4 = **16** alto | 2 × 3 = **6** médio | REQ-DST-01, DST-02, DST-04; CRY-04 |
| R-02 | Exposição de dados na plataforma FHIR (*scopes* OAuth largos / BOLA) | Letícia | 7,0 Alta | 3 × 5 = **15** alto | 1 × 5 = **5** médio | REQ-ACC-02, ACC-01, COM-01 |
| R-03 | Acesso MyHealth@EU com identidade mal verificada | Letícia | 7,3 Alta | 3 × 4 = **12** alto | 1 × 4 = **4** baixo | REQ-COM-04, COM-01, COM-03; REG-04 |
| R-04 | Equipamento legado usado para alterar dados ou entrar na rede (B1) | Joana | 9,4 Crítica | 4 × 5 = **20** crítico | 2 × 4 = **8** médio | REQ-CLD-01, LOG-03, APP-03, APP-04 |
| R-05 | Vulnerabilidade do Kafka 3.5.x explorada por um produtor autenticado | Joana | 7,4 Alta | 3 × 4 = **12** alto | 2 × 3 = **6** médio | REQ-REG-01, APP-01, CLD-03; DST-03 |
| R-06 | Registos de segurança apagados ou alterados | Joana | 8,3 Alta | 4 × 4 = **16** alto | 2 × 3 = **6** médio | REQ-LOG-02, LOG-01, LOG-04; ACC-04 |
| R-07 | Sensor de água falsificado ou avariado (falha bizantina) | Joana | 7,1 Alta | 3 × 5 = **15** alto | 1 × 5 = **5** médio | REQ-DST-05, CLD-01, LOG-03 |
| R-08 | Prescrição alterada em trânsito (*man-in-the-middle*) | Juliana | 7,1 Alta | 3 × 4 = **12** alto | 1 × 2 = **2** baixo | REQ-CRY-04, DST-01, COM-01 |
| R-09 | *Insider* privilegiado que exfiltra dados | Juliana | 7,0 Alta | 3 × 5 = **15** alto | 2 × 4 = **8** médio | REQ-CRY-02, ACC-04, ACC-01, LOG-02, LOG-04 |
| R-10 | *Ransomware* que apaga também as cópias de segurança | Juliana | 9,8 Crítica | 4 × 5 = **20** crítico | 3 × 2 = **6** médio | REQ-RES-01 a 04, CRY-02, ACC-04 |

Todos os riscos têm CVSS-BTE ≥ 7,0 (alto ou crítico), como exige o enunciado. As pontuações foram calculadas na calculadora oficial FIRST CVSS v4.0 pelas donas de cada risco e conferidas na consolidação.

### 3.10.2 Matrizes inerente e residual

![Matrizes de risco inerente e residual](../../anexos/diagramas/matrizes-risco.png)

*Figura 3.3: Matrizes de risco probabilidade × impacto, antes (inerente) e depois (residual) de o adjudicatário cumprir os requisitos da Fase 4. Escalas das secções 3.7.1 e 3.9.*

### 3.10.3 Leitura das matrizes

- **Antes dos requisitos**, todos os riscos estão na zona alta ou crítica. Os dois críticos são o **R-04** (máquinas legadas da carta B1) e o **R-10** (*ransomware*): são também os pontos de entrada de vários outros cenários (o R-04 é o primeiro passo do R-05, do R-06 e do R-08).
- **Depois dos requisitos**, nenhum risco fica alto ou crítico: 8 ficam médios e 2 baixos (R-03 e R-08). A descida faz-se sobretudo pela **probabilidade**; o impacto só baixa quando a arquitetura limita o próprio dano (R-01, R-08 e R-10: a unidade continua a tratar doentes ou rejeita a prescrição errada).
- **Riscos residuais que a ULS aceita conscientemente:**
  - **R-02 e R-07** mantêm impacto 5: uma falha nestes pontos continua a ser grave, mesmo que rara. Por isso têm testes próprios na Fase 5 (R-02: IO-07 e TA-ACC-02; R-07: FO-08 e TA-DST-05) e verificação periódica.
  - **R-04** não desce mais porque as máquinas da carta B1 não são substituídas durante o contrato (PR-02): os controlos são compensatórios (isolamento e deteção), não corrigem a máquina.
  - **R-09** continua médio porque um administrador pode ler dados pela aplicação até ser detetado; depende de três domínios (criptografia, controlo de acesso e registos).
  - **R-10** baixa o impacto (de 5 para 2) graças à autonomia das unidades e à cópia imutável, mas a probabilidade continua 3: o *ransomware* é a ameaça mais frequente no setor da saúde.
