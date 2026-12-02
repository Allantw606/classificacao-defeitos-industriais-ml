# Classificação Inteligente de Defeitos Industriais utilizando Machine Learning

Esteira completa de aprendizado de máquina, em um notebook Python, para **identificar e classificar o tipo de defeito em chapas de aço** a partir de 27 medições da região defeituosa (posição, tamanho, forma, luminosidade, tipo e espessura do aço).

**Aplicação.** Em uma linha de produção, as medições de cada defeito detectado podem alimentar o modelo, que devolve o tipo do defeito e o grau de confiança da resposta. Isso apoia o controle da qualidade industrial: os casos em que o modelo está seguro podem ser classificados automaticamente, e os duvidosos, encaminhados a um inspetor. É uma demonstração acadêmica e **não substitui um sistema de inspeção certificado**.

| | |
|---|---|
| **Vídeo de apresentação (YouTube)** | `https://youtu.be/fd3a6WWuntc` |
| **Notebook** | [`classificacao_defeitos_chapas_aco.ipynb`](classificacao_defeitos_chapas_aco.ipynb) (já executado, com todas as saídas) |
| **Autor** | `Allan Victor Pinheiro de Arruda ` |

## Resultados obtidos

Valores da execução registrada no notebook (semente fixa `SEED = 42`; também salvos em [`resultados/metricas.json`](resultados/metricas.json)):

| Item | Resultado |
|---|---|
| Base original | 1.941 registros, 27 medições, 7 tipos de defeito, sem valores ausentes nem duplicados |
| Após as transformações | 1.939 registros (2 removidos por inconsistência física) e 25 colunas preditoras |
| Treino / validação / teste | 1.357 / 291 / 291 registros (70% / 15% / 15%), divisão estratificada |
| Modelo selecionado na validação | Gradient Boosting (`HistGradientBoostingClassifier`) com padronização, em um `Pipeline` |
| **Acurácia no teste** | **77,32% (225 de 291)** |
| **Precisão / recall / F1-score (macro)** | **0,816 / 0,783 / 0,792** |
| Precisão / recall / F1-score (ponderados) | 0,781 / 0,773 / 0,775 |
| Validação cruzada (5 partes, treino + validação) | acurácia 80,16% (desvio 1,12%) · F1-macro 0,824 |
| Referência ingênua (tipo mais comum) | acurácia 34,71% · F1-macro 0,074 |
| Predição demonstrada | `Stains`, com 100,0% de probabilidade (tipo real: `Stains`) |

### Comparação dos modelos no conjunto de validação

| Modelo | Acurácia (treino) | Acurácia (validação) | F1-macro (validação) |
|---|---|---|---|
| **Gradient Boosting** (selecionado) | 1,000 | 0,766 | **0,758** |
| KNN (vizinhos mais próximos) | 0,822 | 0,725 | 0,750 |
| Random Forest | 1,000 | 0,739 | 0,742 |
| Regressão logística | 0,740 | 0,711 | 0,699 |
| Referência ingênua | 0,347 | 0,347 | 0,074 |

### Desempenho por tipo de defeito (teste)

| Tipo de defeito | Precisão | Recall | F1-score | Registros no teste |
|---|---|---|---|---|
| Pastry | 0,556 | 0,625 | 0,588 | 24 |
| Z_Scratch | 0,929 | 0,897 | 0,912 | 29 |
| K_Scatch | 0,981 | 0,914 | 0,946 | 58 |
| Stains | 0,846 | 1,000 | 0,917 | 11 |
| Dirtiness | 1,000 | 0,625 | 0,769 | 8 |
| Bumps | 0,689 | 0,700 | 0,694 | 60 |
| Other_Faults | 0,709 | 0,723 | 0,716 | 101 |

> **Como ler o resultado.** O modelo reconhece muito bem os riscos (`Z_Scratch`, `K_Scatch`) e as manchas (`Stains`), e erra mais entre `Bumps`, `Pastry` e a classe genérica `Other_Faults` — só entre `Bumps` e `Other_Faults` foram 31 trocas. A acurácia geral (77%) é mais que o dobro da referência ingênua (35%).

<p align="center">
  <img src="resultados/09_matriz_confusao.png" alt="Matriz de confusão no conjunto de teste" width="430">
  <img src="resultados/08_comparacao_modelos.png" alt="Comparação dos modelos na validação" width="470">
</p>

### Uso no controle da qualidade: confiança da predição

| Confiança do modelo | Registros do teste | Taxa de acerto |
|---|---|---|
| Acima de 90% | 226 (77,7%) | 86,3% |
| De 70% a 90% | 33 (11,3%) | 57,6% |
| Abaixo de 70% | 32 (11,0%) | 34,4% |

