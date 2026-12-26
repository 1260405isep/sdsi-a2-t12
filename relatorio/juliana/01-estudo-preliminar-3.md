# 1. Estudo Preliminar e Registo de Pressupostos

> **Rascunho v0.1** — Tema T12: Rede de hemodiálise com telemetria remota de máquinas de diálise
> Cartas: **A1 – B1 – C2 – D1** · P = 210 000 · U = 300 · D = 25 TB/ano · Componente: Apache Kafka 3.5.x
> Todas as entidades, locais, valores e incidentes deste documento são **fictícios**, embora inspirados em situações reais.

---

## 1.1 Entidade adjudicante

**ULS Porto Atlântico, E.P.E. (fictícia)**: Unidade Local de Saúde que integra um hospital central no **Porto** e vários centros de saúde. Tem um Serviço de Nefrologia com unidade de hemodiálise hospitalar, usada sobretudo para doentes agudos, internados e instáveis.

A hemodiálise crónica dos doentes da sua área de referência e dos doentes referenciados de outras regiões é feita, em grande parte, por **clínicas privadas convencionadas com o SNS**. No âmbito deste procedimento, a ULS atua como **entidade coordenadora** de uma rede com duas clínicas:

| Local | Entidade (fictícia) | Natureza | Papel na rede |
|---|---|---|---|
| **Porto** | ULS Porto Atlântico — Hospital e Serviço de Nefrologia | Pública (E.P.E.) | Entidade adjudicante. Prescrição e supervisão nefrológica, doentes agudos, centro de dados principal, central de monitorização clínica. |
| **Coimbra** | Clínica de Diálise Centro, Lda. (CDC) | Privada convencionada | Hemodiálise crónica (maior unidade da rede) |
| **Faro** | Clínica de Diálise Sul, Lda. (CDS) | Privada convencionada | Hemodiálise crónica e diálise de férias (turistas e doentes de outros Estados-Membros) |
| **Cloud (UE)** | Fornecedor a contratar | — | Plataforma de telemetria e analítica com dados pseudonimizados, e cópias de segurança imutáveis fora de linha |
| **Nó UE (D1)** | Ponto de Contacto Nacional para a eSaúde ↔ Ponto de Contacto de outro Estado-Membro (ex.: Espanha) | Pública | Troca transfronteiriça do *Patient Summary* através da MyHealth@EU |

Com isto cumprem-se os mínimos para um grupo de 3: **3 locais em Portugal**, uma componente cloud e um nó parceiro na UE.

## 1.2 Necessidades clínicas e organizacionais

A hemodiálise crónica é um tratamento de **suporte de vida**. Um doente típico faz **3 sessões por semana, de cerca de 4 horas cada**, e falhar sessões tem consequências clínicas graves (sobrecarga de volume, hipercaliemia, risco de morte). Há três características que tornam este tema diferente de outros sistemas de informação clínica:

1. **A segurança do doente depende de dois sistemas físicos.** Um é a **máquina de diálise**, que é um dispositivo médico ativo. O outro é a **água tratada** usada no dialisado. Uma falha de qualquer um deles, seja contaminação, erro de condutividade ou cloro/cloraminas acima do limite, pode prejudicar vários doentes em simultâneo. A qualidade da água e dos fluidos de diálise rege-se pela série **ISO 23500** [9].
2. **A responsabilidade é partilhada entre o público e o privado.** A prescrição e a supervisão nefrológica são da ULS. A execução das sessões é das clínicas. A ULS precisa de dados fiáveis para supervisão clínica, para controlar os indicadores de qualidade da convenção e para faturação.
3. **Os doentes deslocam-se.** Há doentes de Faro que vão às consultas no Porto, doentes do Porto e de Coimbra em férias no Algarve e doentes que fazem diálise noutro Estado-Membro (carta D1).

### Fluxos de trabalho clínicos que motivam o procedimento

