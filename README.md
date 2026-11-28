# Emissões de CO₂ do transporte rodoviário em Diadema e São Bernardo do Campo (2007–2025)

Projeto de extensão multidisciplinar do 4º semestre, alinhado ao **ODS 13 – Ação contra a Mudança Global do Clima**. O trabalho compara as emissões de CO₂ de automóveis, ônibus e motocicletas em dois municípios do ABC paulista, combinando ETL em Python, análise estatística, modelagem em banco de dados MySQL e integração com Java.

> **Pergunta de pesquisa:** qual município emite mais CO₂ no transporte rodoviário de passageiros (automóveis, ônibus e motocicletas) e essa diferença decorre apenas do número de habitantes?

## Sumário

- [Principais resultados](#principais-resultados)
- [Dados utilizados](#dados-utilizados)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Como reproduzir a análise](#como-reproduzir-a-análise)
- [Pipeline de dados (ETL)](#pipeline-de-dados-etl)
- [Banco de dados MySQL](#banco-de-dados-mysql)
- [Parte em Java](#parte-em-java)
- [Limitações](#limitações)
- [Equipe](#equipe)
- [Referências](#referências)

## Principais resultados

Valores médios anuais de 2007 a 2025 (19 anos):

| Indicador | Diadema | São Bernardo do Campo |
|---|---:|---:|
| Emissão total média | 138.967,74 t | 352.210,01 t |
| Emissão média por habitante | 0,3436 t/hab. | 0,4345 t/hab. |
| CV da emissão total | 11,88% | 14,21% |
| CV da emissão por habitante | 12,96% | 16,20% |
| Variação 2007 → 2025 (total) | −10,45% | −2,40% |
| Variação 2007 → 2025 (por habitante) | −14,18% | −9,34% |
| R² da regressão linear (total) | 0,2050 | 0,1530 |
| R² da regressão linear (por habitante) | 0,2836 | 0,2329 |

- São Bernardo do Campo emite mais, em volume e por habitante; a diferença **não** se explica apenas pelo tamanho da população.
- Os automóveis são o principal modal nas duas cidades.
- As emissões diminuíram entre 2007 e 2025, mas com oscilações: a comparação entre dois anos não significa queda contínua.
- O R² é baixo na maior parte das séries. A exceção é a série de ônibus de São Bernardo do Campo (R² = 0,5712). A regressão indica direção de tendência e **não** explica causas.

O relatório completo está em [`docs/`](docs/).

## Dados utilizados

| Base | Fonte | Uso |
|---|---|---|
| Emissões de gases (`gases_correta.csv`) | SEEG 14.0 – Observatório do Clima (dados por município) | Emissões de CO₂ por município, modal e ano | # Base de dados já tratada
| População (`ibge_pop.rds`) | Pacote [brpop](https://github.com/rfsaldanha/brpop), que reúne dados populacionais do IBGE | Cálculo da emissão por habitante |

**Recorte aplicado às emissões:** setor Energia; categoria Transportes; atividade Transporte de passageiros; tipo Emissão; gás CO₂ (t); municípios de código IBGE 3513801 (Diadema) e 3548708 (São Bernardo do Campo); modais Automóveis, Ônibus e Motocicletas; período 2007–2025. Da base original (378.573 registros) restam 10 registros, que geram 114 linhas após o tratamento (2 municípios × 3 modais × 19 anos).

> A análise considera apenas CO₂ (sem conversão para CO₂e). Os arquivos brutos são grandes e não ficam versionados neste repositório; veja [Como reproduzir a análise](#como-reproduzir-a-análise).

## Estrutura do repositório

```
.
├── README.md
├── notebooks/
│   └── Projeto_de_Extensao_ODS_13.ipynb   # ETL e análise estatística (Google Colab)
├── data/
│   ├── raw/                                # gases_correta.csv e ibge_pop.rds (não versionados)
│   └── processed/
│       ├── transporte_co2_formato_longo.csv
│       ├── transporte_co2_agregado.csv
│       ├── transporte_co2_por_cidade_ano.csv
│       ├── populacao_municipios_2007_2025.csv
│       └── df_final.csv                    # base final (114 registros)
├── sql/
│   └── projeto_ods13_mysql.sql             # criação, carga, views e consultas de validação
├── docs/
│   └── Artigo_Estatistica_ODS13_Diadema_SBC.pdf
└── java/                                   # integração com o banco (em desenvolvimento)
```

## Como reproduzir a análise

1. Baixe `gases_correta.csv` em https://drive.google.com/drive/folders/1bomxHt0JxT2A8JD7S2MixFFwDacoo5le?usp=sharing
   e `ibge_pop.rds` no repositório do [brpop](https://github.com/rfsaldanha/brpop).
3. Abra o notebook no Google Colab e envie os dois arquivos para a pasta `/content`.
4. Execute as células em ordem. A biblioteca `pyreadr` é instalada na própria Parte II (`!pip -q install pyreadr`).

Bibliotecas: `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn` e `pyreadr`.

## Pipeline de dados (ETL)

O notebook segue o padrão extração, transformação e carga e está dividido em quatro partes:

| Parte | O que faz | Resultado |
|---|---|---|
| **I – Emissões** | Leitura em blocos de 25.000 linhas, inspeção de qualidade (nulos, duplicados, valores únicos), filtragem, validação dos anos anteriores a 2007, conversão para formato longo e agregação; estatística descritiva e regressão por município | `transporte_co2_formato_longo.csv` (190 linhas), `transporte_co2_agregado.csv` (114), `transporte_co2_por_cidade_ano.csv` (38) |
| **II – População** | Leitura do `ibge_pop.rds`, filtro dos municípios e de 2007–2025, conferência de anos ausentes | `populacao_municipios_2007_2025.csv` (38) |
| **III – Integração** | Junção emissões × população por `IBGE` e `Ano` (equivalente a um `LEFT JOIN`) e cálculo do CO₂ por habitante | `df_final.csv` (114) |
| **IV – Consolidação** | Total dos três modais por município e ano, comparação 2007–2025, regressões, R² e gráficos | Tabela de 38 registros |

Indicadores:

```
CO₂ por habitante (modal) = CO₂ do modal (t) ÷ População
CO₂ total por habitante   = (CO₂ Automóveis + CO₂ Ônibus + CO₂ Motocicletas) ÷ População
```

**Estatística descritiva:** média, mediana, moda, variância, desvio padrão e coeficiente de variação (variância e desvio padrão calculados com divisor *n*). **Regressão linear simples** do indicador sobre o ano, com r, R² e valor-p.

## Banco de dados MySQL

O script [`sql/projeto_ods13_mysql.sql`](sql/projeto_ods13_mysql.sql) (MySQL 8.0.16 ou superior) cria o banco `projeto_ods13` com quatro tabelas relacionadas por chaves estrangeiras, carrega os 114 registros e cria duas views.

| Objeto | Conteúdo |
|---|---|
| `municipio` | Código IBGE, nome e UF |
| `modal` | Automóveis, Ônibus e Motocicletas |
| `populacao` | População por município e ano |
| `emissao` | CO₂ (t) por município, modal e ano |
| `vw_df_final` | Mesmas colunas do `df_final.csv`, com `CO2_por_habitante` calculado |
| `vw_total_municipio_ano` | Total dos três modais e emissão total por habitante |

```bash
mysql -u <usuario> -p --default-character-set=utf8mb4 < sql/projeto_ods13_mysql.sql
```

> O script executa `DROP DATABASE IF EXISTS projeto_ods13`, o que apaga um banco existente com esse nome. Ao final do arquivo há consultas de validação comentadas; por exemplo, a média anual de emissão total deve ser 138.967,74 t para Diadema e 352.210,01 t para São Bernardo do Campo.

## Parte em Java

*Em desenvolvimento.* Esta parte integra o banco MySQL a uma aplicação Java. Descreva aqui, quando estiver pronta: como compilar, como configurar a conexão e o que a aplicação faz.

## Limitações

- A população vem do pacote brpop, que combina censos, a Contagem de 2007 e estimativas anuais. Há mudança de base em anos de Censo (quedas em 2010 e 2022) e valores idênticos em 2022 e 2023, o que afeta o indicador por habitante. Os valores ainda não foram conferidos diretamente nas tabelas do IBGE.
- A análise cobre apenas dois municípios, três modais e CO₂ (sem CO₂e).
- Os modais incluem veículos particulares: os resultados referem-se ao transporte rodoviário de passageiros, e não apenas ao transporte público.
- A regressão linear simples tem baixo poder explicativo na maior parte das séries e não estabelece causalidade.

## Equipe

| Nome | 
|---|
| Bianca Gonçalves Batista |
| Fernanda Ruiz Silva |
| Julia Barros Freitas |
| Kaique Silva Gonçalves |
| Livia Mariano Teixeira |
| Sabrina Pereira de Oliveira |

Informática para Negócios – Fatec SBC Adib Moisés Dib – 4 semestre / 2026

## Referências

- OBSERVATÓRIO DO CLIMA. **SEEG – Sistema de Estimativas de Emissões e Remoções de Gases de Efeito Estufa**: dados por município – SEEG 14.0. 2026.
- SALDANHA, Raphael. **brpop**: Brazilian population estimates. Pacote R. Disponível em: <https://github.com/rfsaldanha/brpop>.
- INSTITUTO BRASILEIRO DE GEOGRAFIA E ESTATÍSTICA (IBGE). **Estatísticas sociais: população**. Disponível em: <https://www.ibge.gov.br/estatisticas/sociais/populacao.html>.
- ORGANIZAÇÃO DAS NAÇÕES UNIDAS (ONU). **Transformando nosso mundo**: a Agenda 2030 para o Desenvolvimento Sustentável. 2015.
- MORETTIN, Pedro A.; BUSSAB, Wilton O. **Estatística básica**. 9. ed. São Paulo: Saraiva, 2017.
