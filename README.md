# MVP — Estrutura Econômica das Unidades da Federação (2002–2023)

[![Python](https://img.shields.io/badge/Python-3.x-blue)](https://www.python.org/)
[![Fonte](https://img.shields.io/badge/Dados-IBGE%2FSIDRA-green)](https://sidra.ibge.gov.br/tabela/5938)
[![Análise](https://img.shields.io/badge/Tipo-Análise%20Exploratória-orange)](#objetivo)

## Visão geral

Este projeto realiza uma análise exploratória da estrutura econômica das 27 Unidades da Federação brasileiras, considerando os anos de **2002 a 2023**, conforme disponibilidade dos dados.

A análise utiliza o **Valor Adicionado Bruto (VAB)** para descrever a composição da atividade econômica, comparar diferenças entre estados e ao longo do tempo, avaliar a qualidade dos dados e preparar uma base analítica reproduzível.

> Os valores são apresentados a preços correntes. Portanto, diferenças entre anos podem refletir variações de preços, quantidades e mudanças na estrutura econômica; não devem ser interpretadas diretamente como crescimento real.

## Objetivos e hipóteses

- Descrever a composição do VAB nas Unidades da Federação.
- Comparar valores absolutos e participações relativas dos componentes.
- Identificar diferenças entre os estados e mudanças ao longo do período.
- Diagnosticar ausências, duplicidades, cobertura territorial e valores extremos.
- Documentar decisões de tratamento e preservar os dados originais.

Hipóteses exploradas:

- **H1:** a composição do VAB diverge entre as Unidades da Federação.
- **H2:** a participação dos componentes do VAB se altera entre o primeiro e o último ano do período.
- **H3:** as UFs líderes em VAB absoluto não são necessariamente as líderes em participação relativa dentro da economia estadual.

O projeto é descritivo: não possui variável-alvo preditiva, treinamento de modelo ou divisão treino/teste.

## Fonte dos dados

- **Instituição:** Instituto Brasileiro de Geografia e Estatística (IBGE).
- **Base:** Sistema IBGE de Recuperação Automática (SIDRA).
- **Tabela:** 5938 — PIB, impostos e VAB total e por atividade econômica.
- **Recorte territorial:** nível 3 — Unidades da Federação.
- **Período:** 2002–2023.
- **Consulta:** API pública do SIDRA, por meio da biblioteca `sidrapy`.

Links:
- [Tabela 5938 — SIDRA/IBGE](https://sidra.ibge.gov.br/tabela/5938)
- [Ajuda e documentação da API SIDRA](https://sidra.ibge.gov.br/ajuda)

## Dicionário de dados

| Campo | Código SIDRA | Descrição |
|---|---:|---|
| `Codigo_Estado` | D1C | Código territorial da UF |
| `Estado` | D1N | Nome da Unidade da Federação |
| `Ano` | D2N | Ano de referência |
| `VAB_Total` | 498 | Valor Adicionado Bruto total |
| `Agropecuaria` | 513 | VAB da Agropecuária |
| `Industria` | 517 | VAB da Indústria |
| `Servicos_Exclusive_Admin` | 6575 | VAB dos Serviços exclusive Administração Pública |
| `Administracao_Publica` | Derivada | Componente residual calculado a partir do VAB total |
| `Part_*` | Derivada | Participação percentual de cada componente no VAB total |

**Atenção conceitual:** a variável SIDRA 6575 corresponde a Serviços exclusive Administração Pública. A Administração Pública é calculada separadamente como residual. Não se deve classificar todo esse residual como Serviços.

## Tecnologias utilizadas

- Python
- pandas
- NumPy
- sidrapy
- Plotly
- ipywidgets
- Jupyter Notebook / Google Colab

## Estrutura do projeto

```text
.
├── MVP Análise de Dados e Boas Práticas.ipynb
└── README.md
```

O notebook concentra a extração, o tratamento, as validações, a análise exploratória, as visualizações e a documentação das decisões metodológicas.

## Como executar

### Opção 1 — Google Colab

1. Baixe ou clone este repositório.
2. Acesse o [Google Colab](https://colab.research.google.com/).
3. Faça upload do arquivo `MVP Análise de Dados e Boas Práticas.ipynb` ou abra-o a partir do GitHub.
4. Execute as células em ordem, de cima para baixo.
5. Autorize a conexão com a internet para consultar a API pública do SIDRA.
6. Confira as mensagens de validação, tabelas e gráficos gerados.

### Opção 2 — Ambiente local

1. Instale Python 3.
2. Clone o repositório:

   ```bash
   git clone URL_DO_SEU_REPOSITORIO
   cd NOME_DO_REPOSITORIO
   ```

3. (Recomendado) Crie e ative um ambiente virtual:

   ```bash
   python -m venv .venv
   ```

   Windows:

   ```bash
   .venv\Scripts\activate
   ```

   Linux/macOS:

   ```bash
   source .venv/bin/activate
   ```

4. Instale as dependências:

   ```bash
   pip install sidrapy==0.1.4 pandas numpy plotly ipywidgets jupyter
   ```

5. Inicie o Jupyter:

   ```bash
   jupyter notebook
   ```

6. Abra o notebook e execute todas as células em sequência.

O notebook também contém comandos de instalação das bibliotecas. Em ambientes gerenciados, como Colab, pode ser necessário reiniciar o ambiente após a instalação de pacotes.

## Etapas do processamento

1. **Extração:** consulta à tabela 5938 do SIDRA para todas as UFs e anos de 2002 a 2023.
2. **Preservação:** armazenamento da resposta original em `dados_brutos`.
3. **Tratamento:** conversão dos valores, seleção das variáveis, organização em formato UF-ano e ordenação.
4. **Validação:** verificação de colunas obrigatórias, duplicidades na chave UF-ano, ausências e cobertura territorial.
5. **Análise exploratória:** estatísticas descritivas, frequências, distribuições, valores extremos e relações entre variáveis.
6. **Modelagem analítica:** cálculo do componente residual de Administração Pública e das participações percentuais.
7. **Comparação:** análise da composição agregada, rankings absolutos e relativos e evolução por UF.
8. **Conclusão:** discussão das hipóteses, limitações e oportunidades de evolução.

## Bases produzidas no notebook

- `dados_brutos`: resposta original retornada pela API SIDRA.
- `base_origem`: dados tratados e organizados por UF e ano, sem os componentes derivados.
- `base_modelada`: base analítica com Administração Pública residual, participações percentuais e verificações da soma das participações.
- `historico`: agregação anual dos valores e participações dos componentes.

## Regras de qualidade e decisões metodológicas

- A chave esperada da base tratada é `Codigo_Estado` + `Ano`.
- A cobertura de referência é de 27 UFs por ano; anos com cobertura inferior devem ser considerados na interpretação dos agregados.
- Valores não convertíveis são tratados como ausentes, sem imputação.
- Registros ausentes são mantidos para evitar fabricar valores econômicos.
- Valores extremos são sinalizados pelo critério de 1,5 IQR, mas não são automaticamente considerados erros.
- A winsorização é apresentada apenas como comparação; os valores originais são mantidos na base analítica.
- Administração Pública é calculada como residual: VAB total menos Agropecuária, Indústria e Serviços exclusive Administração Pública.
- As participações são calculadas em relação ao VAB total estadual.
- A soma das participações é verificada em relação a 100%.

## Visualizações

O notebook utiliza Plotly para produzir visualizações interativas, incluindo:

- Histogramas com boxplot marginal para os componentes do VAB.
- Gráficos de dispersão entre VAB total e componentes setoriais.
- Gráfico de área da composição do VAB agregado ao longo do tempo.
- Rankings por valores absolutos no último ano disponível.
- Rankings por participação relativa de cada componente.
- Gráfico interativo para acompanhar a evolução da composição do VAB por UF.

## Limitações

- Os valores estão a preços correntes e não isolam o efeito da inflação.
- A cobertura territorial pode variar entre os anos.
- A variável Administração Pública é estimada por diferença e herda eventuais ausências e erros dos componentes utilizados.
- Valores extremos podem representar diferenças reais de escala econômica.
- As associações observadas são descritivas e não demonstram causalidade.
- Não foram realizadas inferência estatística ou modelagem preditiva.
- A série está sujeita a revisões e atualizações do IBGE/SIDRA.

## Próximos passos

- Consultar as notas metodológicas e revisões da tabela 5938.
- Incorporar séries deflacionadas ou índices de volume para investigar crescimento real.
- Investigar registros ausentes e resíduos negativos.
- Adicionar variáveis socioeconômicas caso o escopo passe a investigar fatores associados à estrutura econômica.
- Evoluir a organização do projeto com pastas específicas para notebooks, documentação, dados e scripts reutilizáveis.

## Referências

1. IBGE/SIDRA — [Tabela 5938](https://sidra.ibge.gov.br/tabela/5938).
2. IBGE/SIDRA — [Ajuda e documentação da API](https://sidra.ibge.gov.br/ajuda).
3. Python — [Documentação](https://docs.python.org/3/).
4. sidrapy — [PyPI](https://pypi.org/project/sidrapy/).
5. pandas — [Documentação](https://pandas.pydata.org/).
6. NumPy — [Documentação](https://numpy.org/).
7. Plotly — [Documentação Python](https://plotly.com/python/).

---

**Observação:** ferramentas de inteligência artificial foram utilizadas como apoio técnico na revisão da estrutura do notebook, organização do código e implementação de rotinas de análise e validação.
