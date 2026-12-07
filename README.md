# Análise Exploratória de Dados com Python

## Sobre o projeto

Este projeto foi desenvolvido como parte do desafio **"Investigue uma pergunta com Python"**.

O objetivo é realizar uma análise exploratória de dados utilizando Python, aplicando técnicas de limpeza, estatística descritiva, visualização de dados e teste de hipótese.

A base escolhida contém informações sobre alunos de um cursinho preparatório, permitindo investigar possíveis relações entre os hábitos de estudo e o desempenho acadêmico.

## Integrantes

- Grace Kelly Barros Araújo dos Santos
- Nycole Maria Costa Rodrigues
- Viviane Gabriele Castro Mesquita dos Santos

## Perguntas investigadas

Durante o desenvolvimento do projeto, buscamos responder às seguintes perguntas:

1. Alunos que estudam mais horas por semana tendem a obter notas maiores?
2. Alunos que faltam mais às aulas tendem a apresentar notas menores?
3. Alunos que participaram de simulados apresentam notas diferentes daqueles que não participaram?

## Tecnologias e bibliotecas utilizadas

- Python
- Pandas: manipulação e análise dos dados.
- Matplotlib: criação de gráficos e visualizações.
- SciPy: aplicação de testes estatísticos.
- Google Colab: desenvolvimento e execução do notebook.

## Estrutura do projeto

```text
desafio-python/
│
├── dados/
│   └── cursinho_notas.csv
│
├── notebook.ipynb
│
└── README.md
```

## Preparação dos dados

Na etapa de preparação, foram realizadas algumas ações para melhorar a qualidade da base:

- Remoção de 8 registros duplicados.
- Identificação de 2 registros com idades inválidas.
- Padronização de informações categóricas.
- Identificação e verificação de valores ausentes.

Após a limpeza, a base passou de 368 para 360 registros.

## Principais resultados

### 1. Horas de estudo e notas

Foi encontrada uma correlação positiva moderada de aproximadamente **0,51**, indicando que alunos que estudam mais horas por semana tendem a apresentar notas maiores.

### 2. Faltas e notas

Foi encontrada uma correlação negativa fraca de aproximadamente **-0,18**, sugerindo uma pequena tendência de alunos com mais faltas apresentarem notas menores.

### 3. Participação em simulados e notas

Os alunos que participaram de simulados apresentaram média de **59,36**, enquanto aqueles que não participaram apresentaram média de **53,89**.

Para verificar se essa diferença era estatisticamente significativa, foi aplicado o teste t de Welch.

O resultado encontrado foi:

- Valor-p: aproximadamente **0,00000446**.
- Nível de significância: 5% (0,05).

Como o valor-p foi inferior ao nível de significância, rejeitamos a hipótese nula, identificando evidências estatísticas de diferença entre as médias dos grupos.

## Conclusão

As análises indicaram relações entre os hábitos de estudo, a frequência às aulas, a participação em simulados e o desempenho acadêmico.

Os resultados destacam a importância de acompanhar os hábitos dos estudantes e buscar estratégias que contribuam para a aprendizagem.

É importante ressaltar que as análises identificam associações e diferenças estatísticas, não comprovando relações de causa e efeito.

## Como executar o projeto

1. Acesse o notebook disponibilizado neste repositório.
2. Faça donwload do notebook.
3. Execute as células na ordem apresentada.
4. Certifique-se de que a base de dados esteja disponível na pasta `dados/`.

---

**Projeto desenvolvido em equipe como parte do desafio de análise de dados com Python.**
