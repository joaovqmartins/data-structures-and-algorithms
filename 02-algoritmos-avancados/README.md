# Estruturas de Dados e Algoritmos Avançados

Exercícios, implementações e materiais da disciplina **Estruturas de Dados e Algoritmos Avançados**, do **Instituto Infnet**.

[← Voltar para o início do repositório](..)

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| [`TP1_Teste_de_Performance.ipynb`](TP1_Teste_de_Performance.ipynb) | Teste de Performance 1: heap binária máxima implementada do zero, com análise teórica e empírica. |
| [`TP2_Teste_de_Performance.ipynb`](TP2_Teste_de_Performance.ipynb) | Teste de Performance 2: Trie (autocomplete e autocorrect) e grafos (lista e matriz de adjacência), integrados e exportados em Mermaid. |
| [`TP3_Teste_de_Performance.ipynb`](TP3_Teste_de_Performance.ipynb) | Teste de Performance 3: busca em grafos (DFS e BFS), componentes conexas, menor caminho e Dijkstra aplicado a uma rede logística portuária. |
| [`AT_Assessment.ipynb`](AT_Assessment.ipynb) | Assessment: heap binária, Trie (autocomplete e autocorrect), BFS/DFS, Floyd-Warshall, Dijkstra, Prim e um exercício integrador de rotas de entrega com janelas de tempo. |

## Conteúdo de cada notebook

### TP1: Heap binária
1. **Motivação:** uso de heaps em um problema real de priorização dinâmica (fila de pronto-socorro).
2. **Estrutura:** classe `BinaryHeap` (heap máxima) usando apenas uma lista, com funções de índice de pai e filhos e invariantes documentadas.
3. **Inserção:** `insert` com *sift-up* e registro de cada troca.
4. **Remoção da raiz:** `extract_max` com *sift-down*, passo a passo até a heap ficar vazia.
5. **Busca:** `contains` linear e por que a heap não serve para buscas frequentes.
6. **Remoção arbitrária:** `delete` com reorganização por *sift-up* ou *sift-down*.
7. **Validação:** `is_valid_heap` para verificar se um array é uma heap válida.
8. **Construção em `O(n)`:** `build_heap` pelo algoritmo de Floyd, sem inserções individuais.
9. **Comparação:** `build_heap` vs inserção incremental, com contagem de operações.
10. **Heap sort parcial:** os k maiores elementos sem ordenar o array todo.
11. **Análise empírica:** contagem de operações em tamanhos crescentes, comparada com a teoria.
12. **Documentação:** arquitetura, decisões algorítmicas e roteiro para a apresentação em vídeo.

### TP2: Trie e grafos
1. **Trie:** classes `TrieNode` e `Trie`, com inserção e marcação de fim de palavra (`is_end`).
2. **Busca exata:** `search`, diferenciando prefixo existente de palavra completa.
3. **Busca por prefixo:** `starts_with` como base do autocomplete.
4. **Traversal:** `collect_words` / `_collect_words`, sem perdas nem duplicações.
5. **Autocomplete:** `autocomplete(prefix, k)` em ordem lexicográfica, com parada antecipada.
6. **Autocorrect:** maior prefixo compartilhado, com critério de desempate explícito.
7. **Lista de adjacência:** classe `GraphAdjList` com `add_vertex` e `add_edge`.
8. **Matriz de adjacência:** classe `GraphAdjMatrix` e comparação de memória e consulta com a lista.
9. **Definições operacionais:** vértice, aresta, lista e matriz, apontados no próprio código.
10. **Exportação Mermaid:** `to_mermaid` sem duplicação de arestas.
11. **Integração:** Trie como índice de vértices (`find_vertices_by_prefix`).
12. **Decisões de Projeto e Complexidade:** tabelas em Big O, escolha de representação e decisões justificadas.

### TP3: Busca em grafos e Dijkstra
1. **Formação de times:** componentes conexas com BFS, em `O(N + M)`.
2. **Passeios em túneis:** rótulo de componente para verificar cada par em `O(1)`, comparado com uma BFS por par.
3. **Conectividade dinâmica:** pontes e consultas na ordem dada, com BFS por consulta e union-find como conferência.
4. **DFS:** ordem de visita no grafo de produtos, com vizinhos em ordem lexicográfica e registro do backtracking.
5. **BFS:** ordem de visita por camadas e comparação com a DFS.
6. **Menor caminho:** BFS em rede social, reconstrução do caminho e prova de que ele é mínimo.
7. **Grafo direcionado:** DFS e BFS em um grafo de dependências e efeito da direção das arestas.
8. **Grafo ponderado:** classe `WeightedGraph` e BFS ignorando pesos na rede do porto.
9. **Dijkstra:** menores custos com heap, predecessores e registro de cada decisão.
10. **Rota ótima:** reconstrução por navegação reversa dos predecessores.
11. **Impacto dos pesos:** caminho da BFS (custo 15) vs caminho do Dijkstra (custo 12).
12. **Análise:** DFS, BFS e Dijkstra na mesma rede, papel e limitações de cada um e medição de tempo.

### Assessment: heaps, Tries e grafos
1. **Heap binária e Top-K:** `BinaryHeap` do zero (sem `heapq`), instrumentada, e Top-K em fluxo com min-heap de tamanho k.
2. **Validação e build-heap:** `is_valid_heap` e `build_heap` bottom-up, comparado com a inserção incremental.
3. **Deleção arbitrária:** `contains` e `delete` com regra para duplicatas e índice auxiliar valor → posições.
4. **Trie:** `insert`, `contains` e `list_words` em ordem lexicográfica, com poda por parâmetro.
5. **Autocomplete:** limite k com parada antecipada e priorização por frequência usando heap.
6. **Autocorrect:** maior prefixo compartilhado e até 1 substituição, com poda e desempate determinístico.
7. **Menor caminho com BFS:** reconstrução, ausência de caminho e heurística com vértices obrigatórios.
8. **DFS e BFS como geradores:** `(vertex, path)` e troca de lista por set com cache ordenado.
9. **Rede portuária:** Floyd-Warshall validado com Dijkstra e componentes conexas com threshold.
10. **Dijkstra:** `WeightedGraph`, `shortest_path_cost` e seleção linear vs heap.
11. **Prim:** árvore geradora mínima com desempate por `(peso, u, v)` e prova de conectividade.
12. **Integrador:** rota de entregas no Rio de Janeiro com janelas de tempo, heurística gulosa com heap e comparação com a força bruta.

## Observações

- A biblioteca `pandas` é usada para exibir as tabelas de resultados do exercício 11 do TP1.
- O TP3 usa `heapq` como fila de prioridade do Dijkstra. O Assessment não usa `heapq` nem bibliotecas de grafos: a `BinaryHeap` do exercício 1 é reaproveitada no Top-K, no autocomplete, no Dijkstra, no Prim e na rota de entregas.
- Os tempos medidos em milissegundos mudam a cada execução e de máquina para máquina; as contagens de operações não mudam.
