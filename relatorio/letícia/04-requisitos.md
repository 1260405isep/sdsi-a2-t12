# 4. Cláusulas Técnicas (Catálogo de Requisitos)

> **Versão final** — 39 requisitos, 12 eliminatórios: Letícia Alves 14 (COM, ACC, DST), Juliana Rocha 14 (CRY, PET, RES, REG), Joana Ribeiro 11 (APP, LOG, CLD).
> O catálogo completo vai em anexo como folha de cálculo (`anexos/Catalogo_Requisitos_T12.xlsx`). O relatório só mostra o resumo por domínio e os requisitos mais importantes.

## 4.1 Regras de escrita (comuns às três autoras)

1. **Atómico e testável:** um requisito, uma afirmação verificável, escrita com "deve". São proibidas palavras como "adequado", "robusto", "estado da arte" ou "conforme apropriado", a não ser que sejam quantificadas.
2. **Neutro quanto a fornecedores:** só se usam normas ou desempenho. Uma marca só aparece excecionalmente e seguida de "ou equivalente" (art. 49.º do CCP).
3. **Rastreável:** para trás, a pelo menos um risco (R-xx), ameaça (AM-xx), norma legal ou necessidade clínica; para a frente, a pelo menos um teste de aceitação (TA-xxx, Fase 5).
4. **Com responsável:** a autora que o escreveu e o defende na oral.
5. **Proporcional:** cada requisito eliminatório tem uma justificação; exigências que restrinjam a concorrência sem motivo são um erro.

**Eliminatório:** a proposta que não o cumpra é excluída. **Avaliado:** alimenta os critérios de adjudicação.

## 4.2 Cobertura dos domínios (mínimos para 3 estudantes)

| Domínio | Mínimo | Responsável | Requisitos | Eliminatórios |
|---|---|---|---|---|
| Comunicações seguras | 4 | Letícia | REQ-COM-01 a 04 | COM-01 |
| Criptografia aplicada e gestão de chaves | 5 | Juliana | REQ-CRY-01 a 05 | CRY-01, CRY-02, CRY-04 |
| Tecnologias de proteção da privacidade | 1 | Juliana | REQ-PET-01 | — |
| Controlo de acesso e autenticação | 4 | Letícia | REQ-ACC-01 a 04 | ACC-01 |
| Segurança aplicacional | 4 | Joana | REQ-APP-01 a 04 | APP-03 |
| Logging, monitorização e deteção de intrusões | 4 | Joana | REQ-LOG-01 a 04 | LOG-02 |
| Propriedades de sistemas distribuídos | 4 | Letícia | REQ-DST-01 a 06 | DST-01 |
| Resiliência, DR e gestão de segurança | 4 | Juliana | REQ-RES-01 a 04 | RES-01, RES-02 |
| Cloud e IoT | 3 | Joana | REQ-CLD-01 a 03 | CLD-01 |
| Regulatório e cadeia de fornecimento | 3 | Juliana | REQ-REG-01 a 04 | REG-02 |
| **Total** | **mín. 36** | | **39** | **12** (mín. 9) |

Os domínios de comunicações seguras, controlo de acesso e sistemas distribuídos têm 14 requisitos (2 acima do mínimo). Os exemplos do enunciado (REQ-COM-004 e REQ-DST-012) **não foram reutilizados**: os requisitos parecidos (COM-01, DST-02) têm âmbito, método de verificação e critérios próprios desta arquitetura. Os requisitos extra tratam as falhas bizantinas dos sensores de água, discutidas na secção 2.11 (REQ-DST-05), e a separação física das instâncias redundantes do centro de dados (REQ-DST-06).

## 4.3 Modelo de controlo de acesso por repositório

O enunciado obriga a indicar o modelo usado em cada repositório e porquê.

