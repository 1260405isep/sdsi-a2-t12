# Componente prática — SBOM do Apache Kafka 3.5.x

Componente atribuído: C = 9, Apache Kafka, série 3.5.x (3.5.0 a 3.5.2). Papel na arquitetura: *bus* de *streaming* da telemetria (subsistema S3, pressuposto PR-07).

Responsável: Joana Ribeiro (E1). Apoio na parte de cadeia de fornecimento: Juliana Rocha (E2).

## Ficheiros nesta pasta

| Ficheiro | Conteúdo |
|---|---|
| `kafka-3.5.2-sbom.cdx.json` | SBOM em formato CycloneDX 1.7 (JSON) |
| `grype-kafka-3.5.2.txt` | Resultado do *scan* (texto) |
| `grype-kafka-3.5.2.json` | Resultado do *scan* (JSON) |
| `analise-vex.md` | Análise dos 5 achados: alcançabilidade, VEX, CVSS v4.0 ambiental, KEV, EPSS, ordenação, decisões e verificações |
| `vex/kafka-3.5.2.openvex.json` | Declarações VEX dos 5 achados analisados (formato OpenVEX) |
| `hashes.txt` | SHA-512 do pacote analisado e SHA-256 do SBOM |

## Dados da análise

| Campo | Valor |
|---|---|
| Versão analisada | Apache Kafka 3.5.2 (pacote binário `kafka_2.13-3.5.2.tgz`) |
| Origem do pacote | https://archive.apache.org/dist/kafka/3.5.2/ |
| SHA-512 do pacote (verificado com o publicado pela Apache) | `229ccc5e3e6b3b9845f59f6e829d70711c5a5a2293f32b6bcabc37350666f874bc7d8f08130f712a1b32915205c10f2847f04908c20d5f7fdb4b62d058c9defe` — confere |
| SHA-256 do SBOM | `04da1c254376dc2e83afbb99095ace40aa2a2105dae223ac63f79755348dc64d` |
| Ferramenta e versão do SBOM | Syft 1.57.2 (`--source-name apache-kafka --source-version 3.5.2`) |
| Ferramenta e versão do *scan* | Grype 0.122.1 |
| Base de dados do Grype | Construída em 2026-12-14T06:33:18Z (schema v6.1.10) |
| Data da análise | 2026-12-14 (SBOM gerado às 18:55:24 UTC) |
| Ambiente | Computador pessoal (macOS, Apple Silicon), opção permitida pelo enunciado; análise estática, o Kafka não foi executado |
| Componentes no SBOM | 219 |
| Resultado do *scan* | 64 correspondências — Critical 2, High 30, Medium 29, Low 3, Negligible 0; 54 com correção disponível, 10 sem correção |
| EPSS e KEV | EPSS fornecido pelo Grype (2026-12-13); nenhum dos 5 achados analisados consta do catálogo KEV da CISA (verificado em 2026-12-14) |
