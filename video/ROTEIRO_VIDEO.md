# Roteiro do vídeo de apresentação

**Projeto:** Classificação Inteligente de Defeitos Industriais utilizando Machine Learning

Duração: **04:48** (4 min 48 s) · 1920 × 1080 · 30 qps · narração em português (voz sintética) · legendas em [`legendas.srt`](legendas.srt).

O vídeo mostra a **execução real do notebook** no Jupyter, célula por célula, com a narração abaixo.

| Tempo | Bloco | O que aparece na tela |
|---|---|---|
| 00:00 – 00:28 | Apresentação e objetivo | Cartela de abertura com as etapas da esteira; em seguida o notebook aberto no Jupyter: objetivo, aplicação e execução da célula de bibliotecas. |
| 00:28 – 00:58 | Base de dados | Execução da célula de carregamento: origem da base, dimensões (1941, 34), 27 preditoras, 7 tipos de defeito e primeiras linhas; arquivos da pasta `dados/`; dicionário de dados. |
| 00:58 – 01:33 | Análise exploratória | Execução das células de análise exploratória: `describe()`, valores ausentes e duplicados, distribuição dos tipos de defeito, histogramas, correlação e diagramas de caixa por tipo. |
| 01:33 – 02:13 | Transformações dos dados | Tabela de justificativas; execução das transformações em colunas (alvo único, colunas redundantes, logaritmo) e em linhas (regra de integridade da luminosidade: 1.941 → 1.939), com os gráficos. |
| 02:13 – 02:38 | Treino, validação e teste | Execução da divisão estratificada: 1.357 / 291 / 291 registros, gráfico das proporções por tipo e lista de cuidados contra vazamento. |
| 02:38 – 03:18 | Treinamento e seleção do modelo | Execução do treinamento dos 4 modelos e da referência ingênua; tabela e gráfico de comparação na validação; modelo selecionado; conferência da padronização. |
| 03:18 – 03:58 | Avaliação: métricas e matriz de confusão | Execução da avaliação no teste: acurácia, precisão, recall e F1-score; métricas por tipo; matriz de confusão; validação cruzada e referência ingênua. |
| 03:58 – 04:33 | Predição e controle da qualidade | Modelo salvo e recarregado com `joblib`; predição de um defeito do teste; gráfico de probabilidades; tabela de confiança das predições; resumo da execução. |
| 04:33 – 04:48 | Conclusão | Cartela de conclusão: etapas concluídas, principais resultados e indicação do repositório. |

## Texto da narração

### 00:00 – 00:28 · Apresentação e objetivo

Olá! Este é o meu projeto: Classificação Inteligente de Defeitos Industriais utilizando Machine Learning. O objetivo é construir uma esteira de aprendizado de máquina que identifica o tipo de defeito em chapas de aço, a partir das medições de cada defeito. Em uma linha de produção, isso ajuda o controle da qualidade a agir mais rápido. Tudo está em um notebook Python, que eu executo agora.

### 00:28 – 00:58 · Base de dados

A base é a Steel Plates Faults, do repositório de aprendizado de máquina da UCI. São 1.941 registros de defeitos, cada um com 27 medições, como posição, área, perímetro, luminosidade e espessura da chapa. O tipo de defeito vem marcado em 7 colunas, uma para cada tipo. Os dois arquivos oficiais estão na pasta "dados" do projeto, sem nenhuma alteração.

### 00:58 – 01:33 · Análise exploratória

Na análise exploratória, a tabela traz as estatísticas descritivas de todas as medições. A base não tem valores ausentes nem linhas duplicadas. As classes são desbalanceadas: o tipo mais comum tem 673 registros, e o mais raro, só 55. Os histogramas mostram colunas muito assimétricas, e a matriz de correlação mostra colunas redundantes. Os diagramas de caixa mostram que algumas medições separam bem os tipos de defeito.

### 01:33 – 02:13 · Transformações dos dados

Cada transformação tem uma justificativa. Nas colunas, eu juntei as 7 colunas de defeito em uma só, que é o alvo do modelo. Removi duas colunas redundantes e apliquei logaritmo em três colunas muito assimétricas. A padronização fica dentro do pipeline, ajustada só com o treino. Nas linhas, removi os registros fisicamente impossíveis: a luminosidade média do defeito tem que ficar entre a mínima e a máxima. Dois registros não respeitavam essa regra, e a base ficou com 1.939 linhas.

### 02:13 – 02:38 · Treino, validação e teste

Depois das transformações, separei os dados em treino, validação e teste: 70%, 15% e 15%. A divisão é estratificada, então os três conjuntos têm a mesma proporção de cada tipo de defeito. O teste fica isolado até a avaliação final, para evitar vazamento de dados.

### 02:38 – 03:18 · Treinamento e seleção do modelo

No treinamento, comparei quatro modelos: regressão logística, KNN, Random Forest e Gradient Boosting, além de uma referência ingênua. Todos são treinados com os mesmos dados e comparados no conjunto de validação. O critério é o F1-macro, que dá o mesmo peso para cada tipo de defeito. O Gradient Boosting teve o melhor resultado, 0,76, e foi o modelo selecionado. Repare que ele acerta todo o treino, mas não a validação: por isso a escolha não pode ser feita no treino.

### 03:18 – 03:58 · Avaliação: métricas e matriz de confusão

Na avaliação final, com o conjunto de teste, a acurácia foi de 77,3%. A precisão foi 0,82, o recall 0,78 e o F1-score 0,79, na média dos 7 tipos. Na matriz de confusão, a diagonal mostra os acertos. O modelo reconhece muito bem os riscos e as manchas, e confunde mais as saliências com a classe de outros defeitos. Na validação cruzada, a acurácia média foi de 80%, contra 35% da referência ingênua.

### 03:58 – 04:33 · Predição e controle da qualidade

Por fim, o modelo treinado é salvo em um arquivo e carregado de novo, como faria um sistema de inspeção. Eu passo as 27 medições de um defeito que o modelo nunca viu, e ele responde: manchas, que é o tipo correto. No controle da qualidade, a confiança também importa: quando o modelo tem mais de 90% de certeza, ele acerta 86% das vezes. Os casos de baixa confiança podem ir para um inspetor.

### 04:33 – 04:48 · Conclusão

Então, a esteira ficou completa, dos dados à predição, aplicada ao controle da qualidade de chapas de aço. O código, os dados e o passo a passo estão no GitHub. Agradeço a atenção!

## Como publicar

1. Envie o arquivo MP4 para o YouTube (visibilidade *Não listado* ou *Público*, conforme a orientação da disciplina).
2. O vídeo já tem legendas gravadas na imagem. O arquivo `legendas.srt` é opcional: se for enviado ao YouTube, as duas legendas aparecerão juntas quando o espectador ativar o CC.
3. Copie o link do vídeo para o `README.md` (campo *Vídeo de apresentação*) e para o formulário de entrega.
