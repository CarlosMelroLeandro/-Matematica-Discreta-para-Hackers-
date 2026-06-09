# Matemática Discreta para Hackers

> Uma introdução prática à Matemática Discreta onde a programação em Python é o instrumento de exploração e validação dos conceitos teóricos.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.md)
[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![Version](https://img.shields.io/badge/versão-1.0-green.svg)](https://github.com/CarlosMelroLeandro/-Matematica-Discreta-para-Hackers-)

---

## Sobre o Livro

Este texto tem como principal objetivo proporcionar uma introdução à Matemática Discreta utilizando uma linguagem de programação como instrumento de estudo. Não pretendemos com isto incentivar o aluno a abandonar a resolução de problemas utilizando papel e lápis. Pelo contrário, procuramos evidenciar as limitações dos computadores como ferramentas de trabalho e como podem ser úteis para validar hipóteses e propriedades em estruturas e teorias matemáticas.

Nesse contexto, denominamos esta apresentação de **"Matemática Discreta para Hackers"**, enfatizando a importância de o aluno desmontar e reescrever uma área significativa da matemática, apenas com base na curiosidade e no entusiasmo pela programação.

Uma parte considerável destas notas tem sido utilizada por alunos do primeiro ano de um curso de Engenharia Multimédia. Aqui, enfatizamos a importância da autoaprendizagem em Matemática e Programação — áreas que frequentemente registam altos níveis de insucesso devido à dedicação inicialmente requerida. Esperamos que a programação estimule o interesse pela matemática e que esta forneça problemas de algoritmos interessantes para implementação.

A linguagem de programação **Python** adapta-se bem às exigências dos problemas matemáticos, sem introduzir complexidades superiores às da linguagem utilizada para descrever as estruturas matemáticas clássicas.

---

## Pré-requisitos e Instalação

### Requisitos

- **Python 3.x** — [python.org](https://www.python.org/downloads/)
- **Jupyter Notebook** — incluído no [Anaconda](https://www.anaconda.com/) ou instalável via `pip`

### Instalação

**1. Clonar o repositório**

```bash
git clone https://github.com/CarlosMelroLeandro/-Matematica-Discreta-para-Hackers-.git
cd -Matematica-Discreta-para-Hackers-
```

**2. (Opcional) Criar e activar um ambiente virtual**

```bash
python -m venv venv
# Linux / macOS
source venv/bin/activate
# Windows
venv\Scripts\activate
```

**3. Instalar as dependências**

```bash
pip install -r requirements.txt
```

**4. Iniciar o Jupyter Notebook**

```bash
jupyter notebook
```

---

## Estrutura do Repositório

```
-Matematica-Discreta-para-Hackers-/
├── Chapter1_Introducao.ipynb
├── Chapter2_Calculo_Proposicional.ipynb
├── Chapter3_Deducao_Natural.ipynb
├── Chapter4_Logica_de_predicados.ipynb
├── Chapter5_Teoria_de_conjuntos.ipynb
├── Chapter6_Python.ipynb
├── Chapter7_Relacaoes_Equivalencia_Ordem.ipynb
├── Chapter8_Estruturas_Algebricas.ipynb
├── Chapter9_Automatos.ipynb
├── images/
├── requirements.txt
├── LICENSE.md
└── README.md
```

---

## Como Usar Este Livro

Cada capítulo é um **notebook Jupyter independente** (`.ipynb`) que combina texto explicativo, demonstrações matemáticas e código Python executável. Pode abordá-los de duas formas:

**Localmente (recomendado):** Após clonar o repositório e instalar as dependências (ver secção acima), execute `jupyter notebook` na raiz do projecto e abra o capítulo desejado a partir do browser.

**No Google Colab:** Cada capítulo contém um botão *"Abrir no Colab"* no seu topo, permitindo a execução directa no browser sem qualquer instalação.

Recomenda-se a **leitura sequencial**, começando pelo Capítulo 1 (Introdução ao Python), especialmente para quem não tem experiência prévia com a linguagem.

---

## Google Colab

O Google Colab é a forma mais simples de usar este livro — não requer instalação, corre directamente no browser e é gratuito.

### Abrir um capítulo

**Opção 1 — Link directo (mais rápido):** cada notebook tem um botão *"Abrir no Colab"* no seu topo. Basta clicar para abrir imediatamente.

Os links seguem o formato:
```
https://colab.research.google.com/github/CarlosMelroLeandro/-Matematica-Discreta-para-Hackers-/blob/main/Chapter1_Introducao.ipynb
```

**Opção 2 — A partir do Colab:**
1. Ir a [colab.research.google.com](https://colab.research.google.com)
2. `File` → `Open notebook` → separador **GitHub**
3. Colar o URL do repositório e escolher o capítulo da lista

### Executar o código

Após abrir o notebook, o Colab cria uma máquina virtual temporária. As células devem ser executadas **pela ordem** — uma célula pode depender de variáveis definidas nas anteriores.

| Acção | Como fazer |
|---|---|
| Executar uma célula | `Shift + Enter` ou clicar em ▶ |
| Executar todas as células | `Runtime` → `Run all` |
| Guardar o meu trabalho | `File` → `Save a copy in Drive` |
| Sessão expirou | `Runtime` → `Run all` para recarregar |

### Guardar o seu trabalho

O Colab **não guarda alterações** no repositório original. Para preservar exercícios ou anotações próprias, use `File` → `Save a copy in Drive` — cria uma cópia permanente no Google Drive que persiste entre sessões.

### Instalar bibliotecas extra

Se um notebook precisar de uma biblioteca não incluída por defeito, instale-a directamente numa célula antes de a utilizar:

```python
!pip install sympy
```

### Limitação a ter em conta

O ambiente Colab reinicia ao fim de **~90 minutos de inactividade** ou quando o browser é fechado. Todas as variáveis em memória são perdidas e é necessário voltar a correr as células desde o início.

---

## Capítulos

| Capítulo | Descrição |
|---|---|
| [1. Introdução ao Python](Chapter1_Introducao.ipynb) | Fornece a base sólida em programação Python necessária para explorar os conceitos matemáticos. Aborda variáveis, operadores, estruturas de controlo, funções, listas, dicionários e funções lambda. |
| [2. Lógica Proposicional](Chapter2_Calculo_Proposicional.ipynb) | Introduz os fundamentos da lógica proposicional — proposições, conectivos lógicos e tabelas verdade — utilizando programação para validar argumentos. |
| [3. Dedução Natural](Chapter3_Deducao_Natural.ipynb) | Foca no sistema formal de dedução natural para construir provas matemáticas, com recurso a programação para verificar e validar provas. |
| [4. Lógica de Predicados](Chapter4_Logica_de_predicados.ipynb) | Estende a lógica proposicional com quantificadores e predicados, construindo provas formais num contexto mais expressivo através da dedução natural. |
| [5. Teoria de Conjuntos](Chapter5_Teoria_de_conjuntos.ipynb) | Introduz os conceitos fundamentais de conjuntos — subconjuntos, união, interseção, diferença e conjuntos infinitos — com visualização via diagramas de Venn em Python. |
| [6. Complementos de Python](Chapter6_Python.ipynb) | Aprofunda o conhecimento de Python: manipulação avançada de listas, compreensão de listas, tuplas, classes, objectos e tratamento de excepções. |
| [7. Relações de Ordem e Equivalência](Chapter7_Relacaoes_Equivalencia_Ordem.ipynb) | Estuda relações de ordem parcial e total, elementos maximal e minimal, classes de equivalência, partições e o teorema fundamental das relações de equivalência. |
| [8. Estruturas Algébricas](Chapter8_Estruturas_Algebricas.ipynb) | Introduz monoides e semigrupos como base para a modelação formal de linguagens e sistemas de processamento de informação. |
| [9. Autómatos](Chapter9_Automatos.ipynb) | Explora linguagens formais, gramáticas regulares, expressões regulares e autómatos finitos, com simulação em Python. |

---

## Contribuição

Contribuições são muito bem-vindas! Se encontrar um erro, tiver uma sugestão de melhoria ou quiser acrescentar conteúdo:

- **Reportar um problema:** Abra uma [issue](https://github.com/CarlosMelroLeandro/-Matematica-Discreta-para-Hackers-/issues) descrevendo o que encontrou.
- **Propor uma melhoria:** Faça um *fork* do repositório, aplique as alterações no seu ramo e abra um [pull request](https://github.com/CarlosMelroLeandro/-Matematica-Discreta-para-Hackers-/pulls) com uma descrição clara das mudanças.

Qualquer contribuição, por mais pequena que seja, ajuda a tornar este recurso melhor para toda a comunidade.

---

## Licença

Este projecto está licenciado sob a licença **MIT** — consulte o ficheiro [LICENSE.md](LICENSE.md) para mais detalhes.

Copyright © 2025 Carlos Leandro
