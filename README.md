# Painel das GERES (Pernambuco) – dados abertos do DATASUS

Base para o painel Power BI de informações estratégicas das Gerências Regionais
de Saúde de PE. Os dados vêm do FTP do DATASUS e são atualizados pelo GitHub Actions.

## Conteúdo atual

| Arquivo | O que faz |
|---|---|
| `cnes_candidatos.R` | Gera a lista candidata de estabelecimentos da rede própria estadual (hospitais, UPAEs, UPAs) a partir do CNES-ST, com leitos SUS por categoria (CNES-LT) e Região de Saúde |
| `leitos.R` | Série mensal de leitos de PE desde 01/2022 (CNES-LT), por CNES e categoria (UTI adulto/neonatal/pediátrica, enfermaria, complementar não UTI), com QT_SUS e QT_EXIST. Saída: `dados/saida/leitos_pe.{csv,parquet}`. Atualizada diariamente se houver competência nova |
| `producao_sia.R` | Produção ambulatorial (SIA-PA) desde 01/2022 por movimento: (a) unidades da lista validada, por procedimento SIGTAP e CBO (CBO só nas consultas 0301); (b) TC, RNM e densitometria de todos os estabelecimentos de PE. Saídas: `dados/saida/sia_estabelecimentos.parquet` e `dados/saida/sia_exames_pe.parquet`. Processa até 60 movimentos ou 280 minutos por execução. **Depois de editar a lista validada, rodar o workflow com `--reprocessar-desde=AAAA-MM-DD`** (data da edição) e repetir o disparo, com o mesmo argumento, até o log mostrar "0 pendentes": cada movimento leva ~15 min e a série não cabe numa execução só |
| `producao_sih.R` | Produção hospitalar (SIH) desde 01/2022: (a) AIH de todos os estabelecimentos de PE por competência, CNES, município de atendimento e de residência, procedimento, caráter da internação e tipo de AIH (`dados/saida/sih_aih_pe.parquet`), para partos, eletivas e internações; (b) atos profissionais (SP) das unidades validadas, incluindo OPM e exames na internação (`dados/saida/sih_servicos.parquet`) |
| `indicadores.R` | Junta as bases e gera `dados/saida/indicadores.{parquet,csv}` (formato longo: COMPETENCIA, CNES, CO_MUNICIPIO, BASE_MUNICIPIO, INDICADOR, VALOR, CO_MUNICIPIO_RES), `especialidades.{parquet,csv}` e as dimensões (`dim_*.csv`). Roda ao fim de cada workflow. Regras de cada indicador em `referencias/dim_indicador.csv` |
| `dados/saida/atualizacao.csv` | Último mês de cada fonte (CNES, SIA, SIH) e data e hora (Recife) em que a base mudou pela última vez |
| `utils.R` | Funções comuns (FTP, leitura de .dbc, gravação) |
| `referencias/municipios_regiao_saude_pe.csv` | Município → Região de Saúde/GERES |
| `referencias/estabelecimentos_validados.csv` | **Lista oficial validada pela SES (16/10/2026)**. Os indicadores de "hospitais da rede própria" usam REDE_PROPRIA_ESTADUAL + ESTADUAL_ADM_INDIRETA: CNES, tipo (HOSPITAL/UPAE/UPA) e vínculo (REDE_PROPRIA_ESTADUAL, ESTADUAL_ADM_INDIRETA, REFERENCIA_FORA_DA_REDE) e modelo de gestão (MODELO_GESTAO: 06 grandes, Gestão direta, OSS, Administração indireta, Desativado; validado pela SES em 13/11/2026). Editar este arquivo para incluir ou retirar unidades. |
| `dados/referencias/cnes_candidatos.csv` | Lista candidata (para validação da SES) |
| `dados/referencias/cnes_nomes_pe.csv` | Cache de nome e tipo (API de dados abertos do CNES) dos estabelecimentos de PE fora da lista validada, usado na `dim_estabelecimento.csv` |
| `dados/referencias/leitos_pe.csv` | Leitos de PE por CNES e código de leito (QT_EXIST, QT_CONTR, QT_SUS, QT_NSUS) |

## Power BI

Passo a passo de conexão, relacionamentos e medidas: [docs/guia_power_bi.md](docs/guia_power_bi.md).

## Regras

- Rede própria estadual: mantenedora no CNES = Secretaria Estadual de Saúde (CNPJ 10.572.048/0001-28), o que inclui as unidades geridas por OS.
- Leitos: contagem principal por **QT_SUS**, com QT_EXIST exibido ao lado no painel (decisão de 16/10/2026: nas UTIs estaduais muitos leitos não habilitados aparecem como não SUS). Leitos totais = UTI (adulto, neonatal, pediátrica) + enfermaria; UCI/isolamento ficam à parte.