| Repositório | Modelo | Porquê |
|---|---|---|
| Plataforma FHIR (S4) e repositório de sessões (D3) | **RBAC + ABAC**: o perfil (médico, enfermeiro, administrativo) dá a permissão base; os atributos (entidade, relação terapêutica ativa, local, hora) decidem caso a caso | Uma clínica só pode ver os seus doentes (risco R-02). Só o RBAC não chega, porque o mesmo perfil existe nas três entidades. |
| Prescrições (sistema mestre da ULS) | **Clark-Wilson**: os dados só mudam através de transações bem formadas (prescrição assinada pelo nefrologista e versionada), há separação de funções (quem prescreve não é quem aplica na máquina) e tudo fica registado | O que importa nas prescrições é a **integridade**. O Clark-Wilson foi feito para integridade em contexto comercial/clínico. |
| Registos de auditoria (D5) | **Biba** (integridade): os sistemas só podem acrescentar registos; ninguém, nem os administradores, os altera; os auditores só leem | Um registo de auditoria só tem valor de prova se não puder ser alterado por quem tem menos confiança do que ele. |
| Cache local e réplica nas unidades (D1, D2) | **RBAC** local, com cache de credenciais por ≤ 72 h | Tem de funcionar sem ligação ao IdP central (carta C2). |
| Arquivo de telemetria (D4) e dados para a IA | **RBAC** só de leitura; a IA recebe apenas dados pseudonimizados | Os clínicos consultam tendências; a IA não precisa da identidade do doente. |
| Cópias de segurança (D6) | **RBAC com separação de funções**: quem faz cópias não as pode apagar; a imutabilidade é imposta pelo armazenamento | Proteção contra *ransomware* e contra o *insider* (R-09, R-10). |

**Nota:** o modelo Bell-LaPadula trata **confidencialidade** por níveis de classificação (uso militar). Não é usado aqui, porque o acesso clínico se decide pela necessidade de conhecer e pela relação terapêutica, não por níveis hierárquicos. Para integridade usam-se o Biba e o Clark-Wilson.

## 4.4 Requisitos de comunicações seguras, controlo de acesso e sistemas distribuídos

### Comunicações seguras

#### REQ-COM-01 (Eliminatório)

| Campo | Conteúdo |
|---|---|
| **Requisito** | Todo o tráfego de dados clínicos entre locais, com entidades externas e entre sistemas internos da ULS (fluxos F04, F05, F06, F07, F08, F09, F10, F10b, F11, F13, F14, F15 e F16) deve ser transportado em TLS 1.3 com autenticação mútua por certificados emitidos pela PKI da ULS (ou por PKI de confiança aceite pela ULS, no caso de entidades externas), usando apenas as cifras TLS_AES_256_GCM_SHA384, TLS_AES_128_GCM_SHA256 ou TLS_CHACHA20_POLY1305_SHA256. Excetuam-se os fluxos dentro do segmento isolado TB1 (F01 a F03: máquinas, incluindo as legadas da carta B1, e sensores de água), protegidos pela segmentação e pelo gateway S1. O mesmo se aplica ao tráfego interno do barramento de eventos S3 (entre *brokers* e entre *brokers* e controladores KRaft). |
| **Tipo** | Eliminatório |
| **Método de verificação** | Teste: varrimento da configuração TLS de cada serviço (testssl.sh ou equivalente) + tentativa de ligação, a partir de cada fronteira, sem certificado de cliente e com certificado de outra PKI |
| **Critério de aceitação** | 100 % dos serviços dos fluxos listados aceitam só TLS 1.3 e as 3 cifras indicadas, incluindo os *listeners* internos do S3 (entre *brokers* e com os controladores); 100 % das tentativas sem certificado válido da PKI aceite são recusadas |
| **Rastreia para (origem)** | R-03, R-08; AM-20; RGPD art. 32.º; DL 125/2025 (NIS2 art. 21.º); CVE-2024-56128 (análise VEX, componente prática) |
| **Teste de aceitação (Fase 5)** | TA-COM-01 |
| **Responsável** | Letícia Alves |
| **Justificação do caráter eliminatório** | Os dados de saúde (art. 9.º RGPD) atravessam a fronteira público–privado e a fronteira nacional. O TLS 1.3 é suportado por todos os produtos atuais, por isso a exigência não restringe a concorrência. |

#### REQ-COM-02 (Avaliado)

| Campo | Conteúdo |
|---|---|
| **Requisito** | Os túneis entre cada unidade (Coimbra, Faro) e o centro de dados da ULS devem usar IPsec com IKEv2, autenticação por certificados X.509 da PKI da ULS e AES-256-GCM (ou algoritmo AEAD equivalente com segurança ≥ 128 bits) e grupos Diffie-Hellman ≥ 3072 bits ou curvas elípticas ≥ 256 bits. |
| **Tipo** | Avaliado |
| **Método de verificação** | Inspeção da configuração + teste de negociação com parâmetros fracos |
| **Critério de aceitação** | 100 % dos túneis em IKEv2 com certificados; tentativas com IKEv1, chave pré-partilhada, 3DES ou DH < 3072 bits são recusadas |
| **Rastreia para (origem)** | R-08; AM-20; F05, F09, F10; RGPD art. 32.º |
| **Teste de aceitação (Fase 5)** | TA-COM-02 |
| **Responsável** | Letícia Alves |