| # | Fluxo de trabalho | Problema atual (fictício) | O que se pretende |
|---|---|---|---|
| FT1 | **Prescrição de diálise.** O nefrologista da ULS define a duração, o fluxo de sangue e de dialisado, o peso seco, a anticoagulação e o banho. | A prescrição segue em PDF ou por fax para a clínica e é transcrita à mão para a máquina. | Prescrição estruturada (HL7 FHIR) enviada à clínica com integridade e autoria garantidas. |
| FT2 | **Sessão de diálise.** Parâmetros da máquina recolhidos de minuto a minuto: pressões arterial e venosa, ultrafiltração, condutividade, temperatura, alarmes. | Os dados ficam na máquina ou em papel. Ninguém fora da clínica os vê em tempo real. | Telemetria contínua para a central de monitorização e para o processo clínico. |
| FT3 | **Tratamento de água.** Sensores de condutividade, cloro total, pressão, temperatura e caudal da osmose inversa. Análises microbiológicas e de endotoxinas periódicas. | Registos manuais diários e alarmes só locais. | Telemetria dos sensores, alarmes centralizados e histórico de qualidade com prova de integridade. |
| FT4 | **Supervisão nefrológica remota.** | O nefrologista só vê os dados quando visita a clínica. | Painel em tempo real, alertas e apoio à decisão com IA (previsão de hipotensão intradialítica). |
| FT5 | **Análises periódicas** (mensais e trimestrais). | Resultados do laboratório em papel ou PDF. | Resultados estruturados (LOINC) no processo do doente. |
| FT6 | **Diálise de férias e transfronteiriça (D1).** | Troca de informação por e-mail, sem garantias. | *Patient Summary* através da MyHealth@EU, com consentimento e rastreabilidade. |
| FT7 | **Indicadores de qualidade da convenção** (ex.: Kt/V, hemoglobina, taxa de infeção do acesso vascular). | Reporte mensal em folha de cálculo. | Cálculo automático a partir dos dados de origem, com auditoria. |

## 1.3 Partes interessadas

| Parte interessada | Interesse ou preocupação principal | Envolvimento |
|---|---|---|
| Conselho de Administração da ULS | Continuidade assistencial, cumprimento legal, orçamento de 1,8 M€ | Decisor. Responsável pela gestão de risco de cibersegurança (NIS2) |
| Diretor do Serviço de Nefrologia | Segurança do doente e qualidade da diálise | Dono clínico do processo |
| Nefrologistas e enfermeiros (ULS e clínicas) | Acesso rápido e fiável, poucos alarmes falsos, acesso de emergência | Utilizadores principais (parte de U = 300) |
| Técnicos de diálise e de tratamento de água | Alarmes claros, manutenção | Utilizadores |
| Doentes e associações de doentes renais | Segurança, privacidade, continuidade | Titulares dos dados |
| Encarregado de Proteção de Dados (EPD/DPO) da ULS | Cumprimento do RGPD (art. 9.º, 28.º, 32.º, 35.º) | Parecer obrigatório na AIPD |
| Responsável de segurança / CISO da ULS | Cumprimento do DL 125/2025, gestão de incidentes | Dono da segurança |
| Direção das clínicas convencionadas | Custo da integração, autonomia operacional, proteção dos seus próprios dados | Parceiros obrigados contratualmente |
| Serviço de Aprovisionamento / Compras | Cumprimento do CCP, concorrência | Conduz o procedimento |
| Fabricantes das máquinas de diálise | Garantia, marcação CE, interfaces | Fornecedores indiretos (carta B1) |
| Futuros concorrentes | Requisitos claros, verificáveis e neutros | Destinatários do caderno de encargos |
| Reguladores: CNCS, CNPD, INFARMED, ERS, ACSS/SPMS | Supervisão | Externos |

## 1.4 Situação atual (*as-is*), incluindo a carta B1

**Carta B1 (texto original):** cerca de 40% das modalidades de imagem não suportam DICOM TLS e correm sistemas operativos sem suporte, que o fabricante não vai corrigir.

**Adaptação ao T12 (pressuposto PR-02):** a carta é de imagiologia e não se aplica literalmente a uma rede de diálise. Foi adaptada assim:

> **Cerca de 40% das máquinas de diálise da rede (≈ 100 de ≈ 250) e os controladores de tratamento de água de uma das clínicas não suportam comunicações cifradas (TLS) e correm sistemas operativos embebidos sem suporte, que o fabricante não vai atualizar. Estes equipamentos não podem ser substituídos durante o contrato.**

Situação atual (fictícia):

