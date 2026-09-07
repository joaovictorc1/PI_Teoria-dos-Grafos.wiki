# Épico 1: Configuração Inicial e Infraestrutura
## (Foco em preparar o ambiente para os 4 desenvolvedores atuarem sem conflitos)
### Tarefa 1.1: Criar repositório no GitHub e configurar Kanban
* Tamanho: P
* Descrição: Iniciar repositório, adicionar o arquivo .gitignore específico para linguagem C, convidar os 4 membros e criar as colunas do GitHub Projects (To Do, In Progress, Review, Done).
### Tarefa 1.2: Estruturar pastas do projeto e criar Makefile
* Tamanho: P
* Descrição: Criar pastas padrão (ex: src, include, data, obj) e escrever o script Makefile para automatizar a compilação do código em C.
# Épico 2: Obtenção e Tratamento de Dados (RF01)
## (Foco em resolver a pendência da base de dados logo no início)
### Tarefa 2.1: Pesquisar e selecionar dataset de topologia de redes
* Tamanho: M
* Descrição: Buscar bases de dados reais (ex: SNAP Stanford, CAIDA, Topology Zoo) com no mínimo 1.000 vértices. O dataset deve representar roteadores e conexões de um provedor de internet (ISP).
### Tarefa 2.2: Tratar e converter o dataset para formato de leitura
* Tamanho: M
* Descrição: Desenvolver um script rápido (em Python, C ou manipulação de texto) para limpar dados irrelevantes e gerar um arquivo CSV ou TXT contendo apenas as arestas (Origem, Destino), facilitando a leitura no programa principal em C.
# Épico 3: Modelagem das Estruturas de Dados em C (RNF01, RF02)
## (Foco no motor do projeto. Implementação autoral, sem bibliotecas prontas)
### Tarefa 3.1: Implementar estrutura base do Grafo e leitura do arquivo
* Tamanho: M
* Descrição: Codificar em C as structs básicas e a rotina de entrada/saída (File I/O) para carregar os milhares de vértices e arestas do CSV/TXT para a memória RAM.
### Tarefa 3.2: Implementar o Grafo em Lista de Adjacência
* Tamanho: M
* Descrição: Codificar a alocação dinâmica utilizando ponteiros e listas encadeadas para representar as conexões da rede.
# Épico 4: Análise Estrutural e Negócio (Estudo de Caso)
## (Foco em resolver o problema do provedor de internet)
### Tarefa 4.1: Implementar o Algoritmo de Busca em Profundidade (DFS)
* Tamanho: M
* Descrição: Escrever o algoritmo de DFS em C, garantindo que ele funcione independentemente da estrutura escolhida (Lista ou Matriz).
### Tarefa 4.2: Implementar algoritmo para detecção de Vértices de Articulação
* Tamanho: G
* Descrição: Utilizar a base da DFS (ex: Algoritmo de Tarjan com tempo de descoberta/low) para identificar os nós críticos da rede. (Esta é a tarefa mais complexa da Fase I).
### Tarefa 4.3: Extrair respostas de negócio e gerar relatório de saída
* Tamanho: P
* Descrição: Fazer o programa imprimir no console (ou em um arquivo de saída) quais são os roteadores exatos que, se atacados por DDoS, partiriam a rede ao meio, isolando clientes.
# Épico 5: Métricas e Protocolo Experimental (RF03)
## (Foco em preparar os dados brutos para os futuros gráficos do artigo SBC)
### Tarefa 5.1: Implementar medição de tempo de execução
* Tamanho: P
* Descrição: Incluir bibliotecas nativas de tempo do C (como time.h ou sys/time.h) para calcular os milissegundos gastos na execução da DFS e na leitura de dados. Gerar logs.
### Tarefa 5.2: Implementar medição comparativa de consumo de memória
* Tamanho: M
* Descrição: Criar a lógica para estimar e registrar o tamanho em bytes consumido pela estrutura de Lista versus a estrutura de Matriz para o mesmo dataset carregado.
### Tarefa 5.3: Implementar geração de subconjuntos e teste de estresse
* Tamanho: G
* Descrição: Criar rotina para que o código execute a análise em recortes progressivos do grafo (ex: N=100, N=500, N=1000) e exporte um arquivo CSV com os tempos de execução, preparando os dados para a plotagem futura do crescimento assintótico.
# Épico 6: Documentação e Artigo Científico (Padrão SBC)
## (Foco em registrar a metodologia, decisões técnicas e resultados da Fase I com rigor acadêmico)
### Tarefa 6.1: Configurar template e estrutura base do documento
* Tamanho: P
* Descrição: Configurar o documento para o formato A4 em coluna única, com margens específicas (3,5 cm superior, 2,5 cm inferior e 3,0 cm nas laterais). Definir a fonte principal do texto como Times, tamanho 12. Criar a estrutura inicial exigida: resumo, introdução, metodologia, resultados e conclusão.  
### Tarefa 6.2: Escrever Resumo, Abstract e Introdução
* Tamanho: M
* Descrição: Apresentar o estudo de caso do provedor de internet (ISP). Escrever o Resumo e o Abstract tomando extremo cuidado para que nenhum dos dois ultrapasse o limite máximo de 10 linhas e garantindo que fiquem na primeira página.  
### Tarefa 6.3: Documentar Metodologia (Fase I)
* Tamanho: M
* Descrição: Descrever a linguagem utilizada (C puro) e como foi feita a modelagem dos dados reais na estrutura de Lista de Adjacência. Explicar a lógica aplicada na Busca em Profundidade (DFS) para encontrar os vértices de articulação (roteadores críticos).
### Tarefa 6.4: Formatar Resultados e Gráficos Assintóticos
* Tamanho: M
* Descrição: Inserir os gráficos de tempo de execução (gerados na Tarefa 5.3) mostrando o crescimento $O(\vert{}V\vert{} + \vert{}E\vert{})$. Garantir que as legendas de todas as figuras e tabelas usem a fonte Helvetica, tamanho 10, em negrito, com recuo adequado caso passem de uma linha.