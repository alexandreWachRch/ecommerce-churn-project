# Pipeline Preditivo de Churn — E-commerce

Projeto avaliativo (Módulo 1 — Machine Learning e Visão Computacional [T2]) construído sobre a
**Opção B** do desafio: prever o churn de clientes de um aplicativo de vendas para acionar
cupons preventivos de retenção.

## 1. Descrição do problema de negócio

Um aplicativo de e-commerce quer identificar, com antecedência, quais clientes estão prestes a
abandonar a plataforma (`Churn = 1`) para oferecer cupons de retenção **apenas** a quem
realmente está em risco de sair — evitando tanto perder clientes silenciosamente quanto
desperdiçar cupons com quem já ia continuar comprando.

A pergunta de negócio central que guia o projeto: **o que custa mais caro para o app — dar um
cupom para quem ia ficar de qualquer jeito (Falso Positivo), ou perder um cliente em definitivo
sem tentar retê-lo (Falso Negativo)?** Essa assimetria de custo é usada na Fase 6 do notebook
para escolher o modelo final recomendado para produção.

## 2. Dicionário de dados

| Coluna | Descrição |
|---|---|
| `CustomerID` | Identificador único do cliente (removido antes da modelagem) |
| `Churn` | **Variável alvo.** 1 = cliente cancelou / abandonou o app, 0 = cliente ativo |
| `Tenure` | Tempo (meses) de permanência do cliente na plataforma |
| `PreferredLoginDevice` | Dispositivo mais usado para login (Mobile Phone, Computer) |
| `CityTier` | Classificação da cidade do cliente (1, 2 ou 3) |
| `WarehouseToHome` | Distância entre o armazém e a casa do cliente |
| `PreferredPaymentMode` | Forma de pagamento preferida |
| `Gender` | Gênero do cliente |
| `HourSpendOnApp` | Horas médias gastas no aplicativo |
| `NumberOfDeviceRegistered` | Número de dispositivos registrados na conta |
| `PreferedOrderCat` | Categoria de produto mais pedida |
| `SatisfactionScore` | Nota de satisfação declarada pelo cliente |
| `MaritalStatus` | Estado civil |
| `NumberOfAddress` | Número de endereços cadastrados |
| `Complain` | Se o cliente registrou alguma reclamação (0/1) |
| `OrderAmountHikeFromlastYear` | % de aumento no valor de pedidos vs. ano anterior |
| `CouponUsed` | Número de cupons usados |
| `OrderCount` | Número de pedidos feitos |
| `DaySinceLastOrder` | Dias desde o último pedido |
| `CashbackAmount` | Valor total de cashback recebido |
| `cashback_por_pedido` | **Feature criada** = `CashbackAmount / OrderCount` — cashback médio por pedido |

## 3. Como rodar o projeto

```bash
# 1. Clone o repositório
git clone <url-do-seu-repositorio>
cd ecommerce-churn-project

# 2. Crie um ambiente virtual (opcional, mas recomendado)
python3 -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

# 3. Instale as dependências
pip install -r requirements.txt

# 4. Abra o notebook
jupyter notebook ecommerce_churn_pipeline.ipynb
```

O arquivo de dados já está incluído em `data/ecommerce_churn.csv`.

## 4. Estrutura do repositório

```
ecommerce-churn-project/
├── data/
│   └── ecommerce_churn.csv
├── ecommerce_churn_pipeline.ipynb   # notebook completo, já executado
├── requirements.txt
└── README.md
```

## 5. Resumo executivo (para a diretoria)

- **Base:** 5.630 clientes, 20 colunas, com desbalanceamento relevante da variável alvo
  (~83% ficam / ~17% saem) e nulos concentrados em variáveis comportamentais (tempo de casa,
  horas no app, pedidos, cupons usados).
- **Limpeza:** foram removidas 557 linhas redundantes (mesmo comportamento em todas as colunas,
  exceto o ID), nulos foram imputados pela mediana (distribuições assimétricas) e outliers de
  variáveis de "medida" (distância, dias) foram tratados via IQR — variáveis de contagem de
  comportamento (cupons usados, pedidos) foram mantidas intactas por representarem sinal real
  de clientes de alto engajamento.
- **Feature criada:** `cashback_por_pedido`, para capturar se o cliente sente que vale a pena
  continuar comprando no app.
- **Modelagem:** testados KNN (K = 3, 5, 7, 9) e Árvore de Decisão (`max_depth` = 3, 5, 7,
  ilimitada), com SMOTE aplicado apenas no treino e StandardScaler aplicado apenas para o KNN.
  A Árvore com profundidade ilimitada memorizou 100% do treino (overfitting clássico) — por
  isso o modelo final de árvore usa `max_depth=7`, e o KNN final usa `K=5`, ambos como pontos de
  equilíbrio entre desempenho e generalização.
- **Veredito final:** como perder um cliente (Falso Negativo) custa muito mais do que dar um
  cupom desnecessário (Falso Positivo), o critério de escolha é **recall da classe Churn**.
  O **KNN (K=5)** captura ~94% dos clientes que realmente cancelariam, contra ~64% da Árvore —
  por isso é o modelo recomendado para colocar em produção no programa de cupons preventivos.

Detalhes completos, gráficos e código estão em `ecommerce_churn_pipeline.ipynb`.