- Os equipamentos legados exportam dados por **protocolos série ou de rede proprietários, sem cifra nem autenticação**. Têm credenciais de manutenção fixas e conhecidas.
- Nas clínicas, máquinas, controladores de água e postos administrativos estão na **mesma rede**.
- A ULS tem um HIS/processo clínico que troca **HL7 v2 por MLLP** dentro do hospital. Não há integração com as clínicas.
- A ligação entre clínicas e ULS é feita por e-mail, portais *web* separados e documentos em papel ou PDF.
- O laboratório de cada clínica envia resultados em PDF.
- Não há central de monitorização, nem registo centralizado de eventos de segurança, nem plano de recuperação testado para a rede.
- Cada clínica tem a sua própria sala técnica. A ULS tem um único centro de dados no Porto.

Consequências: a ULS não consegue supervisionar a segurança do tratamento nem verificar os indicadores da convenção. As máquinas legadas são um ponto de entrada para atacantes e não podem ser corrigidas. Por isso, a especificação vai ter de impor **controlos compensatórios**: segmentação, *gateway* que faz a conversão para protocolos seguros junto à máquina, deteção de intrusões passiva e a gestão de risco prevista na IEC 80001-1 [10].

## 1.5 Qualificação regulatória da entidade adjudicante

### Regime Jurídico da Cibersegurança (DL n.º 125/2025, que transpõe a NIS2)

- A NIS2 inclui os **prestadores de cuidados de saúde** no setor da **saúde**, que é um setor de **elevada criticidade** (Anexo I da Diretiva (UE) 2022/2555) [3].
- A ULS Porto Atlântico é uma **grande entidade**: tem bem mais de 250 trabalhadores e um orçamento acima de 50 M€. Por isso, a ULS qualifica-se como **entidade essencial** [2], [3]: no Regime Jurídico da Cibersegurança, as entidades dos setores do Anexo I (onde está a saúde) que não são PME são essenciais, e PME são as que empregam menos de 250 pessoas e têm volume de negócios anual até 50 M€ (Anexo III, art. 2.º) [14].
- **As clínicas convencionadas**, se forem médias empresas, serão em princípio **entidades importantes**. Se forem pequenas, podem ficar fora do âmbito direto. Seja como for, **são parte da cadeia de fornecimento da ULS**, e a ULS tem de gerir esse risco (art. 21.º, n.º 2, alínea d) da NIS2). As obrigações às clínicas impõem-se **por contrato**, através das cláusulas da Fase 6 (pressuposto PR-09).

Obrigações para a ULS que vão orientar as cláusulas:

| Obrigação | Onde aparece na especificação |
|---|---|
| Medidas de gestão de risco de cibersegurança: análise de risco, gestão de incidentes, continuidade, segurança da cadeia de fornecimento, criptografia, controlo de acesso, MFA (art. 21.º NIS2) | Fases 3, 4 e 6 |
| Responsabilidade do órgão de gestão (art. 20.º NIS2) | Aprovação do plano de segurança e formação |
| **Notificação de incidentes significativos ao CNCS (plataforma MyCiber): alerta inicial em 24 h, notificação em 72 h, notificação do fim do impacto em 24 h e relatório final em 30 dias úteis após esta** (art. 23.º NIS2; art. 40.º e seguintes do Regime Jurídico da Cibersegurança [2], [14], concretizados pelo Regulamento CNCS n.º 756/2026 [15]; o regime português acrescenta a notificação do fim do impacto e conta o relatório final em dias úteis) | Fase 6, Cláusula 1: o fornecedor notifica a ULS com antecedência suficiente para a ULS cumprir estes prazos |
| Supervisão e auditorias pelo CNCS | Fase 6: direitos de auditoria sobre o fornecedor |

### Outros enquadramentos aplicáveis

