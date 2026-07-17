# Roteiro — Vídeo de Apresentação (até 7 minutos)

Use isso como guia, não como texto decorado. Mostre o notebook rodando na tela enquanto fala.

## 1. Base escolhida e objetivo de negócio (~1 min)
"Escolhi a base de E-commerce Churn. O objetivo é prever quais clientes vão abandonar o
aplicativo (`Churn = 1`), para que o time de marketing possa mandar cupons de retenção só pra
quem realmente está em risco de sair — em vez de dar desconto pra todo mundo, ou pior, perder
cliente sem nem tentar reter."

## 2. Insights da EDA (~1,5 min)
- Mostre o gráfico de barras: churn desbalanceado, ~83% ficam vs. ~17% saem — isso já avisa que
  vai precisar de balanceamento antes de treinar.
- Mostre o histograma de `Tenure`: distribuição assimétrica — por isso a escolha de mediana e
  não média pra imputar nulos.
- Mostre o heatmap: nenhuma colinearidade extrema, mas `Tenure`, `Complain` e `CashbackAmount`
  se destacam na relação com `Churn`.
- Mencione o achado extra: categorias duplicadas com nomes diferentes (ex.: "CC" e "Credit
  Card"), corrigidas antes do encoding.

## 3. Tratamento de nulos e outliers — impacto no KNN vs Árvore (~1,5 min)
- Nulos: imputados com **mediana**, por causa da assimetria vista na EDA.
- Outliers: clipping via IQR só nas variáveis "de medida" (distância, dias); variáveis de
  contagem de comportamento (cupons usados, pedidos) foram mantidas, porque outlier ali é sinal
  de power user, não erro.
- Explique por que isso importa mais pro KNN (sensível a distância euclidiana) do que pra
  Árvore (robusta, corta por limiar).

## 4. Como evitou overfitting (~1,5 min)
- Mostre a tabela/gráfico de treino vs. teste do KNN (K = 3, 5, 7, 9) e da Árvore
  (`max_depth` = 3, 5, 7, ilimitada).
- Destaque o ponto mais didático: com `max_depth=None`, a árvore chegou a **F1 = 1.0 no
  treino** — decorou os dados. Por isso a escolha final foi `max_depth=7`, um ponto de
  equilíbrio.
- No KNN, explique por que K=5 foi escolhido em vez do K=3 (que teve o melhor teste, mas é mais
  sensível a ruído por olhar poucos vizinhos).

## 5. Matriz de confusão e recomendação final (~1,5 min)
- Mostre as duas matrizes de confusão lado a lado.
- Explique a assimetria de custo: Falso Positivo = cupom desperdiçado (barato); Falso Negativo
  = cliente perdido de vez (caro).
- Conclua: KNN (K=5) tem recall de ~94% na classe Churn contra ~64% da Árvore — por isso é o
  modelo recomendado para produção, mesmo emitindo mais cupons "à toa".

## Fechamento (~30s)
Resuma em uma frase o pipeline: da base bruta e desbalanceada até um modelo que prioriza não
deixar nenhum cliente em risco passar despercebido.
