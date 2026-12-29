# Data Pilot

Painel de vendas em Python com assistente de IA integrado. A aplicação processa dados de vendas, calcula indicadores de negócio e permite consultar métricas em linguagem natural por meio de um chat conectado ao OpenRouter.

O princípio central do projeto é separar cálculo de interpretação: todas as métricas são calculadas em Python com `pandas`, enquanto o modelo de linguagem apenas explica os resultados.

## Funcionalidades

- **Pré-processamento de dados**: leitura da base bruta (`sales.csv`), conversão de datas, padronização de status, remoção de duplicados e cálculo da coluna de receita, gerando o arquivo tratado em `data_processed/sales_clean.csv` (separador `;` e decimal `,`).
- **Painel de vendas**: exibição de receita total, total de pedidos, ticket médio e gráfico de receita mensal (Plotly), com filtro por categoria na barra lateral.
- **Converse com os dados**: chat em português integrado ao OpenRouter, onde o modelo responde às perguntas do usuário com base exclusivamente nas métricas calculadas pelo código.

## Pré-visualização

### Painel de vendas
![Painel de vendas](assets/painel.png)

### Converse com os dados
![Converse com os dados](assets/chat.png)

## Estrutura do projeto

- `main.py`: ponto de entrada da aplicação Streamlit.
- `src/preprocess.py`: limpeza e preparação dos dados de vendas.
- `src/metrics.py`: funções de cálculo das métricas de negócio (receita total, pedidos concluídos, ticket médio, clientes únicos, taxa de cancelamento e receita por mês).
- `src/llm.py`: integração com a API do OpenRouter e definição das ferramentas/métricas disponíveis para o chat.
- `src/app.py`: interface do painel e do chat no Streamlit.
- `pyproject.toml`: dependências e configuração do projeto.

## Como executar localmente

### 1. Clonar o repositório e instalar as dependências

```bash
git clone https://github.com/SEU-USUARIO/data-pilot.git
cd data-pilot
pip install -e .
```

### 2. Configurar as variáveis de ambiente

Copie o arquivo `.env.example` para `.env` e adicione sua chave da API do OpenRouter:

```bash
cp .env.example .env
```

No arquivo `.env`:

```env
OPENROUTER_API_KEY=sua_chave_aqui
OPENROUTER_MODEL=openrouter/free
```

### 3. Processar os dados e iniciar o painel

Na primeira vez (ou sempre que atualizar a base de vendas), execute o pré-processamento:

```bash
python src/preprocess.py
```

Para abrir a aplicação no navegador, execute:

```bash
streamlit run main.py
```

Acesse no navegador o endereço exibido no terminal (geralmente `http://localhost:8501`). Sempre que quiser usar o painel novamente, basta rodar o comando `streamlit run main.py` dentro da pasta do projeto.