| Diploma | Aplicação no T12 |
|---|---|
| **RGPD** [4] | Dados de saúde são **categoria especial (art. 9.º)**. A ULS é organismo público e tem DPO obrigatório (art. 37.º). É obrigatória uma **AIPD (art. 35.º)**, porque há tratamento em larga escala de dados de saúde e monitorização sistemática. O fornecedor da plataforma é **subcontratante (art. 28.º)**. Na plataforma partilhada, a ULS e cada clínica são **responsáveis conjuntos (art. 26.º)**, com um acordo que reparte as obrigações; cada clínica continua responsável independente pelos seus próprios processos clínicos (PR-10). |
| **MDR** [5] | As máquinas de hemodiálise são dispositivos médicos ativos, **tipicamente de classe IIb**. O *software* de IA que preveja eventos intradialíticos pode ser **dispositivo médico (regra 11)**, e pela regra 11 a classe depende da gravidade das decisões que apoia: IIa por regra, IIb se as decisões puderem causar deterioração grave do estado de saúde, III se puderem causar morte ou deterioração irreversível. Uma hipotensão intradialítica pode ser grave, por isso a avaliação do grupo é **classe IIb**. A classe final é a da declaração de conformidade do fabricante, e o REQ-REG-02 não a fixa, para não restringir a concorrência. O *software* que apenas transporta ou armazena dados não é, em princípio, dispositivo médico. |
| **AI Act** [6] | Um sistema de IA que é dispositivo médico sujeito a avaliação de conformidade por organismo notificado é **de risco elevado** (art. 6.º, n.º 1, e Anexo I). A proposta *Digital Omnibus on AI* da Comissão Europeia (19 de novembro de 2025) adia as obrigações dos sistemas de alto risco do Anexo I (onde estão os dispositivos médicos), hoje aplicáveis a partir de agosto de 2027, até, no máximo, agosto de 2028, e confirma que a avaliação de conformidade do MDR serve também para o AI Act [16]. Como a IA só entra em produção no 2.º ano de operação (PR-15), a especificação exige desde já a conformidade através da marcação CE (REQ-REG-02). |
| **CRA** [8] | Aplica-se aos produtos com elementos digitais fornecidos (*gateways*, *software*). Obriga a gerir vulnerabilidades e a fornecer o SBOM. Os dispositivos médicos abrangidos pelo MDR estão excluídos do CRA. |
| **EHDS** [7] | Uso primário: intercâmbio de resumos do doente, que liga à carta D1. Possível uso secundário no futuro (fora de âmbito, PR-12). |
| **CCP** [1] | Concurso público com publicação no JOUE (carta A1). Especificações por referência a desempenho ou normas, com "ou equivalente" (art. 49.º). |
| **IEC 80001-1** [10] | Gestão de risco de redes de TI que incorporam dispositivos médicos. Base para os controlos compensatórios da carta B1. |
| **Série ISO 23500** [9] | Qualidade da água e do dialisado. Define os parâmetros que os sensores monitorizam. |

## 1.6 Âmbito do contrato

### Dentro do âmbito

1. Plataforma de **telemetria e monitorização** das máquinas de diálise e dos sensores de tratamento de água nos 3 locais, com central de monitorização clínica na ULS.
2. **Gateways** de integração junto aos equipamentos, incluindo a conversão segura dos equipamentos legados da carta B1.
3. **Plataforma de integração** (HL7 FHIR R4) entre o HIS da ULS, os sistemas das clínicas e o laboratório: prescrição, registos de sessão e resultados.
4. **Gestão de identidades federada** entre a ULS e as clínicas, com MFA e acesso de emergência (*break-glass*).
5. **Componente de IA** de apoio à decisão (previsão de hipotensão intradialítica), já com marcação CE como dispositivo médico, a entrar em produção no 2.º ano de operação (PR-15).
6. **Armazenamento replicado** dos registos de sessão, com funcionamento autónomo local (ligação à carta C2).
7. **Integração com a MyHealth@EU** através do Ponto de Contacto Nacional para a troca do *Patient Summary* (carta D1).
8. Segurança: SIEM e registo centralizado, IDS para protocolos clínicos, cópias de segurança imutáveis, plano de recuperação de desastres e exercícios.
9. Implementação, migração, formação e **operação durante 36 meses** (carta A1).

### Fora do âmbito (com justificação)

| Exclusão | Justificação |
|---|---|
| Substituição das máquinas de diálise | Restrição da carta B1. Custo incompatível com 1,8 M€. |
| Substituição dos equipamentos de tratamento de água (osmose inversa) | Só se integram os sensores e a telemetria. |
| Substituição do HIS da ULS | Fora do orçamento. Integra-se o HIS existente. |
| Geradores e UPS das clínicas | Responsabilidade das clínicas segundo a convenção. A especificação exige que existam e sejam testados, mas não os compra (PR-08). |
| Uso secundário de dados (EHDS) | Não é necessidade atual. Fica preparado por pseudonimização, mas não é implementado. |
| Faturação e gestão financeira da convenção | Sistemas existentes da ACSS e da ULS. Só se fornecem os dados dos indicadores. |

## 1.7 Análise de documentos reais de contratação

