# Backlog — Fase II: Otimização e Complexidade

**Projeto:** Teoria dos Grafos — Redes de Computadores e Data Centers  
**Linguagem:** C  
**Dataset atual:** `CA-GrQc_com_pesos.txt`  
**Objetivo:** Implementar e avaliar algoritmos de otimização polinomial e NP-Difícil, realizando testes experimentais e documentando os resultados em um artigo científico.

---

### 1. Selecionar e preparar o dataset ponderado

**Status:** Concluído

Pesquisar datasets com pelo menos 1.000 vértices, selecionar uma base adequada para os experimentos e adicionar pesos às arestas.

**Resultado:** Dataset CA-GrQc com 5.242 vértices, 28.980 registros de arestas e pesos fictícios inteiros de 1 a 100.

### 2. Preparar o grafo para os algoritmos de otimização

**Status:** Pendente

Definir a modelagem dos pesos e implementar o processamento do dataset em C, tratando laços, duplicatas e componentes desconexas. Decidir entre utilizar a maior componente conexa ou trabalhar com uma floresta geradora mínima.

Documentar a utilização de pesos simulados e a adequação do dataset ao estudo de caso.

### 3. Implementar o algoritmo de Árvore Geradora Mínima

**Status:** Pendente

Implementar Kruskal ou Prim em C, incluindo as estruturas auxiliares necessárias.

O algoritmo deverá identificar as conexões selecionadas, calcular o custo total e produzir uma árvore geradora mínima para cada componente processada.

### 4. Implementar a solução para Cobertura de Vértices

**Status:** Pendente

Implementar uma heurística gulosa para selecionar um conjunto reduzido de vértices capaz de cobrir todas as arestas.

Validar a cobertura obtida e, para instâncias pequenas, implementar uma solução exata por Backtracking ou outra abordagem adequada, permitindo comparar a qualidade das soluções.

### 5. Implementar os testes de correção dos algoritmos

**Status:** Pendente

Criar grafos pequenos com resultados conhecidos para verificar o funcionamento da Árvore Geradora Mínima e da Cobertura de Vértices.

Testar situações especiais, como grafos desconexos, pesos iguais, ciclos e vértices isolados, além de verificar os resultados obtidos com o dataset principal.

### 6. Realizar experimentos e analisar o desempenho

**Status:** Pendente

Executar os algoritmos em subconjuntos do grafo com diferentes quantidades de vértices, como N = 100, 500, 1.000, 2.000 e 4.000.

Registrar tempo de execução em milissegundos e consumo de memória. Comparar o desempenho experimental com a complexidade teórica, avaliar Lista e Matriz de Adjacência conforme os requisitos aplicáveis e comparar a heurística com a solução exata nas instâncias viáveis.

Gerar tabelas e gráficos dos resultados.

### 7. Elaborar o artigo científico da Fase II

**Status:** Pendente

Documentar a modelagem dos dados, a geração dos pesos, os algoritmos implementados, os procedimentos experimentais e os resultados obtidos.

Discutir desempenho, qualidade das soluções, limitações do modelo e aplicabilidade ao problema estudado.

Organizar o artigo conforme o padrão SBC, respeitando o limite de 4 a 6 páginas estabelecido para a entrega.

### 8. Integrar, revisar e entregar o projeto

**Status:** Pendente

Integrar os algoritmos à aplicação em C, verificar compilação e execução, organizar o repositório GitHub e documentar as instruções de utilização.

Realizar a validação final dos requisitos, revisar os resultados experimentais e preparar a entrega da aplicação e do artigo científico.

---

## Resultado esperado

Ao final da Fase II, o projeto deverá apresentar uma aplicação em C capaz de executar os algoritmos de otimização sobre grafos reais com pesos definidos, produzir soluções válidas, registrar métricas de desempenho e disponibilizar resultados experimentais documentados em artigo científico.