#### REQ-COM-03 (Avaliado)

| Campo | Conteúdo |
|---|---|
| **Requisito** | Todos os certificados de máquina (gateways S1, nós de borda S2, brokers, servidores) devem ter validade ≤ 1 ano, ser emitidos e renovados automaticamente por protocolo normalizado (EST, RFC 7030, ACME, RFC 8555, ou equivalente), e cada serviço deve recusar certificados revogados, consultando OCSP ou CRL com informação de revogação com idade ≤ 24 h. |
| **Tipo** | Avaliado |
| **Método de verificação** | Demonstração: revogar o certificado de um gateway e de um nó de borda e tentar ligar; inspeção do inventário de certificados |
| **Critério de aceitação** | Ligação com certificado revogado recusada em ≤ 24 h (≤ 1 h com ligação ativa ao OCSP); 100 % dos certificados no inventário com alerta 30 dias antes de expirar |
| **Rastreia para (origem)** | AM-01, AM-37, AM-43; R-03 |
| **Teste de aceitação (Fase 5)** | TA-COM-03 |
| **Responsável** | Letícia Alves |

#### REQ-COM-04 (Avaliado)

| Campo | Conteúdo |
|---|---|
| **Requisito** | A troca do Patient Summary para diálise de férias (fluxo F15) deve usar a interface definida pelo Ponto de Contacto Nacional para a Saúde Digital, de acordo com as especificações MyHealth@EU em vigor, com TLS mútuo e registo assinado de cada pedido (quem pediu, Estado-Membro de origem, finalidade, data e hora, doente). |
| **Tipo** | Avaliado |
| **Método de verificação** | Relatório de testes de conformidade com o Ponto de Contacto Nacional + inspeção dos registos |
| **Critério de aceitação** | Aprovação nos testes de conformidade definidos pelo Ponto de Contacto Nacional (SPMS) antes da entrada em produção; 100 % dos pedidos de teste presentes no registo, com assinatura válida |
| **Rastreia para (origem)** | R-03; carta D1; AM-62, AM-67; EHDS |
| **Teste de aceitação (Fase 5)** | TA-COM-04 |
| **Responsável** | Letícia Alves |

### Controlo de acesso

#### REQ-ACC-01 (Eliminatório)

| Campo | Conteúdo |
|---|---|
| **Requisito** | Todo o acesso humano a dados clínicos e todo o acesso administrativo aos subsistemas S2 a S10 deve exigir autenticação multifator; nas contas privilegiadas e nos acessos remotos, o segundo fator deve ser resistente a phishing (FIDO2/WebAuthn ou equivalente). |
| **Tipo** | Eliminatório |
| **Método de verificação** | Teste: tentativa de entrada só com palavra-passe em todas as interfaces (web, API de administração, SSH, consola cloud) + inspeção da configuração do IdP |
| **Critério de aceitação** | 0 entradas bem-sucedidas só com palavra-passe; 100 % das contas privilegiadas com fator FIDO2/WebAuthn ou equivalente |
| **Rastreia para (origem)** | R-02, R-09, R-10; AM-25, AM-64; DL 125/2025 (NIS2 art. 21.º, n.º 2, al. j)) |
| **Teste de aceitação (Fase 5)** | TA-ACC-01 |
| **Responsável** | Letícia Alves |
| **Justificação do caráter eliminatório** | A autenticação multifator é uma medida exigida às entidades essenciais pelo regime de cibersegurança (NIS2). Está disponível em todos os produtos de mercado e não restringe a concorrência. |

#### REQ-ACC-02 (Avaliado)

| Campo | Conteúdo |
|---|---|
| **Requisito** | A plataforma FHIR (S4) deve aplicar controlo de acesso baseado em atributos (ABAC) em cada pedido, verificando, além do scope SMART on FHIR do token, que o doente do recurso pedido tem relação terapêutica ativa com a entidade e o profissional que fazem o pedido. |
| **Tipo** | Avaliado |
| **Método de verificação** | Teste: 200 pedidos com tokens válidos de uma clínica a recursos de doentes de outra entidade (alteração do identificador, pesquisa em massa) |
| **Critério de aceitação** | 100 % dos pedidos cruzados recusados (HTTP 403 ou 404) e registados no SIEM; 0 recursos de outra entidade devolvidos |
| **Rastreia para (origem)** | R-02; AM-22, AM-24; OWASP API Security Top 10 (API1); RGPD art. 25.º |
| **Teste de aceitação (Fase 5)** | TA-ACC-02 |
| **Responsável** | Letícia Alves |

