# Avaliação — Mini-Projeto Integrado em Python

* **Disciplina**: Linguagem Python
* **Professor**: Raphael Mauricio Sanches de Jesus
* **E-mail**: [raphael.jesus@estacio.br](mailto:raphael.jesus@estacio.br)
* **Período**: Pós-Graduação
* **Data de Entrega**: *04/04/2026*
* **Carga Horária Estimada**: 16 horas de dedicação (idealmente distribuídas em 4 dias de 4 horas).

---

## 😁 Exemplos para consulta, matéria de aula no SAVA e:
* [https://colab.research.google.com/drive/1zDGpev-fxv0rLcNEGymadpjpPZYhZIFD?usp=sharing](https://colab.research.google.com/drive/1zDGpev-fxv0rLcNEGymadpjpPZYhZIFD?usp=sharing) 
* [https://github.com/professorRaphael/Exemplo_FastAPI_Dash](https://github.com/professorRaphael/Exemplo_FastAPI_Dash)
* [https://github.com/professorRaphael/exemplo-streamlit](https://github.com/professorRaphael/exemplo-streamlit)
* [https://github.com/professorRaphael/ProjetoMercado](https://github.com/professorRaphael/ProjetoMercado)
* [https://github.com/professorRaphael/streamlit_flask](https://github.com/professorRaphael/streamlit_flask)

---

## 🎯 Objetivo

Construir uma aplicação **enxuta** que una os pilares vistos em aula:

1. **Pandas** para ler um CSV e calcular estatísticas simples;
2. **Programação Funcional (map/filter/reduce)** em um mini-desafio;
3. **API com FastAPI** para expor resultados.

> **Opcional (+)**: adicionar **POO (classes)** e uma **interface Streamlit** consumindo a API.

---

## ⏱️ Sugestão de Cronograma (16 Horas)
Para otimizar seu tempo, sugerimos a seguinte divisão de estudos e desenvolvimento:
* **Dia 1 (4h):** Geração de dados (CSV), manipulação básica com Pandas e criação do arquivo `stats.json`.
* **Dia 2 (4h):** Resolução do Desafio FP (Programação Funcional) e testes isolados da função.
* **Dia 3 (4h):** Criação da API via FastAPI, criação dos endpoints e documentação.
* **Dia 4 (4h):** Refatoração (aplicação de POO opcional), integração com Streamlit (opcional) e empacotamento do repositório/README.

---

## ✅ Escopo mínimo (obrigatório)

### 1) Dados
* Use um CSV pequeno (pode ser o exemplo `produto,preco,qtd` ou gerar outro aleatoriamente com pelo menos **100 linhas**, como visto em aula).
* Gere a coluna calculada `receita = preco * qtd`.

### 2) Estatísticas (Pandas)
Calcule e salve em um arquivo `stats.json` pelo menos as seguintes métricas:
* `qtd_total`, `receita_total`, `preco_medio`.

### 3) Mini-desafio FP (sem `for/while`, `sum`, `len`)
Implemente uma função com a seguinte assinatura:

```python
def analisar(lista, limite) -> dict:
    # Retorna: {"soma_quadrados": int, "contagem": int, "media_inteira": int}
    pass
```

**Regras:**
* Filtre apenas os números **pares** que sejam **maiores que o limite**.
* **Eleve** esses números filtrados **ao quadrado**.
* Reduza a lista acumulando uma tupla ou dicionário com **(soma, contagem)**.
* Retorne a **média inteira** `soma // contagem` (retorne 0 se a contagem for 0).
* **Restrição:** Use **apenas** `map`, `filter`, e `reduce` (do módulo `functools`).

> **Aplicação:** Aplique o desafio sobre uma coluna numérica do seu CSV (ex.: a coluna `qtd` com `limite=2`) e inclua o resultado dentro do arquivo `stats.json`.

### 4) API com FastAPI
Implemente os seguintes endpoints:
* `GET /health` → Retorna `{"status": "ok"}`
* `GET /stats` → Lê e retorna o conteúdo do arquivo `stats.json`
* `POST /soma` → Recebe um JSON `{"x": float, "y": float}` e retorna `{"resultado": x + y}`

> **Dica:** Gere o `stats.json` com um script simples (ex: `python src/make_stats.py`) **antes** de subir a sua API.

---

## 🧱 Organização sugerida do projeto

```text
seu_projeto/
  data/
    dados.csv
  src/
    core/
      metrics.py         # função 'analisar' (FP)
      (opcional) modelos.py  # classes para POO (ver abaixo)
    make_stats.py        # lê CSV, calcula estatísticas e grava stats.json
    app.py               # FastAPI com /health, /stats, /soma
  stats.json             # gerado pelo make_stats.py
  requirements.txt
  README.md
```

---

## 🧠 OOP — Orientação a Objetos (opcional + recomendado)

Implemente **duas classes simples** (utilizando *type hints* e *docstrings*):

* `DataLoader`: Responsável por guardar caminhos de arquivo, executar o `load()` e fazer a validação das colunas mínimas do CSV.
* `StatsService`: Recebe um `DataFrame` e expõe os métodos: `qtd_total()`, `receita_total()`, `preco_medio()`, e `desafio_fp(coluna, limite)` (reutilizando a função `analisar`).

> **Objetivo:** Mostrar **coesão** (cada classe cuida do seu papel específico) e facilitar testes unitários.

---

## 🖥️ Streamlit (opcional)

Crie um app interativo com Streamlit que:
* Faça uma requisição HTTP para a sua API (`/stats`) e mostre os números/métricas na tela.
* Renderize 1 gráfico simples (ex: histograma de `preco` ou `receita`).
* Permita testar o endpoint `/soma` através de um formulário interativo.

> Você deve rodar a **API** e o **Streamlit** em terminais separados:
>
> ```bash
> # Terminal 1
> python -m uvicorn src.app:app --reload
> 
> # Terminal 2
> streamlit run ui/app.py
> ```

---

## 🧪 Requisitos de entrega

* Repositório (GitHub/GitLab) contendo:
  * `data/dados.csv`, pasta `src/` completa, `stats.json` e `requirements.txt`.
  * `README.md` detalhado com instruções de: **como instalar**, **como gerar os stats**, **como subir a API** e (se implementado) **como rodar o Streamlit**.
  * 1 *print* da página interativa **/docs** (Swagger) da API.
  * 1 *print* do retorno em formato JSON da rota **/stats**.
* O código deve executar perfeitamente e sem erros após o comando `pip install -r requirements.txt`.

---

## 📝 Rubrica de avaliação (100 pts)

* **Funcionalidade básica (35 pts):** Estatísticas corretas no `stats.json` e API com `/health` e `/stats` funcionando perfeitamente.
* **Desafio FP (map/filter/reduce) (20 pts):** Implementação correta da lógica matemática sem o uso de `for/while`, `sum` e `len`.
* **Qualidade/Organização (15 pts):** Estrutura de pastas mínima respeitada, nomenclatura clara de variáveis/funções e um README objetivo.
* **API — contrato e respostas (20 pts):** Endpoints respondendo JSON válido e tratamento de mensagens de erro amigáveis.
* **POO (10 pts, bônus se opcional):** Pontos pela presença e bom uso das classes estruturais (`DataLoader`, `StatsService`).

### Pontos opcionais (+ até 10 pts)
* **Streamlit consumindo a API** (+5)
* **Gráfico simples (Matplotlib/Seaborn)** (+3)
* **Teste rápido automatizado (ex.: `pytest` para a função `analisar`)** (+2)

---

## 🚀 Passo a passo sugerido 

1. Crie o seu arquivo `requirements.txt` incluindo: `fastapi`, `uvicorn`, `pandas`, `pydantic` (e opcionalmente `streamlit`, `matplotlib`).
2. Implemente a função pura `analisar()` dentro de `src/core/metrics.py`.
3. Escreva o script `src/make_stats.py` para ler o CSV, calcular as estatísticas exigidas e exportar o `stats.json`.
4. Implemente o servidor `src/app.py` com as rotas `/health`, `/stats` e `/soma`.
5. *(Opcional)* Crie o arquivo `src/core/modelos.py` com as classes de POO e refatore seu `make_stats.py` para utilizá-las.
6. *(Opcional)* Crie a interface `ui/app.py` (Streamlit ou Dash) consumindo os dados diretamente de `http://127.0.0.1:8000/stats`.

---

## 📦 Exemplo de `requirements.txt`

```text
fastapi
uvicorn
pandas
pydantic
# opcionais
streamlit
matplotlib
seaborn
```

---

## 🤝 Observações
* O trabalho é estritamente **individual**.
* Dúvidas podem ser encaminhadas por e-mail.
* Projetos entregues fora do prazo seguirão o regulamento oficial da disciplina.

**Boa prática e bom código!**