Quanto maior a confiança, maior a taxa de acerto: é o que permite usar o modelo para classificar sozinho os casos claros e sinalizar os demais para revisão humana.

## Base de dados

- **Steel Plates Faults** — UCI Machine Learning Repository, ID 198: <https://archive.ics.uci.edu/dataset/198/steel+plates+faults>
- 1.941 registros de defeitos em chapas de aço, com 27 atributos numéricos e 7 colunas binárias que indicam o tipo do defeito: `Pastry`, `Z_Scratch`, `K_Scatch`, `Stains`, `Dirtiness`, `Bumps` e `Other_Faults`.
- **Citação:** Buscema, M., Terzi, S. & Tastle, W. (2010). *Steel Plates Faults* [Dataset]. UCI Machine Learning Repository. <https://doi.org/10.24432/C5J88N>
- **Licença da base:** Creative Commons Attribution 4.0 International (CC BY 4.0).
- Os arquivos oficiais estão na pasta [`dados/`](dados/), **sem nenhuma alteração**: `Faults.NNA` (dados) e `Faults27x7_var` (nomes das colunas). Detalhes e códigos de verificação em [`dados/LEIA-ME.md`](dados/LEIA-ME.md).

## Etapas da esteira

| Requisito da atividade | Onde está no notebook | O que foi feito |
|---|---|---|
| Base de classificação da UCI ou do Kaggle | Seção 2 | Identificação, origem, citação, licença e dicionário de dados da base Steel Plates Faults |
| Estatísticas descritivas gerais | Seção 3 | Análise exploratória: `describe()`, tipos, ausentes, duplicados, distribuição das classes, assimetria, histogramas, correlação e diagramas de caixa por tipo de defeito |
| Transformação em colunas | Seções 4 e 7 | Alvo único `tipo_defeito`, remoção de 2 colunas redundantes, logaritmo em 3 colunas assimétricas e padronização com `StandardScaler` |
| Transformação em linhas | Seção 5 | Remoção de duplicados e de 2 registros fisicamente inconsistentes |
| Subconjuntos de treino, validação e teste | Seção 6 | Divisão estratificada 70% / 15% / 15%, feita após as transformações, com conferência de não sobreposição |
| Treinamento e avaliação de um modelo | Seções 7 e 8 | 4 modelos e uma referência ingênua comparados na validação; o selecionado é avaliado uma única vez no teste |
| Matriz de confusão e acurácia | Seção 8 | Acurácia, precisão, recall e F1-score (gerais e por tipo), matriz de confusão e validação cruzada |
| Predição do modelo implantado | Seção 9 | Modelo salvo com `joblib`, recarregado do disco e usado para classificar um defeito |

O conferimento item a item está em [`docs/CHECKLIST_REQUISITOS.md`](docs/CHECKLIST_REQUISITOS.md).

### Transformações e suas justificativas

| Transformação | Justificativa |
|---|---|
| Unir as 7 colunas binárias em uma coluna `tipo_defeito` | Um classificador multiclasse precisa de um único alvo; cada linha tem exatamente um tipo marcado |
| Remover `TypeOfSteel_A400` | É sempre o complemento de `TypeOfSteel_A300` (as duas somam 1) |
| Remover `Pixels_Areas` | A base já traz a mesma informação em `LogOfAreas` |
| Logaritmo em `X_Perimeter`, `Y_Perimeter` e `Sum_of_Luminosity` | São as colunas mais assimétricas, com valores em várias ordens de grandeza |
| Padronização (`StandardScaler`) no `Pipeline` | Coloca as medições na mesma escala; é ajustada somente com o treino |
| Remover registros com luminosidade média fora do intervalo [mínima, máxima] | Relação fisicamente impossível: indica erro de medição ou de digitação (2 registros) |

### Cuidados contra vazamento de dados

1. As transformações em colunas e em linhas são regras fixas, sem parâmetros aprendidos dos dados.
2. A padronização fica dentro do `Pipeline` e é ajustada apenas com o treino.
3. A escolha do modelo usa somente o conjunto de validação.
4. O conjunto de teste fica isolado e é usado uma única vez, na avaliação final.
5. Nenhuma linha aparece em mais de um conjunto (a base não tem duplicados).

## Como reproduzir a execução apresentada no vídeo

Pré-requisito: **Python 3.11 ou superior** (exigido pelo scikit-learn 1.9.1, a versão usada no vídeo e fixada em `requirements.txt`).

