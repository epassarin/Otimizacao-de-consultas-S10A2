## ATIVIDADE
### Semana 10 Aula 2
### Banco de Dados NoSQL

> **Banco de Dados Avançado – Otimização de Consultas em NoSQL (MongoDB)**

No **MESMO PADRÃO da anterior**, contendo:

*   ✅ passo a passo detalhado
*   ✅ explicação de cada atividade
*   ✅ script de fala do professor
*   ✅ atividades nomeadas
*   ✅ códigos completos e organizados para entrega

***

# 🧪 ATIVIDADE PRÁTICA – OTIMIZAÇÃO DE CONSULTAS EM NoSQL (MongoDB)

***

## 📌 Tema da Atividade

**Banco de Dados Avançado – Otimização de Consultas**

📍 Continuação do sistema de **e-commerce NoSQL**

***

## 🎯 Objetivo para o Aluno (linguagem simples)

*   Entender por que algumas consultas são **lentas**
*   Aprender a **otimizar buscas em MongoDB**
*   Usar **índices, filtros e projeções**
*   Melhorar a performance sem mudar a aplicação

***

# 🧑‍🏫 1. SCRIPT DE ABERTURA DO PROFESSOR (Doug Lemov – Hook)

**Professor (fala):**

> “Vocês já perceberam que nem sempre o app trava, mas às vezes fica lento?”

*(pausa)*

> “Hoje vocês vão aprender a **consertar a lentidão sem trocar o banco**.”

***

# 💻 2. PRÉ-REQUISITOS PARA A ATIVIDADE

✅ Esta atividade usa:

*   MongoDB já instalado
*   Python
*   Banco **ecommerce**
*   Coleção **produtos** já preenchida

📌 *É a continuação direta da atividade NoSQL anterior.*

***

# 🧩 3. ATIVIDADES PRÁTICAS (PASSO A PASSO)

***

## ✅ ATIVIDADE 1 – Consulta NÃO Otimizada

### 🎯 Objetivo

Identificar uma consulta que gera lentidão.

### 📄 Arquivo: `consulta_lenta.py`

```python
from pymongo import MongoClient

client = MongoClient("mongodb://localhost:27017/")
db = client["ecommerce"]

produtos = db.produtos.find({})

for produto in produtos:
    print(produto)
```

🧑‍🏫 **Professor (explicação):**

> “Essa consulta pede **tudo**, mesmo quando não precisamos.”

📌 Problemas:

*   Retorna muitos dados
*   Consome mais memória
*   Mais lenta conforme o banco cresce

***

## ✅ ATIVIDADE 2 – Consulta Otimizada com Filtro e Projeção

### 🎯 Objetivo

Buscar apenas o que é necessário.

### 📄 Arquivo: `consulta_otimizada.py`

```python
from pymongo import MongoClient

client = MongoClient("mongodb://localhost:27017/")
db = client["ecommerce"]

produtos = db.produtos.find(
    {"preco": {"$gt": 100}},
    {"nome": 1, "preco": 1, "_id": 0}
)

for produto in produtos:
    print(produto)
```

🧑‍🏫 **Professor:**

> “Agora o banco recebeu uma instrução clara:  
> mostre apenas o que importa.”

✅ Melhorias:

*   Menos dados retornados
*   Menor uso de rede
*   Consulta mais rápida

***

## ✅ ATIVIDADE 3 – Criação de Índice

### 🎯 Objetivo

Acelerar buscas usando índices.

### 📄 Arquivo: `criar_indice.py`

```python
from pymongo import MongoClient

client = MongoClient("mongodb://localhost:27017/")
db = client["ecommerce"]

db.produtos.create_index([("preco", 1)])

print("Índice criado no campo 'preco'")
```

🧑‍🏫 **Professor (analogia):**

> “Índice é como o índice de um livro.  
> Você não precisa ler tudo para achar a página.”

***

## ✅ ATIVIDADE 4 – Consulta com Índice

### 🎯 Objetivo

Comparar desempenho com índice ativo.

### 📄 Arquivo: `consulta_com_indice.py`

```python
from pymongo import MongoClient

client = MongoClient("mongodb://localhost:27017/")
db = client["ecommerce"]

produtos = db.produtos.find({"preco": {"$gt": 100}})

for produto in produtos:
    print(produto)
```

📌 Resultado esperado:

*   Consulta mais rápida
*   Melhor resposta do sistema

***

## ✅ ATIVIDADE 5 – Consulta com `$lookup` (Join NoSQL)

### 🎯 Objetivo

Entender quando joins prejudicam performance.

### 📄 Arquivo: `lookup_ineficiente.py`

```python
from pymongo import MongoClient

client = MongoClient("mongodb://localhost:27017/")
db = client["ecommerce"]

pedidos = db.pedidos.aggregate([
    {
        "$lookup": {
            "from": "clientes",
            "localField": "cliente_id",
            "foreignField": "_id",
            "as": "cliente_info"
        }
    }
])

for pedido in pedidos:
    print(pedido)
```

🧑‍🏫 **Professor:**

> “Isso funciona, mas em bancos grandes pode ficar pesado.”

***

## ✅ ATIVIDADE 6 – `$lookup` Otimizado com `$match`

### 🎯 Objetivo

Aplicar filtragem para reduzir dados processados.

### 📄 Arquivo: `lookup_otimizado.py`

```python
from pymongo import MongoClient

client = MongoClient("mongodb://localhost:27017/")
db = client["ecommerce"]

pedidos = db.pedidos.aggregate([
    {
        "$lookup": {
            "from": "clientes",
            "localField": "cliente_id",
            "foreignField": "_id",
            "as": "cliente_info"
        }
    },
    {
        "$match": {
            "cliente_info.ativo": True
        }
    }
])

for pedido in pedidos:
    print(pedido)
```

✅ Resultado:

*   Menos registros
*   Melhor desempenho
*   Uso inteligente do pipeline

***

# ✅ 4. RESUMO DAS ATIVIDADES (PARA ENTREGA)

| Atividade           | Arquivo                  |
| ------------------- | ------------------------ |
| Consulta lenta      | `consulta_lenta.py`      |
| Consulta otimizada  | `consulta_otimizada.py`  |
| Criação de índice   | `criar_indice.py`        |
| Consulta com índice | `consulta_com_indice.py` |
| Lookup ineficiente  | `lookup_ineficiente.py`  |
| Lookup otimizado    | `lookup_otimizado.py`    |

***

# 🏁 5. PERGUNTAS DE FECHAMENTO (SCRIPT DO PROFESSOR)

🧑‍🏫 **Professor (Cold Call):**

1.  “Por que buscar todos os campos deixa o sistema lento?”
2.  “Para que serve um índice no MongoDB?”
3.  “Por que o `$lookup` deve ser usado com cuidado?”

✅ Respostas esperadas:

*   Menos dados = mais velocidade
*   Índices aceleram buscas
*   Join pesa em dados grandes

***

## 🧠 MENSAGEM FINAL PARA O ALUNO

> “Sistema rápido não é sorte.  
> É consulta bem pensada.”

***

