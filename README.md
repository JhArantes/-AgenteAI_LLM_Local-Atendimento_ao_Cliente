# 🤖 Agentes de IA para Atendimento ao Cliente

> Projeto de estudo e aplicação prática de agentes de IA com **LangChain**, **LangGraph** e **Ollama**, focado em automação de atendimento ao cliente e análise de sentimentos.

---

## 📋 Visão Geral

Este repositório contém dois agentes inteligentes desenvolvidos em Python (Jupyter Notebooks) que demonstram como construir sistemas de IA conversacional utilizando modelos de linguagem locais via Ollama:

| Agente | Arquivo | Descrição |
|--------|---------|-----------|
| 🧠 Análise de Sentimentos | `agente_AnaliseSentimentos.ipynb` | Classifica o sentimento de comentários como POSITIVO, NEGATIVO ou NEUTRO |
| 💬 Atendimento ao Cliente | `agente_Atendiamento_Cliente.ipynb` | Agente conversacional com grafo de estados para interação com clientes |

---

## 🏗️ Arquitetura

### Agente de Análise de Sentimentos

Utiliza o `ChatOllama` com `LangChain` para receber comentários de texto livre e classificar o sentimento em tempo real via loop interativo.

```
Entrada do usuário → Prompt estruturado → LLM (Ollama) → Classificação (POSITIVO / NEGATIVO / NEUTRO)
```

### Agente de Atendimento ao Cliente

Construído com **LangGraph**, implementando um grafo de estados com três nós:

```
[START] → [entrada_usuario] → [processar_solicitacao] → [saida_resposta] → [END]
```

- **entrada**: Captura a pergunta do usuário
- **processamento**: Envia ao LLM e gera resposta
- **saída**: Exibe a resposta formatada ao cliente

---

## 🛠️ Tecnologias Utilizadas

- **[Python 3.14](https://www.python.org/)** — Linguagem principal
- **[LangChain](https://www.langchain.com/)** — Framework para integração com LLMs
- **[LangGraph](https://langchain-ai.github.io/langgraph/)** — Orquestração de agentes com grafos de estado
- **[Ollama](https://ollama.com/)** — Execução local de modelos de linguagem
- **[Llama 3.1](https://ollama.com/library/llama3.1)** — Modelo LLM padrão utilizado
- **[python-dotenv](https://pypi.org/project/python-dotenv/)** — Gerenciamento de variáveis de ambiente
- **Jupyter Notebook** — Ambiente de desenvolvimento e execução

---

## ⚙️ Pré-requisitos

Antes de começar, certifique-se de ter instalado:

- [Python 3.10+](https://www.python.org/downloads/)
- [Ollama](https://ollama.com/download)
- [Jupyter Notebook ou JupyterLab](https://jupyter.org/install)
- Git

---

## 🚀 Instalação e Configuração

### 1. Clone o repositório

```bash
git clone https://github.com/JhArantes/-AgenteAI_LLM_Local-Atendimento_ao_Cliente
cd seu-repositorio
```

### 2. Instale as dependências Python

```bash
pip install langchain langchain-community langchain-ollama langgraph python-dotenv jupyter
```

### 3. Instale e configure o Ollama

```bash
# Instale o Ollama (Linux/macOS)
curl -fsSL https://ollama.com/install.sh | sh

# Baixe o modelo Llama 3.1
ollama pull llama3.1

# Verifique se o Ollama está rodando
ollama serve
```

### 4. Configure as variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto:

```env
OLLAMA_MODEL=llama3.1
OLLAMA_BASE_URL=http://localhost:11434
```

### 5. Execute os notebooks

```bash
jupyter notebook
```

Abra o notebook desejado e execute as células sequencialmente.

---

## 💡 Como Usar

### Agente de Análise de Sentimentos

Execute o notebook `agente_AnaliseSentimentos.ipynb` e insira comentários quando solicitado:

```
> O produto chegou rápido e estava perfeito!
O sentimento do comentário é: POSITIVO

> Fiquei muito decepcionado com o atendimento.
O sentimento do comentário é: NEGATIVO
```

### Agente de Atendimento ao Cliente

Execute o notebook `agente_Atendiamento_Cliente.ipynb` e interaja com o agente:

```
Pergunta: Quero saber sobre os produtos disponíveis.
Resposta: [Resposta gerada pelo LLM com base no contexto]

Deseja fazer outra pergunta? (sim/não): sim
```

---

## 📁 Estrutura do Projeto

```
📦 seu-repositorio/
├── 📓 agente_AnaliseSentimentos.ipynb   # Agente de análise de sentimentos
├── 📓 agente_Atendiamento_Cliente.ipynb # Agente de atendimento ao cliente
├── 📄 .env                              # Variáveis de ambiente (não versionar)
├── 📄 .env.example                      # Exemplo de variáveis de ambiente
├── 📄 .gitignore                        # Arquivos ignorados pelo Git
└── 📄 README.md                         # Documentação do projeto
```

---

## 🔧 Configurações do Modelo

Os agentes utilizam as seguintes configurações padrão para o LLM:

| Parâmetro | Valor | Descrição |
|-----------|-------|-----------|
| `model` | `llama3.1` | Modelo LLM utilizado |
| `base_url` | `http://localhost:11434` | URL base do servidor Ollama |
| `num_predict` | `1024` | Número máximo de tokens gerados |
| `temperature` | `0.4` | Controle de criatividade (0 = determinístico, 1 = criativo) |

Para alterar o modelo, edite o arquivo `.env`:

```env
OLLAMA_MODEL=llama3.2
# ou qualquer outro modelo disponível no Ollama
```

---

## 🐛 Problemas Comuns

**Ollama não está respondendo:**
```bash
# Verifique se o serviço está ativo
ollama serve

# Teste a conexão
curl http://localhost:11434/api/tags
```

**Modelo não encontrado:**
```bash
# Liste os modelos instalados
ollama list

# Baixe o modelo necessário
ollama pull llama3.1
```

**Erro de compatibilidade com Python 3.14 e Pydantic V1:**
> Este aviso é esperado com versões mais recentes do Python. Não afeta o funcionamento dos agentes. Considere usar Python 3.11 ou 3.12 para evitar os avisos.

---

## 🛣️ Próximos Passos

- [ ] Adicionar memória de conversação persistente entre sessões
- [ ] Implementar ferramentas (tools) para consulta de banco de dados de produtos
- [ ] Criar interface web com Streamlit ou Gradio
- [ ] Adicionar suporte a múltiplos modelos configuráveis
- [ ] Implementar histórico e log de atendimentos
- [ ] Integrar análise de sentimentos ao fluxo de atendimento ao cliente

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 🙋 Contribuições

Contribuições são bem-vindas! Sinta-se à vontade para abrir uma *issue* ou enviar um *pull request*.

---

<div align="center">
  Feito com ❤️ e IA
</div>