1. Clone o repositório e entre na pasta:
   ```bash
   git clone https://github.com/Allantw606/classificacao-defeitos-industriais-ml.git
   cd https://github.com/Allantw606/classificacao-defeitos-industriais-ml.git
   ```
2. (Recomendado) Crie e ative um ambiente virtual:
   ```bash
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # Linux/macOS:
   source .venv/bin/activate
   ```
3. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
4. Abra o notebook no Jupyter:
   ```bash
   jupyter notebook classificacao_defeitos_chapas_aco.ipynb
   ```
5. No menu, limpe as saídas e reinicie o kernel: **Kernel → Restart Kernel and Clear Outputs of All Cells…** (no Jupyter clássico: *Kernel → Restart & Clear Output*).
6. Execute as células **de cima para baixo**, clicando em **▶ (Run)** ou usando **Shift + Enter** — é exatamente o que aparece no vídeo. Se preferir executar tudo de uma vez: **Run → Run All Cells**.
7. Confira as saídas, na ordem em que aparecem no vídeo:
   - Seção 2: dimensões `(1941, 34)`, 27 preditoras e 7 tipos de defeito;
   - Seção 3: 0 valores ausentes, 0 linhas duplicadas e classes de 673 a 55 registros;
   - Seção 4: preditoras antes 27, depois 25;
   - Seção 5: 2 linhas removidas, 1939 restantes;
   - Seção 6: treino 1357, validação 291, teste 291;
   - Seção 7: modelo selecionado `Gradient Boosting`;
   - Seção 8: `ACURÁCIA NO TESTE: 77.32% (225 acertos em 291 registros)`, matriz de confusão e, na validação cruzada, `acurácia 80.16% (desvio 1.12%)`;
   - Seção 9: tipo previsto `Stains (100.0% de probabilidade)` e tipo real `Stains`.

A execução completa leva cerca de 20 segundos. Ela regrava o notebook e recria as pastas `resultados/` (gráficos e métricas) e `modelo/` (modelo treinado). Os números são os mesmos; nos gráficos, só a fonte dos textos pode mudar, porque depende das fontes instaladas em cada computador.

**Alternativa pela linha de comando** (executa tudo e grava as saídas no próprio notebook):

```bash
jupyter nbconvert --to notebook --execute --inplace classificacao_defeitos_chapas_aco.ipynb
```

**Google Colab:** envie o notebook e a pasta `dados/` (com os dois arquivos) e use *Ambiente de execução → Executar tudo*. O Colab traz a sua própria versão do scikit-learn; para obter exatamente os números do vídeo, execute antes `%pip install scikit-learn==1.9.1` em uma célula e reinicie o ambiente de execução.

## Estrutura do repositório

```
.
├── classificacao_defeitos_chapas_aco.ipynb   # notebook executado: código, gráficos e resultados
├── README.md
├── requirements.txt
├── .gitignore
├── .gitattributes                            # mantém os arquivos de dados byte a byte
├── dados/                                    # base oficial da UCI, sem alteração
│   ├── Faults.NNA
│   ├── Faults27x7_var
│   └── LEIA-ME.md
├── resultados/                               # gerado pelo notebook
│   ├── 01_distribuicao_classes.png
│   ├── 02_histogramas.png
│   ├── 03_correlacao.png
│   ├── 04_medicoes_por_tipo.png
│   ├── 05_logaritmo_antes_depois.png
│   ├── 06_integridade_luminosidade.png
│   ├── 07_divisao_conjuntos.png
│   ├── 08_comparacao_modelos.png
│   ├── 09_matriz_confusao.png
│   ├── 10_metricas_por_tipo.png
│   ├── 11_predicao_probabilidades.png
│   └── metricas.json
├── modelo/                                   # gerado pelo notebook
│   ├── modelo_defeitos_aco.joblib            # Pipeline treinado (padronização + classificador)
│   └── metadados.json
├── docs/
│   └── CHECKLIST_REQUISITOS.md               # requisitos da atividade x onde foram atendidos
└── video/
    ├── ROTEIRO_VIDEO.md                      # roteiro e texto da narração, com os tempos
    └── legendas.srt                          # legendas do vídeo
```

### Usando o modelo treinado

O arquivo `modelo/modelo_defeitos_aco.joblib` contém o `Pipeline` completo. Ele recebe as 25 colunas descritas em `modelo/metadados.json` (as 27 medições originais depois das transformações da seção 4 do notebook):

```python
import joblib
modelo = joblib.load('modelo/modelo_defeitos_aco.joblib')
# X_novo: DataFrame com as colunas de metadados.json["colunas_do_modelo"]
tipos = modelo.predict(X_novo)
probabilidades = modelo.predict_proba(X_novo)
```