#### REQ-ACC-03 (Avaliado)

| Campo | Conteúdo |
|---|---|
| **Requisito** | O sistema deve disponibilizar acesso de emergência (break-glass) que só é ativado com justificação escrita obrigatória, dá acesso apenas de leitura durante no máximo 4 h e envia alerta ao responsável de segurança e ao encarregado de proteção de dados em ≤ 5 min. |
| **Tipo** | Avaliado |
| **Método de verificação** | Demonstração: ativação do acesso de emergência numa unidade com e sem ligação ao Porto |
| **Critério de aceitação** | Ativação sem justificação recusada; acesso expira às 4 h; alerta recebido em ≤ 5 min (ou logo que a ligação volte, se a unidade estiver isolada) |
| **Rastreia para (origem)** | AM-39; necessidade clínica (emergência durante a sessão); RGPD art. 32.º |
| **Teste de aceitação (Fase 5)** | TA-ACC-03 |
| **Responsável** | Letícia Alves |

#### REQ-ACC-04 (Avaliado)

| Campo | Conteúdo |
|---|---|
| **Requisito** | Todas as contas de administração, da ULS e do fornecedor, devem ser nominativas e usadas apenas através de solução de gestão de acessos privilegiados (PAM) que conceda privilégios por período ≤ 8 h após aprovação de uma segunda pessoa, guarde as credenciais em cofre e grave as sessões. |
| **Tipo** | Avaliado |
| **Método de verificação** | Teste: tentativa de acesso de administração direto, sem passar pela solução PAM; inspeção de sessões gravadas |
| **Critério de aceitação** | Acesso direto recusado em 100 % dos sistemas; 100 % das sessões de administração gravadas e ligadas a uma pessoa e a uma aprovação |
| **Rastreia para (origem)** | R-09, R-10; AM-12, AM-36, AM-47; DL 125/2025 (NIS2 art. 21.º) |
| **Teste de aceitação (Fase 5)** | TA-ACC-04 |
| **Responsável** | Letícia Alves |

### Propriedades de sistemas distribuídos

#### REQ-DST-01 (Eliminatório)

| Campo | Conteúdo |
|---|---|
| **Requisito** | Cada prescrição de diálise deve ter um número de versão crescente atribuído só pelo sistema mestre da ULS, e o nó de borda (S2) deve rejeitar e registar qualquer prescrição cuja versão seja igual ou inferior à última aplicada a esse doente. |
| **Tipo** | Eliminatório |
| **Método de verificação** | Teste: reenvio de 50 prescrições válidas já aplicadas e de 50 versões antigas, com a unidade ligada e após uma partição simulada de 6 h |
| **Critério de aceitação** | 100 % das 100 mensagens rejeitadas e registadas; a unidade mostra a versão em uso e a hora da última sincronização |
| **Rastreia para (origem)** | R-01 (complementa R-08); AM-08; segurança do doente (MDR) |
| **Teste de aceitação (Fase 5)** | TA-DST-01 |
| **Responsável** | Letícia Alves |
| **Justificação do caráter eliminatório** | Uma prescrição antiga aplicada a um doente pode causar dano físico (hipotensão, hemorragia, arritmia). A técnica (número de versão + verificação) é simples e não depende de nenhum produto. |

#### REQ-DST-02 (Avaliado)

| Campo | Conteúdo |
|---|---|
| **Requisito** | Os registos de sessão criados numa unidade isolada e no Porto durante uma partição devem ser fundidos automaticamente quando a ligação volta, sem perder nenhum evento clínico adicionado em qualquer réplica (por exemplo, CRDT OR-Set add-wins ou equivalente). |
| **Tipo** | Avaliado |
| **Método de verificação** | Teste: corte de 72 h entre Faro e o Porto (carta C2) com o volume de um dia normal de Faro (≈ 270 sessões), incluindo correções concorrentes ao mesmo registo feitas nos dois locais |
| **Critério de aceitação** | As duas réplicas ficam idênticas em ≤ 15 min após a reconexão; nenhum evento clínico desaparece; cada correção concorrente aparece num relatório de reconciliação para revisão pelo enfermeiro responsável |
| **Rastreia para (origem)** | AM-49; carta C2; R-01 |
| **Teste de aceitação (Fase 5)** | TA-DST-02 |
| **Responsável** | Letícia Alves |

