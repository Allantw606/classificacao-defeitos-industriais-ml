# Checklist de atendimento aos requisitos

Conferência do projeto **Classificação Inteligente de Defeitos Industriais utilizando Machine Learning** contra o enunciado **"Trabalho — Criar esteira de aprendizado de máquina"**.
Legenda: ✅ atendido e verificado na execução · ⚠️ depende de uma ação do autor.

## Requisitos de desenvolvimento (enunciado)

| # | Requisito do enunciado | Situação | Onde está / evidência |
|---|---|---|---|
| — | Notebook Python (`.ipynb`) que implementa a esteira, da preparação dos dados até a avaliação de um modelo | ✅ | `classificacao_defeitos_chapas_aco.ipynb`: 27 células de código executadas em ordem, sem erros nem avisos |
| 1 | Conjunto de dados da UCI ou do Kaggle, para um problema de classificação, com relevância profissional | ✅ | Seção 2 — **Steel Plates Faults**, UCI ID 198 (<https://archive.ics.uci.edu/dataset/198/steel+plates+faults>): 7 tipos de defeito em chapas de aço, problema real de controle da qualidade industrial. Arquivos oficiais na pasta `dados/` |
| 2 | Verificar na planilha "Bases escolhidas" se a base já foi registrada e registrar a escolha | ⚠️ | Na consulta feita em 02/12/2026, a base Steel Plates Faults aparecia registrada **uma única vez** na planilha (linha 29, registro de 02/12/2026 às 17:10). Confirme que esse registro é o seu |
| 3 | Estatísticas descritivas gerais da base | ✅ | Seção 3 — `describe()` das 27 medições, tipos, valores ausentes (0), duplicados (0), distribuição das classes (673 a 55 registros), assimetria, histogramas, correlação e diagramas de caixa por tipo de defeito |
| 4 | Ao menos uma transformação em colunas | ✅ | Seção 4 — alvo único `tipo_defeito` (7 colunas binárias → 1); remoção de `TypeOfSteel_A400` e `Pixels_Areas` (redundantes); logaritmo em `X_Perimeter`, `Y_Perimeter` e `Sum_of_Luminosity`; padronização com `StandardScaler` (conferida na seção 7). Cada uma com justificativa |
| 5 | Ao menos uma transformação em linhas | ✅ | Seção 5 — remoção de duplicados (0) e de registros fisicamente inconsistentes, em que a luminosidade média fica fora do intervalo [mínima, máxima]: 2 registros removidos (linhas 518 e 591), 1.941 → 1.939 |
| 6 | Após as transformações, criar três subconjuntos: treinamento, validação e testes | ✅ | Seção 6 — divisão estratificada feita depois das transformações: 1.357 / 291 / 291 registros (70% / 15% / 15%), sem linhas em comum |
| 7 | Treinamento e avaliação de um modelo | ✅ | Seções 7 e 8 — 4 modelos e uma referência ingênua treinados e comparados na validação; Gradient Boosting selecionado e avaliado no teste |
| 8 | Matriz de confusão e acurácia do modelo | ✅ | Seção 8 — acurácia no teste 77,32% (225/291); matriz de confusão 7 × 7 em gráfico (`resultados/09_matriz_confusao.png`) e em `resultados/metricas.json` |
| 9 | Resultado de uma predição do modelo implantado | ✅ | Seção 9 — modelo salvo com `joblib` (`modelo/modelo_defeitos_aco.joblib`), recarregado do disco e usado para classificar o registro da linha 743: previsto `Stains` (100,0%), real `Stains` |

## Requisitos de entrega (enunciado)

| Requisito do enunciado | Situação | Observação |
|---|---|---|
| Vídeo com apresentação do projeto | ✅ | Vídeo produzido (MP4, 1920 × 1080, 4 min 48 s), com narração em português e legendas |
| Vídeo com a execução da esteira | ✅ | O vídeo mostra o notebook sendo executado no Jupyter, célula por célula, com os gráficos e resultados obtidos |
| Vídeo com até 5 minutos | ✅ | 4 min 48 s |
| Link do vídeo no YouTube | ⚠️ | Enviar o MP4 ao YouTube e colar o link no `README.md` e no formulário |
| Repositório no GitHub com todo o código | ⚠️ | Arquivos prontos; falta criar o repositório e enviar |
| `README.md` na raiz com breve descrição do projeto | ✅ | `README.md` |
| `README.md` com o passo a passo para reproduzir a execução do vídeo | ✅ | Seção "Como reproduzir a execução apresentada no vídeo", testada em cópias limpas do repositório com ambiente virtual novo; o `requirements.txt` fixa a versão do scikit-learn usada no vídeo |
| Registrar a entrega no formulário até 25/11/2026 | ⚠️ | Preencher o formulário com os dois links. A data-limite do enunciado já passou: confirmar com o professor |

## Requisitos adicionais do projeto

| Requisito | Situação | Onde está / evidência |
|---|---|---|
| Base oficial baixada e disponível no projeto | ✅ | `dados/Faults.NNA` e `dados/Faults27x7_var`, idênticos aos do ZIP oficial da UCI (códigos SHA-256 em `dados/LEIA-ME.md`) |
| Análise exploratória | ✅ | Seção 3, com 4 gráficos e conferência das redundâncias entre colunas |
| Transformações justificadas nas colunas | ✅ | Seção 4 — tabela com a justificativa de cada transformação, tirada da análise exploratória |
| Transformação justificada nas linhas | ✅ | Seção 5 — regra física e fixa, que não depende do tipo de defeito |
| Divisão estratificada | ✅ | Seção 6 — a proporção dos 7 tipos é a mesma nos três conjuntos (`resultados/07_divisao_conjuntos.png`) |
| Evitar vazamento de dados | ✅ | Seção 6 — transformações sem parâmetros aprendidos; padronização ajustada só no treino; seleção só na validação; teste usado uma única vez; conjuntos sem linhas em comum |
| Treinar e avaliar modelos adequados | ✅ | Seção 7 — regressão logística, KNN, Random Forest e Gradient Boosting, além de uma referência ingênua |
| Selecionar o modelo no conjunto de validação | ✅ | Seção 7 — critério: maior F1-macro na validação (Gradient Boosting: 0,758) |
| Matriz de confusão | ✅ | Seção 8 |
| Acurácia, precisão, recall e F1-score | ✅ | Seção 8 — acurácia 77,32%; precisão 0,816, recall 0,783 e F1-score 0,792 (macro); versões ponderadas e por tipo de defeito |
| Predição individual | ✅ | Seção 9.1 |
| Modelo treinado salvo | ✅ | `modelo/modelo_defeitos_aco.joblib` e `modelo/metadados.json` |
| Notebook executado integralmente, sem erros | ✅ | Execução com `jupyter nbconvert --execute`; repetida em duas cópias limpas com ambiente virtual novo (Python 3.13 com as versões atuais e Python 3.11 com as versões mínimas do `requirements.txt`), com métricas idênticas |
| Nenhuma métrica ou resultado da base anterior | ✅ | Todos os arquivos foram refeitos; a busca por referências à base anterior no repositório não encontra nenhuma ocorrência |
| Dados não manipulados para elevar a acurácia | ✅ | Nenhuma classe foi removida ou agrupada, nenhum hiperparâmetro foi ajustado e só 2 registros inconsistentes saíram da base |
| Explicação da aplicação no controle da qualidade industrial | ✅ | Seção 9.2 do notebook, `README.md` e vídeo |

## Verificações realizadas

- O notebook foi executado do zero com `jupyter nbconvert --execute`: 27 células de código, nenhuma mensagem de erro ou aviso.
- A reprodução foi repetida em duas cópias limpas do repositório, sem as pastas `resultados/` e `modelo/`: Python 3.13 com as versões atuais das bibliotecas e Python 3.11 com as versões mínimas do `requirements.txt`. Nas duas, o notebook executou sem erros, recriou os 11 gráficos e o modelo e gerou um `metricas.json` idêntico ao do repositório.
- A versão do scikit-learn altera ligeiramente o modelo treinado: com as versões 1.2.2 e 1.8.0 o notebook executa sem erros, mas o teste dá 224 acertos em vez de 225. Por isso a versão usada no vídeo (1.9.1) está fixada no `requirements.txt`.
- A esteira foi reescrita de forma independente, fora do notebook, e reproduziu os mesmos números: 225 acertos em 291 no teste e F1-macro de 0,792.
- Em 30 divisões diferentes dos mesmos dados, a acurácia média no teste foi de 79,2% (mínimo 75,6%, máximo 84,2%). O resultado registrado (77,3%) está dentro do esperado e não foi escolhido por ser favorável.
- Com os rótulos do treino embaralhados, a acurácia no teste cai para 26% — abaixo da referência ingênua. É o comportamento esperado quando não há vazamento de informação pelas colunas preditoras.
- Os números do `README.md`, deste checklist, do vídeo e das legendas foram conferidos com as saídas do notebook e com `resultados/metricas.json`.