Foram analisados dois cadernos de encargos reais de TIC na saúde, ambos sobre **telemonitorização**, que é o tema mais próximo do T12. O objetivo não é copiá-los, mas identificar **o que especificam bem e o que deixam por especificar** do ponto de vista da segurança.

| Campo | Documento 1 [12] | Documento 2 [13] |
|---|---|---|
| Entidade e objeto | **SPMS, E.P.E.**: solução para integrar dados de telemonitorização e teleconsultas nos sistemas de informação das ULS (Pilar 3 do PRR) | **ULS de Loures-Odivelas, E.P.E.**: licenciamento de plataforma de telemonitorização e serviços de desenvolvimento de percursos assistenciais |
| Procedimento | Concurso público com publicidade no JOUE, Ref.ª 20250173 (plataforma Vortal) | Concurso público sem publicação no JOUE, n.º 11000006802025 |
| Preço base e prazo | 342 777,60 € + IVA, 12 meses | 429 200,00 € + IVA (51 000 € de serviços), até 36 meses |
| **Pontos fortes em segurança** | Cláusula própria de **incidentes de cibersegurança**: aviso à CSIRT da SPMS **na primeira hora**, classificação pela taxonomia nacional, informação para a notificação à autoridade nacional e relatório final. Exige **RIPD (AIPD)** e **plano de contingência e continuidade** como entregáveis. Cláusula de subcontratante RGPD com direito de auditoria. Formação em cibersegurança. Entrega do código-fonte. A entidade pode fazer os seus próprios testes. Autenticação pelo Autenticação.gov. | Exige que a plataforma seja **dispositivo médico de classe IIb (MDR)**, com certificado e registo no INFARMED, e vigilância pós-comercialização. Base de dados no ***tenant* da entidade adjudicante**. Perfis de utilizador diferenciados. Emparelhamento Bluetooth **agnóstico ao fabricante**. Acesso por API. Remissão para o Quadro Nacional de Referência para a Cibersegurança. |
| **O que falta** | Nenhum requisito técnico verificável sobre a solução: versão de **TLS, cifra em repouso e gestão de chaves, MFA, registos de auditoria**. As normas HL7 v2, FHIR e IHE (incluindo **ATNA**, o perfil de auditoria) só aparecem como **experiência exigida aos consultores**, não como requisitos do sistema. **RTO/RPO e disponibilidade não são fixados**: o plano de continuidade é escrito pelo próprio fornecedor. Os SLAs medem só o tempo de resolução, contado a partir do aviso do gestor de contrato. Não exige **testes de intrusão, SAST/DAST, SBOM nem prazos de correção de vulnerabilidades**. Não tem plano de saída. A remissão para os requisitos de arquitetura do CNCS é um documento inteiro, sem critérios de aceitação. A aceitação final é uma declaração genérica (Anexo II). Baseia-se no DL 65/2021, que regulamentava a Lei 46/2018 e era o regime em vigor à data do procedimento: o DL 125/2025, que substitui a Lei 46/2018, só foi publicado a 4 de dezembro de 2025 [2]. | A segurança resume-se a "proteger a confidencialidade, integridade e disponibilidade", o que **não é testável**. Plataforma **em cloud sem exigência de localização dos dados na UE** nem de certificação do fornecedor cloud. **Segurança do Bluetooth não especificada** (modo de emparelhamento, cifra). **Não há cláusula de notificação de incidentes, SLAs, disponibilidade, cópias de segurança nem RTO/RPO.** Sem MFA, registos de auditoria, testes de intrusão, SBOM nem gestão de vulnerabilidades. HL7 e FHIR aparecem só como "por exemplo". Sem plano de saída nem formato de exportação dos dados. A certificação ISO 13485 diz respeito ao concorrente (qualificação) e não à proposta. A exigência de classe IIb não está justificada e pode restringir a concorrência. |
| **Lição para o nosso caderno de encargos** | Manter a cláusula de notificação rápida, mas com **prazos encadeados** que permitam cumprir os prazos do CNCS (24 h / 72 h / 30 dias úteis após a notificação do fim do impacto, DL 125/2025). Transformar as normas em **requisitos do sistema** com teste. A ULS é que fixa o RTO/RPO, não o fornecedor. | Cada requisito de segurança tem de ser **concreto e testável**. Exigir localização na UE, segurança dos protocolos dos dispositivos (relevante para a carta B1), SLAs, SBOM e **plano de saída**. Justificar as exigências regulatórias para não restringir a concorrência sem razão. |