#### REQ-DST-03 (Avaliado)

| Campo | Conteúdo |
|---|---|
| **Requisito** | O barramento de eventos (S3) deve manter os metadados num quórum de consenso Raft (KRaft ou equivalente) com número ímpar de nós, no mínimo 3, e replicar cada partição com fator 3, confirmando uma escrita ao produtor só depois de gravada em pelo menos 2 réplicas sincronizadas. Dois controladores nunca podem correr no mesmo servidor físico, e dois *brokers* também não (regra de anti-afinidade no hipervisor); um controlador e um *broker* podem partilhar o mesmo servidor. |
| **Tipo** | Avaliado |
| **Método de verificação** | Inspeção das regras de anti-afinidade e da colocação das máquinas virtuais + teste: com carga de 500 mensagens/s, desligar 1 broker e 1 controlador |
| **Critério de aceitação** | Nenhum par de controladores nem de *brokers* no mesmo servidor físico; 0 mensagens confirmadas perdidas; novo líder eleito em ≤ 30 s; serviço continua sem intervenção manual |
| **Rastreia para (origem)** | AM-17; PR-07 (Kafka 3.5.x) |
| **Teste de aceitação (Fase 5)** | TA-DST-03 |
| **Responsável** | Letícia Alves |

#### REQ-DST-04 (Avaliado)

| Campo | Conteúdo |
|---|---|
| **Requisito** | O nó de borda (S2) deve detetar a perda de ligação ao centro de dados com detetor de falhas adaptativo (φ-accrual ou equivalente) e entrar em modo isolado em ≤ 60 s, sem entrar em modo isolado numa ligação degradada com latência até 2 s e perda de pacotes até 5 %. |
| **Tipo** | Avaliado |
| **Método de verificação** | Teste com emulação de rede (corte total; ligação degradada durante 1 h) |
| **Critério de aceitação** | Corte: modo isolado em ≤ 60 s e evento de segurança gerado; ligação degradada: 0 entradas em modo isolado |
| **Rastreia para (origem)** | AM-29; carta C2; what-if 6 |
| **Teste de aceitação (Fase 5)** | TA-DST-04 |
| **Responsável** | Letícia Alves |

#### REQ-DST-05 (Avaliado)

| Campo | Conteúdo |
|---|---|
| **Requisito** | O sistema deve ler pelo menos 2 sensores independentes para a condutividade e para o cloro total na saída do tratamento de água e gerar alarme local quando os valores divergirem mais do que a tolerância do fabricante ou se mantiverem constantes durante mais de 10 min com a osmose em funcionamento. |
| **Tipo** | Avaliado |
| **Método de verificação** | Teste: injeção de valores divergentes e de valores parados num banco de ensaio |
| **Critério de aceitação** | Alarme local em ≤ 30 s em 100 % dos casos, mesmo sem ligação ao Porto |
| **Rastreia para (origem)** | AM-63 (falha bizantina); ISO 23500; secção 2.11 |
| **Teste de aceitação (Fase 5)** | TA-DST-05 |
| **Responsável** | Letícia Alves |

#### REQ-DST-06 (Avaliado)

| Campo | Conteúdo |
|---|---|
| **Requisito** | As duas instâncias de cada serviço redundante do centro de dados da ULS (plataforma de integração S4, repositório de sessões S5, central de monitorização S6, fornecedor de identidade S8 e SIEM S9) devem correr em servidores físicos distintos, garantidos por regras de anti-afinidade no hipervisor. |
| **Tipo** | Avaliado |
| **Método de verificação** | Inspeção das regras de anti-afinidade e da colocação das máquinas virtuais + teste: com a carga de referência (300 utilizadores, PR-05), desligar à força, um de cada vez, cada servidor físico que aloja estes serviços |
| **Critério de aceitação** | 0 pares de instâncias do mesmo serviço no mesmo servidor físico; em cada servidor desligado, todos os serviços continuam disponíveis em ≤ 5 min, sem intervenção manual |
| **Rastreia para (origem)** | Secção 2.9 (replicação); REQ-RES-02 (RTO); Fase 7 (consolidação em 10 servidores físicos virtualizados); necessidade clínica (central de monitorização e prescrições disponíveis) |
| **Teste de aceitação (Fase 5)** | TA-DST-06 |
| **Responsável** | Letícia Alves |