O arquivo foi gerado com scikit-learn 1.9.1 e deve ser carregado com a mesma versão; em outra versão, basta executar o notebook para recriá-lo.

## Gráficos gerados

| Distribuição dos tipos de defeito | Transformação logarítmica |
|---|---|
| ![Distribuição dos tipos de defeito](resultados/01_distribuicao_classes.png) | ![Antes e depois do logaritmo](resultados/05_logaritmo_antes_depois.png) |

| Regra de integridade das linhas | Divisão estratificada |
|---|---|
| ![Luminosidade média x mínima](resultados/06_integridade_luminosidade.png) | ![Proporção dos tipos nos três conjuntos](resultados/07_divisao_conjuntos.png) |

| Medições por tipo de defeito |
|---|
| ![Diagramas de caixa por tipo de defeito](resultados/04_medicoes_por_tipo.png) |

| Precisão, recall e F1-score por tipo | Predição do modelo implantado |
|---|---|
| ![Métricas por tipo de defeito](resultados/10_metricas_por_tipo.png) | ![Probabilidades da predição](resultados/11_predicao_probabilidades.png) |

| Histogramas das 27 medições | Correlação entre as medições |
|---|---|
| ![Histogramas](resultados/02_histogramas.png) | ![Correlação](resultados/03_correlacao.png) |

## Decisões e limitações

- **Nenhuma classe foi removida ou agrupada.** A classe genérica `Other_Faults` é a mais difícil e a mais numerosa; mantê-la reduz a acurácia, mas é o que reflete o problema real.
- **Critério de seleção.** Os modelos são comparados pelo F1-macro na validação, e não pela acurácia, porque as classes são desbalanceadas (de 55 a 673 registros).
- **Hiperparâmetros.** Todos os modelos usam as configurações padrão do scikit-learn, com semente fixa; não houve ajuste fino.
- **Sobreajuste.** O Gradient Boosting e o Random Forest acertam 100% do treino e cerca de 75% da validação. Por isso o desempenho é sempre lido na validação, no teste e na validação cruzada.
- **Teste pequeno para alguns tipos.** `Dirtiness` tem 8 registros no teste e `Stains`, 11: as métricas desses tipos variam bastante de uma divisão para outra.
- **Lotes de produção.** A base não identifica chapa, bobina ou lote. Defeitos vizinhos podem vir da mesma chapa, o que não pôde ser tratado na divisão dos conjuntos.
- **Descrição das colunas.** A página da UCI lista apenas os nomes das colunas; as descrições do dicionário de dados foram escritas a partir desses nomes e de relações conferidas nos próprios dados.
- **Implantação.** O modelo é salvo e recarregado do disco dentro do próprio notebook. Não há API nem servidor.

## Versões usadas

Execução registrada no notebook e no vídeo: Python 3.13 · numpy 2.5.3 · pandas 3.0.5 · scikit-learn 1.9.1 · matplotlib 3.11.2 · joblib 1.6.0.

A reprodução foi testada em cópias limpas do repositório, com ambiente virtual novo e sem as pastas `resultados/` e `modelo/` (o notebook recria as duas):

| Ambiente testado | Versões | Resultado |
|---|---|---|
| Versões atuais | Python 3.13 · numpy 2.5.5 · pandas 3.1.2 · matplotlib 3.11.2 · scikit-learn 1.9.1 | Sem erros; `metricas.json` idêntico ao do repositório |
| Versões mínimas do `requirements.txt` | Python 3.11 · numpy 1.26.4 · pandas 2.0.0 · matplotlib 3.9.0 · joblib 1.4.0 · scikit-learn 1.9.1 | Sem erros; `metricas.json` idêntico ao do repositório |

**Por que o scikit-learn está fixado em 1.9.1.** A versão dessa biblioteca muda um pouco o modelo treinado. Com as versões 1.2.2 e 1.8.0 o notebook também executa sem erros, mas o teste dá 224 acertos em 291 (em vez de 225) e a validação cruzada, 79,55% (em vez de 80,16%). Para ver exatamente os números do vídeo, use a versão fixada.

## Referências

- Buscema, M., Terzi, S. & Tastle, W. (2010). *Steel Plates Faults* [Dataset]. UCI Machine Learning Repository. <https://doi.org/10.24432/C5J88N>
- Pedregosa, F. et al. (2011). Scikit-learn: Machine Learning in Python. *Journal of Machine Learning Research*, 12, 2825–2830.