**Conclusão.** Os dois documentos tratam a segurança sobretudo por **remissão genérica** (para o RGPD, para documentos do CNCS ou para expressões como "garantir a segurança"), sem critérios que um júri consiga verificar. A especificação deste trabalho responde a essas lacunas com:
- requisitos atómicos e testáveis (Fase 4);
- objetivos de RTO/RPO definidos pela ULS (Fases 4 e 5);
- obrigações de SBOM e de correção de vulnerabilidades com prazos (Fase 6 e parte prática);
- um plano de saída e reversibilidade (Fase 6).

## 1.8 Registo de pressupostos

| ID | Pressuposto | Origem | Usado em |
|---|---|---|---|
| PR-01 | A entidade adjudicante, as clínicas, os locais e os valores são fictícios. | Enunciado | Todo o trabalho |
| PR-02 | **Adaptação da carta B1:** cerca de 40% das máquinas de diálise (≈ 100 de ≈ 250) e os controladores de água da CDS não suportam TLS e correm SO embebidos sem suporte. Não são substituídos durante o contrato. | Carta B1 | Fases 2–5 |
| PR-03 | **Reinterpretação de P:** P = 210 000 **sessões de hemodiálise por ano** na rede, e não doentes. Com 3 sessões por semana × 52 semanas = 156 sessões por doente por ano, isso dá **≈ 1 350 doentes crónicos**. | Número P | Dimensionamento, Fase 7 |
| PR-04 | Parque de máquinas: cerca de 6 doentes por máquina (2 grupos de dias × 3 turnos), mais 10% de reserva, dá **≈ 250 máquinas**. Distribuição: Porto (ULS) 30, Coimbra (CDC) 120, Faro (CDS) 100. | Derivado de PR-03 | Fases 2, 4, 7 |
| PR-05 | **U = 300 utilizadores em simultâneo no pico**, entre profissionais das 3 unidades, central de monitorização, nefrologistas remotos e administrativos. O teste de carga é feito com 300 sessões ativas. | Número U | Fases 4, 5 |
| PR-06 | **D = 25 TB por ano** de dados novos: telemetria de alta frequência das máquinas e dos sensores (≈ 8 KB/s por máquina em sessão), registos de segurança, documentos clínicos e réplicas. Não inclui as cópias de segurança, que são dimensionadas à parte. | Número D | Armazenamento, *backup*, Fase 7 |
| PR-07 | **Apache Kafka 3.5.x** é o *bus* de *streaming* da telemetria: recebe os eventos dos *gateways* e distribui-os para a central de monitorização, a IA e o arquivo. | Componente C = 9 | Fase 2, SBOM |
| PR-08 | **Carta C2:** a falha de energia e telecomunicações de 72 h atinge a **região do Algarve (Faro)**. As clínicas têm de ter geradores e UPS para as máquinas **e** para o tratamento de água. | Carta C2 | Fases 3, 5 |
| PR-09 | As obrigações de segurança das clínicas são impostas por contrato (convenção ou adenda), sejam ou não entidades abrangidas pelo DL 125/2025. | Análise 1.5 | Fase 6 |
| PR-10 | Papéis no RGPD: a ULS e cada clínica são responsáveis pelo tratamento (a definir na AIPD se independentes ou conjuntos). O fornecedor é subcontratante. | Análise 1.5 | Fase 6 |
| PR-11 | **Carta D1:** o caso de uso é a **diálise de férias** num Estado-Membro (ex.: Espanha) e de cidadãos de outros Estados-Membros em Faro. Usa-se o *Patient Summary* da MyHealth@EU. O *Patient Summary* contém a identificação do doente, alergias, medicação, diagnósticos e doenças, intervenções e procedimentos, e outros dados fornecidos pelo país de origem [17]; não inclui os parâmetros da prescrição de diálise (peso seco, acesso vascular, banho), que são trocados por canal seguro entre unidades. Em Portugal, a partilha do resumo de saúde depende de autorização expressa do utente [17], [18]. | Carta D1 | Fases 2–6 |
| PR-12 | O uso secundário de dados (EHDS) não faz parte do contrato. | Âmbito | — |
| PR-13 | O componente de IA é adquirido já com marcação CE como dispositivo médico. A especificação não financia o desenvolvimento nem a certificação. | Carta A1 (orçamento) | Fases 4, 7 |
| PR-14 | O preço base de 1,8 M€ (sem IVA) cobre 36 meses de implementação **e** operação. O orçamento é limitado, por isso a especificação prioriza e justifica o que fica de fora. | Carta A1 | Fase 7 |
| PR-15 | **Componente de IA a partir do 2.º ano de operação:** por priorização orçamental (Fase 7), a componente de IA de apoio à decisão (S7) só entra em produção no 2.º ano. Os testes de aceitação que lhe dizem respeito (teste de intrusão ao S7, LG-04, confirmação da versão coberta pela marcação CE) fazem-se nessa altura, e o nível 3 da Cláusula 2 aplica-se ao S7 a partir daí. | Fase 7 (priorização do preço base) | Fases 5, 6 e 7 |

