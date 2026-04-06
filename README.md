# Gym-Churn-2.0
Prever cancelamento de matrículas (Churn) em academias

Utilizei a linguagem **Python** e a biblioteca **Scikit-Learn** para desenvolver

1. **Pré-Processamento:** Limpeza de dados nulos coerentes (ex: alunos sem personal trainer) e aplicação do `StandardScaler`. A padronização foi um passo crítico para garantir que variáveis de escalas diferentes (idade vs. minutos de treino) não enviesassem as distâncias matemáticas do modelo.
2. **Modelagem:** Aplicação do algoritmo de clusterização **K-Means**.
3. **Segmentação:** O modelo identificou matematicamente **4 Personas (Clusters)** distintas baseadas na Frequência Semanal, Duração do Treino e Faixa Etária.

Para abranger tanto o rigor estatístico quanto a clareza executiva, o projeto apresenta duas visões:

### 1. Visão Multivariada (A Dispersão Matemática)
*(Insira aqui a imagem do seu Gráfico de Bolhas - Scatter Plot)*

O gráfico de dispersão comprova a eficácia do K-Means na criação de fronteiras lógicas entre os grupos, evidenciando os *outliers* e a densidade de cada cluster.

### 2. Visão Executiva (O Foco na Decisão)
*(Insira aqui a imagem do seu Gráfico de Barras)*

Tradução da matemática para o marketing. O painel executivo revela imediatamente os comportamentos médios:
* **Jovens - Treino Rápido (Alto Risco de Churn):** Frequência de apenas ~2 dias/semana e treinos curtos. Alvo imediato para campanhas de engajamento (WhatsApp, aulas de grupo experimentais).
* **Atletas (Baixo Risco):** Frequência de quase 5 dias/semana. Alvo para campanhas de *Upsell* ou indicações de amigos.

# Tecnologias Utilizadas
* **Python** (Pandas, NumPy)
* **Machine Learning** (Scikit-Learn: K-Means, StandardScaler, LabelEncoder)
* **Visualização de Dados** (Matplotlib, Seaborn)
