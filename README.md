# Praticando Python: Estruturas de Dados 📚

![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-yellow.svg)
![Curso](https://img.shields.io/badge/Curso-Praticando%20Estruturas%20de%20Dados-orange)

## 📋 Sobre o Projeto

**Praticando Python: Estruturas de Dados** é o quarto passo na minha jornada para Engenharia de Inteligência Artificial. Este repositório documenta minha evolução no curso onde aprofundo meus conhecimentos em estruturas de dados fundamentais: listas, tuplas, dicionários e compreensões (list/dict comprehensions).

Agora que já dominei os fundamentos da linguagem, orientação a objetos e análise básica de dados, é hora de praticar com estruturas mais complexas e técnicas de manipulação eficiente de dados.

## 🎯 Minha Trilha para Engenharia de IA

```
🚀 Python Básico (Sabor Express - Estrutural) ✅ Concluído
   ↓
🧠 Python: Orientação a Objetos (Sabor Express - POO) ✅ Concluído
   ↓
📊 Python: Trabalhando com Dados ✅ Concluído
   ↓
📚 Praticando Python: Estruturas de Dados ⬅️ Você está aqui
   ↓
🤖 Fundamentos de Machine Learning
   ↓
🧬 Deep Learning & Redes Neurais
   ↓
⚡ Engenharia de IA (Objetivo Final)
```

## 📁 Estrutura do Projeto

```
praticando-python-estruturas-dados/
│
├── aula01.ipynb          # 🎯 Listas, Tuplas e Compreensões
│
└── README.md             # Documentação do projeto
```

## 📚 O que Aprendi

### **Listas vs Tuplas**
- **Listas**: mutáveis, ideais para dados que podem mudar
- **Tuplas**: imutáveis, ideais para dados fixos e mais eficientes

```python
# Lista - mutável
lista = [0, 'banana', 'pizza', 3.14]
lista[0] = 10  # ✅ funciona

# Tupla - imutável
tupla = (0, 'banana', 'pizza', 3.14)
tupla[0] = 10  # ❌ TypeError
```

### **List Comprehension**
Transformação e filtragem de dados de forma concisa:

```python
# Extrair preços
precos = [produto[1] for produto in produtos]

# Soma direta
soma_precos = sum([produto[1] for produto in produtos])

# Com condicional
status_estoque = [[produto[0], "Estoque baixo" if produto[2] < 20 else "Estoque OK"] 
                   for produto in produtos]
```

### **Dict Comprehension**
Criação de dicionários de forma eficiente:

```python
# Com desconto condicional
estoque_desconto = {
    nome: {
        "quantidade": dados["quantidade"],
        "preco": dados["preco"] * 0.9 if dados["preco"] > 20 else dados["preco"]
    }
    for nome, dados in estoque.items()
}
```

### **Set Comprehension**
Criação de conjuntos (elementos únicos):

```python
classificacao_usuarios = {(nome, "Adulto" if idade > 18 else "Menor") 
                          for nome, idade in usuarios.items()}
```

## 📊 Exercícios Práticos Realizados

### 01 - Cadastro de Atletas
- Lista com [nome, altura, peso] de 20 atletas
- Exibição formatada dos dados

### 02 - Conversão para Tupla
- Transformação da lista de atletas em tuplas imutáveis
- Garantia de integridade dos dados

### 03 - Cálculo de Média de Alturas
- Extração de alturas com list comprehension
- Cálculo da média aritmética

### 04 - Filtro por IMC
- Identificação de atletas com sobrepeso (IMC > 25)
- Filtro com list comprehension

### 05 - Classificação por IMC
- Classificação "Sobrepeso" ou "Peso normal"
- Compreensão com condicional ternário

### 06 - Classificação de Livros
- Livros como tuplas (nome, ano)
- Classificação "Clássico" (ano < 2000) ou "Moderno"

### 07 - Catálogo de Livros
- Transformação de tuplas em dicionário estruturado
- Estrutura: {nome: {"autor": autor, "ano": ano}}

### 08 - Filtro de Livros Antigos
- Seleção de livros publicados antes de 1950
- List comprehension com condicional

### 09 - Idade dos Livros
- Cálculo da idade dos livros (2025 - ano)
- Dict comprehension com campo adicional

### 10 - Classificação de Usuários
- Dicionário {nome: idade}
- Classificação "Adulto" (idade > 18) ou "Menor"
- Set comprehension para garantir unicidade

## 🧠 Conceitos Aplicados

| Conceito | Exemplo no Projeto |
|----------|-------------------|
| **Listas mutáveis** | `atletas = [["Maria", 1.75, 65], ...]` |
| **Tuplas imutáveis** | `atleta_tupla = [(nome, altura, peso), ...]` |
| **List Comprehension** | `[altura for _, altura, _ in atletas]` |
| **Dict Comprehension** | `{nome: {"autor": autor, "ano": ano} for ...}` |
| **Set Comprehension** | `{(nome, "Adulto" if idade > 18 else "Menor") for ...}` |
| **Condicional ternário** | `"Sobrepeso" if imc > 25 else "Peso normal"` |
| **Filtro com if** | `[nome for nome, _, _ in atletas if imc > 25]` |
| **Desempacotamento** | `for nome, altura, peso in atletas:` |
| **Placeholder `_`** | `for _, altura, _ in atletas` |

## 🔗 Conexão com Ciência de Dados e IA

| Estrutura | Aplicação em Dados/IA |
|-----------|----------------------|
| **Listas** | Coleções de dados, features, batches |
| **Tuplas** | Coordenadas, configurações imutáveis |
| **Dicionários** | Dados estruturados, JSON, parâmetros de modelos |
| **List Comprehension** | Transformação rápida de datasets |
| **Dict Comprehension** | Criação de features a partir de dados brutos |
| **Set Comprehension** | Valores únicos, categorias distintas |

## 🚀 Como Executar

1. **Pré-requisito:** Python 3.x com Jupyter Notebook/Colab
2. **Abra o notebook:**
   ```bash
   # No Google Colab
   # Faça upload do arquivo aula01.ipynb
   
   # Ou localmente
   jupyter notebook aula01.ipynb
   ```

## 📈 Estatísticas do Projeto

- **Total de aulas:** 1 (com 10 exercícios)
- **Conceitos praticados:** 10+
- **Tipos de estrutura:** 4 (listas, tuplas, dicionários, sets)
- **Compreensões:** 3 tipos (list, dict, set)

## 🔮 Próximos Passos

Com este aprofundamento em estruturas de dados, estou pronto para:

1. **Bibliotecas Científicas**
   - NumPy para arrays multidimensionais
   - Pandas para DataFrames e Series

2. **Análise de Dados Avançada**
   - Manipulação de datasets reais
   - Limpeza e transformação de dados

3. **Machine Learning**
   - Preparação de dados para modelos
   - Feature engineering

## 💭 Reflexão

> "Dominar estruturas de dados é como aprender a organizar ferramentas em uma oficina. Listas são gavetas versáteis, tuplas são etiquetas permanentes, dicionários são prateleiras organizadas por nome. Cada estrutura tem seu propósito, e saber escolher a certa faz toda diferença quando os dados começam a escalar."

---

**Desenvolvido com dedicação durante o curso "Praticando Python: estruturas de dados" da Alura** 🐍

*"Estruturas bem organizadas são a base de qualquer sistema inteligente."*