## Referências (IEEE)

[1] *Código dos Contratos Públicos*, Decreto-Lei n.º 18/2008, de 29 de janeiro, versão consolidada. Diário da República.
[2] *Regime Jurídico da Cibersegurança*, Decreto-Lei n.º 125/2025, de 4 de dezembro (em vigor desde 3 de abril de 2026). Diário da República. Diário da República, 1.ª série, n.º 234, de 4 de dezembro de 2025.
[3] Diretiva (UE) 2022/2555 do Parlamento Europeu e do Conselho, de 14 de dezembro de 2022 (Diretiva NIS2), *JO L 333*, 27.12.2022.
[4] Regulamento (UE) 2016/679 (Regulamento Geral sobre a Proteção de Dados), *JO L 119*, 4.5.2016.
[5] Regulamento (UE) 2017/745 relativo aos dispositivos médicos, *JO L 117*, 5.5.2017.
[6] Regulamento (UE) 2024/1689 (Regulamento da Inteligência Artificial), *JO L*, 12.7.2024.
[7] Regulamento (UE) 2025/327 relativo ao Espaço Europeu de Dados de Saúde, *JO L*, 2025.
[8] Regulamento (UE) 2024/2847 (Ciber-Resiliência), *JO L*, 20.11.2024.
[9] *Preparation and quality management of fluids for haemodialysis and related therapies*, ISO 23500 (partes 1–5), 2019.
[10] *Application of risk management for IT-networks incorporating medical devices — Part 1*, IEC 80001-1:2021.
[11] ENISA, *Procurement Guidelines for Cybersecurity in Hospitals*, fev. 2020.
[12] SPMS – Serviços Partilhados do Ministério da Saúde, E.P.E., "Caderno de Encargos: Concurso público com publicidade no JOUE para aquisição de solução para integração de dados de ferramentas de telemonitorização e teleconsultas nos sistemas de informação das Unidades Locais de Saúde para o Pilar 3 (PRR)," Ref.ª 20250173, Lisboa, 2025. Plataforma Vortal.
[13] Unidade Local de Saúde de Loures-Odivelas, E.P.E., "Caderno de Encargos: Concurso público n.º 11000006802025 — Aquisição de licenciamento de plataforma de telemonitorização e serviços de desenvolvimento de percursos assistenciais na telemonitorização," Loures, 2025.
[14] PLMJ, *Regime Jurídico da Cibersegurança — Guia Prático* (transposição da Diretiva NIS2), Lisboa, 2025. [Em linha]. Disponível: https://www.plmj.com/xms/files/Transposicao-Diretiva_NIS_2-Ciberseguranca.pdf
[15] Centro Nacional de Cibersegurança, *Regulamento n.º 756/2026, Regulamento do Regime Jurídico da Cibersegurança*, Diário da República, 2.ª série, 22 de junho de 2026.
[16] DLA Piper, "Digital Omnibus and AI Act updates: key implications for MedTech," 1 dez. 2025. [Em linha]. Disponível: https://www.dlapiper.com/en-gb/insights/blogs/cortex-life-sciences-insights/2025/digital-omnibus-and-ai-act-updates-key-implications-for-medtech
[17] Comissão Europeia, *MyHealth@EU — Patient information notice: Portugal* (resumo de saúde). [Em linha]. Disponível: https://ec.europa.eu/assets/sante/health/pins/portugal/portugal_psb_spanish.pdf
[18] SPMS, *MyHealth@EU — Frequently Asked Questions*, 2022. [Em linha]. Disponível: https://www.spms.min-saude.pt/wp-content/uploads/2022/11/FAQS_GUIARAPIDO_202206_EN-2.pdf