## 4.5 Requisitos principais dos restantes domínios

O texto completo, o método de verificação e o critério de aceitação de cada requisito estão no catálogo (`anexos/Catalogo_Requisitos_T12.xlsx`). Aqui ficam os eliminatórios e o REQ-CLD-02, que depende do número D e da carta C2.

| ID | Tipo | Requisito (resumo) | Responsável |
|---|---|---|---|
| REQ-CRY-01 | Eliminatório | Dados clínicos guardados (sessões, telemetria, caches locais e cópias) cifrados com AES-256-GCM ou cifra autenticada equivalente | Juliana Rocha |
| REQ-CRY-02 | Eliminatório | Chaves mestras geradas e guardadas em HSM FIPS 140-3 nível 3 ou equivalente, sob controlo da ULS, sem exportação em claro | Juliana Rocha |
| REQ-CRY-04 | Eliminatório | Cada prescrição assinada pelo nefrologista (ECDSA P-256 com SHA-256 ou equivalente); a unidade rejeita e regista assinaturas inválidas | Juliana Rocha |
| REQ-RES-01 | Eliminatório | Cada unidade mostra as prescrições ativas e grava as sessões localmente durante ≥ 72 h sem ligação | Juliana Rocha |
| REQ-RES-02 | Eliminatório | Prescrição e monitorização central repostas em ≤ 4 h (RTO), com perda de dados ≤ 15 min (RPO) | Juliana Rocha |
| REQ-REG-02 | Eliminatório | Componente de IA com marcação CE como dispositivo médico (Regulamento (UE) 2017/745) | Juliana Rocha |
| REQ-APP-03 | Eliminatório | Teste de intrusão por entidade independente antes da produção e de 12 em 12 meses; correção em 7/30/90 dias (crítica/alta/média), confirmada por reteste | Joana Ribeiro |
| REQ-LOG-02 | Eliminatório | Registos num repositório separado, só de acrescento, com encadeamento por *hash* e cópia WORM, retidos ≥ 12 meses, só lidos pelos auditores | Joana Ribeiro |
| REQ-CLD-01 | Eliminatório | Equipamentos legados sem comunicações cifradas (carta B1) só comunicam com o *gateway* S1, num segmento dedicado (TB1) | Joana Ribeiro |
| REQ-CLD-02 | Avaliado | Cada nó de borda guarda ≥ 72 h de telemetria e alarmes (máquinas × taxa × 72 h × 1,5) e reenvia-os por ordem, sem perdas nem duplicados | Joana Ribeiro |

## 4.6 Ligações entre requisitos de domínios diferentes (para não repetir)

| Tema | Domínio | Nota |
|---|---|---|
| Assinatura digital da prescrição (algoritmo, chaves) | Criptografia (REQ-CRY-04) | O REQ-DST-01 trata a versão e a repetição; os dois juntos cobrem R-01 e R-08. |
| Funcionamento local da unidade durante 72 h | Resiliência (REQ-RES-01) | O REQ-DST-04 trata só a deteção da falha e a passagem a modo isolado. |
| Canal de comunicações de emergência durante a carta C2 | Cláusulas de execução (Estágio 6) | Num apagão regional um segundo operador terrestre também falha; por isso é tratado como canal de emergência por satélite. |
| Deteção de comportamento anómalo de administradores | Logging (REQ-LOG-02, REQ-LOG-04) | Complementa o REQ-ACC-04 (PAM) para baixar o risco residual do R-09. |
| Sincronização de relógios (NTP autenticado) | Logging (REQ-LOG-01) | Necessária para provar a ordem dos acontecimentos entre locais (AM-57). |
| Proteção do segmento dos equipamentos e do *gateway* | Cloud e IoT (REQ-CLD-01, REQ-CLD-03) | O REQ-COM-01 exige TLS 1.3 mútuo em F04 (*gateway* → nó de borda); o REQ-CLD-01 isola os equipamentos legados no TB1 e o REQ-CLD-03 só aceita *firmware* assinado no *gateway*. |
| Parte legal da D1 (EHDS, consentimento, base legal) | Regulatório (REQ-REG-04) | O REQ-COM-04 trata só a parte técnica. |
