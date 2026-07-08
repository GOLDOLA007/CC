# 🎓 Cronograma de Estudos Integrados — Ciência da Computação

Este repositório serve para gerenciar e documentar o progresso no estudo integrado de Baixo Nível. O cronograma foi estruturado em **Níveis e Combos**, conectando os conceitos teóricos de **Matemática** com suas aplicações práticas em **Sistemas Digitais** e **Arquitetura de Computadores**.

## 📚 Links dos Livros Cadastrados

Para facilitar o acesso rápido durante os ciclos de estudo, os materiais de referência estão centralizados abaixo:

| Livro | Área de Estudo | Link de Acesso |
| :--- | :--- | :--- |
| **Sistemas Digitais: Princípios e Aplicações** | Circuitos Lógicos e Hardware | [Acessar PDF (Kufunda)](https://www.kufunda.net/publicdocs/Sistemas%20Digitais%20Princ%C3%ADpios%20e%20Aplica%C3%A7%C3%B5es%20(Ronald%20J.%20Tocci,%20Neal%20S.%20Widmer%20etc.).pdf) |
| **Organização Estruturada de Computadores** | Arquitetura de CPUs e Computadores | [Acessar PDF (Archive.org)](https://dn790003.ca.archive.org/0/items/TanenbaumOrganizacaoEstruturadaDeComputadores6Ed/Tanenbaum-Organizacao%20Estruturada%20de%20Computadores%206Ed.pdf) |
| **Fundamentos de Matemática Elementar (Vol. 1)** | Lógica, Conjuntos e Funções | [Acessar PDF (Degraus Concursos)](https://painel.degrausconcursos.com.br/wp-content/uploads/2023/11/FUNDAMENTOS-DA-MATEMATICA.pdf) |

---

### 📌 Notas de Uso no Repositório
* **Leitura Cirúrgica:** Lembre-se de consultar apenas as seções mapeadas nos combos de leitura para evitar sobrecarga de conteúdo teórico.
* **Aplicações:** Os códigos desenvolvidos com base nestas leituras teóricas (como simulações de portas lógicas ou Assembly) devem ser armazenados em pastas correspondentes a cada nível de estudo.

---

## 🟢 Nível 1: O Bit e a Lógica Pura
*Foco em entender o sinal digital inicial e a tomada de decisões lógicas básicas.*

<details open>
<summary><b>📚 Combo de Leitura 1: O Início do Sinal</b></summary>
<br>

- **Matemática (Cap. I):** Seções `I (Proposição)` e `II (Negação)`.
- **Sistemas Digitais (Cap. 1 & Cap. 3):** Seções `1.1 (Introdução a 1s e 0s)`, `1.5 (Representação de Quantidades)`, `3.1 (Variáveis Booleanas)` e `3.5 (Operação NOT)`.

<blockquote>
<b>⚙️ A Ponte Hardware-Software:</b><br>
Aqui você descobre que o conceito matemático de "negar uma proposição" é feito na vida real injetando eletricidade em uma porta inversora (NOT).
</blockquote>
</details>

<details>
<summary><b>📚 Combo de Leitura 2: Tomada de Decisão</b></summary>
<br>

- **Matemática (Cap. I):** Seção `III (Proposição composta — Conectivos)` e `IV (Condicionais)`.
- **Sistemas Digitais (Cap. 3):** Seções `3.2 (Tabelas-Verdade)`, `3.3 (Porta OR)` e `3.4 (Porta AND)`.
- **Organização de Computadores (Cap. 3):** Seção `3.1 (Portas e Álgebra Booleana)`.

<blockquote>
<b>⚙️ A Ponte Hardware-Software:</b><br>
O "Se... então" da matemática e os conectivos "E" / "OU" ganham vida na engenharia do chip por meio de malhas de transistores.
</blockquote>
</details>

---

## 🟡 Nível 2: A Estrada dos Dados e a Calculadora do Chip
*Foco em entender barramentos, armazenamento de bytes e cálculos aritméticos fundamentais.*

<details>
<summary><b>📚 Combo de Leitura 3: Organização de Palavras</b></summary>
<br>

- **Sistemas Digitais (Cap. 2):** Seções `2.1 e 2.2 (Conversões Binárias)`, `2.3 (Hexadecimal)` e `2.7 (Bytes, Nibbles e Palavras)`.
- **Organização de Computadores (Cap. 2):** Seções `2.2.1 (Bits)` e `2.2.2 (Endereços de Memória)`.

<blockquote>
<b>⚙️ A Ponte Hardware-Software:</b><br>
Você deixa de olhar para bits isolados e aprende como a memória organiza caixas de 8 bits (Bytes) para guardar as instruções do seu software.
</blockquote>
</details>

<details>
<summary><b>📚 Combo de Leitura 4: Operações Aritméticas e a ULA</b></summary>
<br>

- **Sistemas Digitais (Cap. 6):** Seções `6.1 (Adição/Subtração)`, `6.10 (Somador Paralelo)` e `6.16 (Circuito Integrado ALU)`.
- **Organização de Computadores (Cap. 3):** Seção `3.2 (Circuitos Lógicos Básicos)` — focando em `3.2.3 (Circuitos Aritméticos)`.

<blockquote>
<b>⚙️ A Ponte Hardware-Software:</b><br>
Você finalmente abre a caixa preta da ULA (Unidade Lógica e Aritmética) e vê como o circuito físico calcula a subtração que gera o delay de 2 segundos do seu LED.
</blockquote>
</details>

---

## 🟠 Nível 3: Automatização e Controle da CPU
*Foco em sincronismo temporal, execução automática de rotinas e loops infinitos.*

<details>
<summary><b>📚 Combo de Leitura 5: Ritmo e Sincronismo</b></summary>
<br>

- **Sistemas Digitais (Cap. 5 & Cap. 7):** Seções `5.5 (Sinais de Clock)` e `7.1 (Contadores)`.
- **Organização de Computadores (Cap. 2):** Seções `2.1.1 (Organização da CPU)` e `2.1.2 (Execução de Instrução)`.

<blockquote>
<b>⚙️ A Ponte Hardware-Software:</b><br>
Você estuda o Clock (o pulso que dita o tempo) e o ciclo de Busca-Decodificação-Execução. Você entenderá como o Program Counter avança sozinho linha por linha na memória.
</blockquote>
</details>

<details>
<summary><b>📚 Combo de Leitura 6: Estruturas de Loops</b></summary>
<br>

- **Organização de Computadores (Cap. 4 & Cap. 5):** Seções `4.1 (Um Exemplo de Microarquitetura)`, `5.4 (Endereçamento)` e `5.5.4 (Comparações e Desvios Condicionais)`.

<blockquote>
<b>⚙️ A Ponte Hardware-Software:</b><br>
É o fim do mistério do loop! Aqui você estuda como a instrução de JUMP altera fisicamente o endereço do ponteiro para fazer o processador voltar para a primeira linha do seu código do LED.
</blockquote>
</details>

---

## 🔵 Nível 4: Estruturas de Dados Avançadas e Software
*Tópicos de maturidade do curso. Conexão matemática direta com modelagem de bancos de dados e linguagens de programação.*

<details>
<summary><b>📚 Combo de Leitura 7: Modelagem de Dados</b></summary>
<br>

- **Matemática (Cap. II & Cap. IV):** Seções do Capítulo II de `Reunião, Interseção e Diferença de conjuntos` + Capítulo IV sobre `Produto Cartesiano e Relação Binária`.

<blockquote>
<b>🚀 Aplicação Prática em Software:</b><br>
Quando você tiver aulas de Banco de Dados SQL, você vai perceber que cruzar dados de tabelas de clientes e vendas usa exatamente essa teoria matemática de conjuntos.
</blockquote>
</details>

<details>
<summary><b>📚 Combo de Leitura 8: Construção de Sistemas</b></summary>
<br>

- **Matemática (Cap. V):** Seções `I` e `II (Conceito e Definição de Função)`.
- **Organização de Computadores (Cap. 6 & Cap. 7):** `Capítulo 6 inteiro (Sistemas Operacionais)` e Seção `7.1 (O que é uma linguagem de montagem/Assembly)`.

<blockquote>
<b>🚀 Aplicação Prática em Software:</b><br>
Esse bloco final conecta a teoria matemática de mapear entradas e saídas (Funções) com a criação de grandes sistemas operacionais e códigos em linguagens como C ou Assembly.
</blockquote>
</details>

---
👉 _Dica: Use as caixas expansíveis acima para checar o que ler a cada ciclo de estudo!_
