# Perfil Demográfico e Clínico de Pacientes

Dashboard desenvolvido por Denis W. da Silva no **Microsoft Power BI** para análise estatística e demográfica de uma base de pacientes. O relatório apresenta medidas de tendência central e dispersão, além da distribuição de características demográficas e clínicas, com filtros interativos para exploração dos dados. A elaboração deste projeto foi inspirada no Capítulo 11 do curso *Microsoft Power BI Para Business Intelligence e Data Science*, da Data Science Academy (DSA).

## Visualização

![Perfil Demográfico e Clínico de Pacientes](print_dashboard.png)

## Objetivos

- Explorar características demográficas e clínicas dos pacientes.
- Analisar medidas de tendência central, como média, mediana e moda.
- Avaliar a dispersão dos dados por meio de variância, desvio padrão e coeficiente de variação.
- Investigar a distribuição dos pacientes por tipo sanguíneo e estado civil.
- Permitir a exploração de diferentes recortes da base por meio de filtros interativos.

## Funcionalidades

- **Filtros interativos:** segmentação dos pacientes por altura, faixa etária e peso, com atualização dinâmica dos indicadores e visualizações.
- **Resumo estatístico:** tabela comparativa de peso, idade e altura, apresentando média, mediana, moda, variância, desvio padrão e coeficiente de variação.
- **Distribuição por tipo sanguíneo:** gráfico de colunas com a quantidade de pacientes em cada categoria e cartão com o tipo sanguíneo mais frequente.
- **Distribuição por estado civil:** gráfico de colunas com a quantidade de pacientes por estado civil e cartão com a categoria mais frequente.
- **Total de pacientes:** indicador da quantidade de registros que atendem aos filtros selecionados, acompanhado de sua proporção em relação ao total da base.

## Preparação dos Dados

Os dados foram importados de um arquivo CSV (`dados_pacientes.csv`) por meio do Power Query, com as seguintes etapas:

1. Importação do arquivo CSV, utilizando vírgula como delimitador e codificação UTF-8.
2. Promoção da primeira linha para cabeçalhos.
3. Definição dos tipos de dados:
   - `id_paciente`, `idade(anos)`, `altura(cm)` e `peso(kg)`: número inteiro.
   - `tipo_sanguineo` e `estado_civil`: texto.

## Medidas DAX

As medidas DAX foram utilizadas para calcular as estatísticas apresentadas no relatório e alimentar a tabela de resumo dinâmico.

### Tabela de resumo estatístico

Foi criada uma tabela auxiliar chamada `Linhas_Resumo`, por meio de `DATATABLE`, contendo as métricas e sua respectiva ordem de exibição:

```dax
Linhas_Resumo =
DATATABLE(
    "Métrica", STRING,
    "Ordem", INTEGER,
    {
        {"Média", 1},
        {"Mediana", 2},
        {"Moda", 3},
        {"Variância (²)", 4},
        {"Desvio Padrão", 5},
        {"Coeficiente de Variação (%)", 6}
    }
)
```

As medidas `Peso`, `Idade` e `Altura` utilizam `SWITCH` e `SELECTEDVALUE` para selecionar dinamicamente o cálculo correspondente à métrica exibida na tabela.

### Medidas estatísticas

Foram criadas medidas para calcular as seguintes estatísticas das variáveis `peso(kg)`, `idade(anos)` e `altura(cm)`:

| Estatística | Função ou cálculo utilizado |
|---|---|
| Média | `AVERAGE` |
| Mediana | `MEDIAN` |
| Moda | `SUMMARIZE`, `TOPN` e `MAXX` |
| Variância amostral | `VAR.S` |
| Desvio padrão amostral | `STDEV.S` |
| Coeficiente de variação | Desvio padrão amostral dividido pela média, multiplicado por 100 |

As medidas de moda também foram utilizadas para identificar as categorias mais frequentes de tipo sanguíneo e estado civil. Para isso, foi empregada a combinação de `SUMMARIZE`, `TOPN` e `MAXX`, agrupando os registros e ordenando-os pela frequência.

### Porcentagem do total

A medida `Porcentagem_do_Total` calcula a proporção de pacientes correspondente ao contexto de filtros atual em relação ao total de registros da base, utilizando `DIVIDE`, `CALCULATE` e `ALL`.

## Arquivos do Projeto

| Arquivo | Descrição |
|---|---|
| `Perfil_Demografico_e_Clinico_de_Pacientes.pbix` | Arquivo do relatório desenvolvido no Power BI. |
| `dados_pacientes.csv` | Dataset utilizado na análise. |
| `Instrucoes_Medidas_de_dispersao.pdf` | Material de instruções sobre medidas de dispersão. |
| `Instrucoes_Medidas_de_posicao.pdf` | Material de instruções sobre medidas de posição. |
| `print_dashboard.png` | Captura de tela do dashboard. |

## Como utilizar

1. Baixe os arquivos deste repositório.
2. Abra o arquivo `Perfil_Demografico_e_Clinico_de_Pacientes.pbix` no Power BI Desktop.
3. Para atualizar os dados, abra o Power Query e acesse **Página Inicial → Gerenciar Parâmetros**.
4. Configure `CaminhoDataset` com o caminho completo do arquivo `dados_pacientes.csv` em seu computador.
5. Confirme a alteração e selecione **Fechar e Aplicar**.

**Observação:** o relatório já contém os dados carregados. A configuração do parâmetro é necessária apenas para atualizar a fonte de dados.