# Emissões de CO₂ do transporte rodoviário em Diadema e São Bernardo do Campo (2007–2025)

Projeto de extensão multidisciplinar do 4º semestre, alinhado ao **ODS 13 – Ação contra a Mudança Global do Clima**. O trabalho compara as emissões de CO₂ de automóveis, ônibus e motocicletas em dois municípios do ABC paulista, combinando ETL em Python, análise estatística, modelagem em banco de dados MySQL e uma aplicação Java de consulta e visualização dos dados.

> **Pergunta de pesquisa:** qual município emite mais CO₂ no transporte rodoviário de passageiros (automóveis, ônibus e motocicletas) e essa diferença decorre apenas do número de habitantes?

## Sumário

- [Principais resultados](#principais-resultados)
- [Dados utilizados](#dados-utilizados)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Como reproduzir a análise](#como-reproduzir-a-análise)
- [Pipeline de dados (ETL)](#pipeline-de-dados-etl)
- [Banco de dados MySQL](#banco-de-dados-mysql)
- [Aplicação Java (Data Explorer)](#aplicação-java-data-explorer)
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
| Emissões de gases (`gases_correta.csv`) | SEEG 14.0 – Observatório do Clima (dados por município) | Emissões de CO₂ por município, modal e ano |
| População (`ibge_pop.rds`) | Pacote [brpop](https://github.com/rfsaldanha/brpop), que reúne dados populacionais do IBGE | Cálculo da emissão por habitante |

**Recorte aplicado às emissões:** setor Energia; categoria Transportes; atividade Transporte de passageiros; tipo Emissão; gás CO₂ (t); municípios de código IBGE 3513801 (Diadema) e 3548708 (São Bernardo do Campo); modais Automóveis, Ônibus e Motocicletas; período 2007–2025. Da base original (378.573 registros) restam 10 registros, que geram 114 linhas após o tratamento (2 municípios × 3 modais × 19 anos).

> A análise considera apenas CO₂ (sem conversão para CO₂e). Os arquivos brutos são grandes e não ficam versionados neste repositório; veja [Como reproduzir a análise](#como-reproduzir-a-análise).

## Estrutura do repositório

Sugestão de organização:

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
└── java/                                   # aplicação Java (projeto NetBeans)
```

## Como reproduzir a análise

1. Baixe `gases_correta.csv` na pasta *Dados por município – SEEG 14.0* do Observatório do Clima e `ibge_pop.rds` no repositório do [brpop](https://github.com/rfsaldanha/brpop).
2. Abra o notebook no Google Colab e envie os dois arquivos para a pasta `/content`.
3. Execute as células em ordem. A biblioteca `pyreadr` é instalada na própria Parte II (`!pip -q install pyreadr`).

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

## Aplicação Java (Data Explorer)

A aplicação Java conecta-se ao banco `projeto_ods13` e permite **explorar os dados por consultas SQL** e **visualizá-los em gráficos**, por meio de uma interface gráfica em Swing.

> **Importante:** a implementação atual é um explorador de dados **somente leitura**. Não há botões nem comandos para incluir, alterar ou excluir registros. Embora um dos pacotes se chame `CRUD`, a aplicação **não** executa `INSERT`, `UPDATE` ou `DELETE`.

### Tecnologias

| Tecnologia | Uso |
|---|---|
| Java | Linguagem da aplicação |
| Apache NetBeans | Ambiente de desenvolvimento |
| Swing | Interface gráfica |
| JDBC – MySQL Connector/J | Conexão com o banco |
| JFreeChart 1.5.6 | Gráficos da aba VISUALIZAÇÕES |
| MySQL 8.x (via XAMPP) | Banco de dados |

### Estrutura do projeto Java

| Classe | Pacote | Responsabilidade |
|---|---|---|
| `Principal.java` | `CRUD` | Classe principal (herda de `JFrame`). Monta a interface, abre a conexão, carrega a view `vw_df_final`, executa as consultas digitadas e exporta os resultados em CSV |
| `BancoDados.java` | `BancoDados` | Comunicação com o MySQL: carrega o driver, abre e fecha a conexão, valida e executa consultas e monta os modelos de tabela |
| `Emissao.java` | `CRUD` | Representa uma linha da view `vw_df_final` (atributos e métodos *get* e *set*) |
| `PainelVisualizacoes.java` | [confirmar] | Painel com os gráficos em JFreeChart (veja [Gráficos](#gráficos-e-visualizações)) |

**Como as classes se comunicam**

- `Principal` cria um objeto `BancoDados` e o usa para conectar e consultar.
- `BancoDados.SelectDados()` lê a view `vw_df_final` e converte cada linha em um objeto `Emissao`.
- `BancoDados.ConsultaLivre()` executa uma consulta de leitura digitada pelo usuário e monta, dinamicamente, as colunas e linhas exibidas na `JTable`.
- `BancoDados.ConsultaPermitida()` verifica a consulta antes da execução: aceita apenas consultas iniciadas por `SELECT` ou `WITH`, e bloqueia comandos múltiplos e certas operações de gravação em arquivo.
- O método `ConectarBancoDados()` usa o driver `com.mysql.cj.jdbc.Driver`, com tentativa alternativa para `com.mysql.jdbc.Driver`.

**Atributos de `Emissao`:** `ibge`, `cidade`, `modal`, `ano`, `co2_t`, `populacao` e `co2PorHabitante`.

### Funcionamento da aplicação

```mermaid
flowchart LR
    X[MySQL no XAMPP] --> B["BancoDados: conexão JDBC com projeto_ods13"]
    P["Principal: interface Swing"] --> B
    B --> V["View vw_df_final"]
    V --> T["JTable: Data Explorer"]
    P --> Q["Consulta SELECT digitada"]
    Q --> B
    T --> C["Exportar CSV"]
    P --> G["Aba VISUALIZAÇÕES: gráficos"]
```

1. O usuário inicia o MySQL pelo XAMPP.
2. O usuário abre o projeto no NetBeans e executa a aplicação (o método `main()` de `Principal` inicia a interface com `EventQueue.invokeLater()`).
3. `Principal` instancia `BancoDados` e estabelece a conexão JDBC com `projeto_ods13`.
4. A aplicação carrega a view `vw_df_final` e exibe os registros na tela **Data Explorer**. A consulta inicial é:

   ```sql
   SELECT IBGE, Cidade, Modal, Ano, CO2_t, Populacao, CO2_por_habitante
   FROM vw_df_final
   ORDER BY Cidade, Modal, Ano;
   ```

5. O usuário pode digitar outras consultas `SELECT`, ordenar os resultados pelas colunas, limpar o campo e os resultados e exportar o que está na tela para CSV.

### Configuração do ambiente

**Requisitos**

- [Apache NetBeans](https://netbeans.apache.org/) com JDK compatível com o projeto [confirmar a versão do JDK].
- [XAMPP](https://www.apachefriends.org/) com o módulo **MySQL** (o phpMyAdmin **não** é necessário).
- Biblioteca **MySQL Connector/J** adicionada ao projeto.
- Biblioteca **JFreeChart 1.5.6** adicionada ao projeto.

**1. Iniciar o MySQL**

Abra o painel de controle do XAMPP e clique em **Start** no módulo **MySQL**. Mantenha-o em execução enquanto usar a aplicação.

**2. Preparar o banco**

Execute o script [`sql/projeto_ods13_mysql.sql`](sql/projeto_ods13_mysql.sql), que cria as tabelas e as views e carrega os 114 registros (veja [Banco de dados MySQL](#banco-de-dados-mysql)). Em um terminal, na pasta `bin` do MySQL do XAMPP (por padrão, `C:\xampp\mysql\bin` no Windows):

```bash
mysql -u root -p --default-character-set=utf8mb4 < caminho/para/projeto_ods13_mysql.sql
```

Se a senha do `root` estiver vazia, pressione Enter quando ela for solicitada.

> **Atenção:** o script começa com `DROP DATABASE IF EXISTS projeto_ods13`, que **apaga** o banco anterior com esse nome antes de recriá-lo. Execute-o somente se estiver ciente dessa substituição.

> Versões recentes do XAMPP costumam trazer o MariaDB no lugar do MySQL. Confira a versão do servidor com `SELECT VERSION();` e, se o script apresentar erro, verifique a compatibilidade.

### Configuração da conexão JDBC

A conexão está definida na classe `BancoDados.java`. Os parâmetros atuais são:

```java
String serverName = "localhost:3306";
String mydatabase = "projeto_ods13";

String url = "jdbc:mysql://" + serverName + "/" + mydatabase
        + "?useUnicode=true&characterEncoding=UTF-8";

String username = "root";
String password = "";
```

| Parâmetro | Valor atual |
|---|---|
| Servidor | `localhost` |
| Porta | `3306` |
| Banco | `projeto_ods13` |
| Usuário | `root` |
| Senha | vazia |

> **Segurança:** o usuário `root` com senha vazia corresponde apenas à configuração do XAMPP no ambiente de desenvolvimento. Não use essa configuração em outros ambientes. Se o seu MySQL tiver senha ou outra porta, altere esses valores em `BancoDados.java`.

### Como compilar e executar

O tipo de build do projeto (Ant ou outro) ainda não foi verificado. Por isso, o procedimento abaixo usa a interface do NetBeans e não traz comandos de terminal para compilar.

1. No NetBeans, abra **File → Open Project** e selecione a pasta do projeto em `java/`.
2. Clique com o botão direito no projeto e abra **Properties → Libraries**. Confira se o **MySQL Connector/J** e o **JFreeChart 1.5.6** estão listados. Se faltar algum, use **Add JAR/Folder** (ou **Add Library**) para incluí-lo.
3. Abra `BancoDados.java` e confira se os parâmetros de conexão correspondem ao seu ambiente.
4. Garanta que o MySQL está iniciado no XAMPP e que o banco foi criado com o script.
5. Clique com o botão direito no projeto e escolha **Clean and Build** para compilar.
6. Execute com **Run** (botão ▶ ou tecla F6). A classe principal é `Principal`, do pacote `CRUD`.

### Erros comuns

| Mensagem ou sintoma | Causa provável | O que fazer |
|---|---|---|
| `Communications link failure` ou conexão recusada | MySQL não está iniciado, ou a porta é diferente de 3306 | Inicie o MySQL no XAMPP e confira `serverName` |
| `Unknown database 'projeto_ods13'` | O script SQL ainda não foi executado | Execute `projeto_ods13_mysql.sql` |
| `Access denied for user 'root'@'localhost'` | Usuário ou senha diferentes dos configurados | Ajuste `username` e `password` em `BancoDados.java` |
| `ClassNotFoundException: com.mysql.cj.jdbc.Driver` | Connector/J não foi adicionado ao projeto | Adicione o JAR em **Properties → Libraries** |
| Erro ao abrir a aba de gráficos (classes `org.jfree...` não encontradas) | JFreeChart não foi adicionado ao projeto | Adicione a biblioteca JFreeChart 1.5.6 |
| Consulta recusada | A consulta não começa com `SELECT` ou `WITH`, ou tem comandos múltiplos | Digite uma única consulta de leitura |

### Funcionalidades disponíveis

- Carregamento automático da view `vw_df_final` ao abrir a aplicação.
- Digitação e execução de consultas SQL de leitura (`SELECT` e `WITH`).
- Exibição dos resultados em uma tabela (`JTable`).
- Ordenação dos resultados pelas colunas.
- Limpeza do campo SQL e dos resultados.
- Exportação dos resultados exibidos para CSV.
- Aba **VISUALIZAÇÕES** com gráficos.

### Gráficos e visualizações

A aba **VISUALIZAÇÕES** foi desenvolvida com JFreeChart 1.5.6 e reúne cinco gráficos:

1. Evolução das emissões totais de CO₂, por município, com linhas de tendência linear.
2. Evolução das emissões de CO₂ por habitante, por município, com linhas de tendência linear.
3. Média das emissões por município e modalidade de transporte.
4. Média das emissões totais por município.
5. Média das emissões por habitante por município.

> [Detalhar a implementação (classe `PainelVisualizacoes`, consultas utilizadas por gráfico) depois de conferir o código-fonte.]

### Exportação de resultados

O botão de exportação grava em CSV os resultados que estão na tabela. [Confirmar no código: nome e local do arquivo gerado, separador e codificação.]

### Observações e limitações da aplicação Java

- A aplicação é de **leitura**: não inclui, altera nem exclui registros.
- O acesso depende de o MySQL estar em execução e de o banco `projeto_ods13` existir.
- As credenciais estão no código-fonte (`BancoDados.java`) e correspondem ao ambiente de desenvolvimento.
- [Confirmar: tipo de build do projeto NetBeans, versão do JDK e dependências exatas do JFreeChart.]

## Limitações

- A população vem do pacote brpop, que combina censos, a Contagem de 2007 e estimativas anuais. Há mudança de base em anos de Censo (quedas em 2010 e 2022) e valores idênticos em 2022 e 2023, o que afeta o indicador por habitante. Os valores ainda não foram conferidos diretamente nas tabelas do IBGE.
- A análise cobre apenas dois municípios, três modais e CO₂ (sem CO₂e).
- Os modais incluem veículos particulares: os resultados referem-se ao transporte rodoviário de passageiros, e não apenas ao transporte público.
- A regressão linear simples tem baixo poder explicativo na maior parte das séries e não estabelece causalidade.

## Equipe

| Nome | RA | Responsabilidade |
|---|---|---|
| [Nome] | [RA] | [ex.: Estatística / ETL] |
| [Nome] | [RA] | [ex.: Banco de dados] |
| [Nome] | [RA] | [ex.: Java] |

[Curso] – [Instituição] – [Semestre/ano]

## Referências

- OBSERVATÓRIO DO CLIMA. **SEEG – Sistema de Estimativas de Emissões e Remoções de Gases de Efeito Estufa**: dados por município – SEEG 14.0. 2026.
- SALDANHA, Raphael. **brpop**: Brazilian population estimates. Pacote R. Disponível em: <https://github.com/rfsaldanha/brpop>.
- INSTITUTO BRASILEIRO DE GEOGRAFIA E ESTATÍSTICA (IBGE). **Estatísticas sociais: população**. Disponível em: <https://www.ibge.gov.br/estatisticas/sociais/populacao.html>.
- ORGANIZAÇÃO DAS NAÇÕES UNIDAS (ONU). **Transformando nosso mundo**: a Agenda 2030 para o Desenvolvimento Sustentável. 2015.
- MORETTIN, Pedro A.; BUSSAB, Wilton O. **Estatística básica**. 9. ed. São Paulo: Saraiva, 2017.

## Licença

[Defina a licença do código, por exemplo MIT. Verifique também os termos de uso dos dados do SEEG e do brpop antes de redistribuir arquivos.]
