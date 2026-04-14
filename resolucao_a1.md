# Estudo de Caso A1 — O Problema da Entrega Inteligente

**Aluno:** Sérgio Pinton Pavanelli  
**RA:** 123220202  
**Unidade Curricular:** Estruturas de Dados e Análise de Algoritmos (0006963)  
**Professor:** Alexandre "Montanha" de Oliveira  
**UniBH — 2026/1**  
**Data:** 14/04/2026  

---

## Dados do Cenário (referência)

### Pedidos

| Pedido | Restaurante | Cliente | Prioridade | Preparo |
|--------|-------------|---------|------------|---------|
| P1 | Setor A (0, 2) | Setor B (4, 5) | Urgente | 5 min |
| P2 | Setor A (1, 1) | Setor C (7, 2) | Padrão | 10 min |
| P3 | Setor B (4, 4) | Setor A (0, 0) | Premium | 8 min |
| P4 | Setor C (6, 1) | Setor B (3, 6) | Padrão | 12 min |
| P5 | Setor B (5, 5) | Setor C (8, 1) | Urgente | 3 min |

### Entregadores

| Entregador | Posição | Capacidade | Veículo |
|------------|---------|------------|---------|
| E1 | (1, 1) | 2 pedidos | Bicicleta |
| E2 | (5, 3) | 2 pedidos | Moto |
| E3 | (7, 6) | 3 pedidos | Moto |

> Distância usada: Manhattan — `|x1 - x2| + |y1 - y2|`

---

## Questão 1 — Classificação do Problema (20 pontos)

### a) Classe de complexidade do problema de roteamento da FastBite

O problema de roteamento da FastBite pertence à classe **NP-Completo**.

Para justificar essa afirmação, é necessário recordar as definições formais:

- **Classe P:** conjunto de problemas de decisão para os quais existe um algoritmo determinístico que os resolve em tempo polinomial em relação ao tamanho da entrada. Exemplos: ordenação, busca binária, cálculo de menor caminho em grafos com pesos não-negativos (Dijkstra).

- **Classe NP:** conjunto de problemas de decisão para os quais uma solução candidata pode ser **verificada** em tempo polinomial por um algoritmo determinístico. Todo problema em P está em NP, mas a questão central da teoria da complexidade (P = NP?) permanece em aberto.

- **NP-Completo:** subconjunto de NP composto pelos problemas "mais difíceis" da classe. Um problema X é NP-Completo se: (1) X está em NP, e (2) todo problema em NP pode ser reduzido a X em tempo polinomial. Consequentemente, se qualquer NP-Completo puder ser resolvido em tempo polinomial, todos os problemas de NP também poderão.

**Por que o problema da FastBite é NP-Completo?**

Primeiramente, ele está em NP: dada uma atribuição completa de pedidos a entregadores e a ordem de visita de cada entregador, é possível verificar em tempo polinomial se todas as restrições são satisfeitas (capacidade máxima, janelas de tempo dos pedidos urgentes) e calcular o custo total da solução.

Em segundo lugar, o problema da FastBite é uma generalização direta do **Problema de Roteamento de Veículos (VRP)**, que por sua vez é uma extensão do **Problema do Caixeiro Viajante (TSP)**. O TSP é um dos problemas NP-Completos mais estudados da teoria da computação. Como o problema da FastBite admite redução polinomial a partir do TSP (demonstrado na alínea b), ele é pelo menos tão difícil quanto o TSP, confirmando sua classificação como NP-Completo.

Não existe, até o momento, nenhum algoritmo determinístico de tempo polinomial capaz de resolver o problema da FastBite de forma ótima para entradas arbitrárias.

---

### b) Redução intuitiva do problema da FastBite ao TSP

A redução consiste em transformar uma instância do problema de roteamento da FastBite em uma instância do TSP, preservando as relações estruturais essenciais.

**Passo a passo da redução:**

1. **Fixar um único entregador** com capacidade ilimitada. Isso elimina o componente de atribuição e isola o problema de roteamento puro.

2. **Construir um grafo completo** cujos nós representam todos os pontos relevantes: a posição inicial do entregador, os restaurantes (pontos de coleta) e os endereços dos clientes (pontos de entrega). Para `k` pedidos, temos `2k + 1` nós.

3. **Definir os pesos das arestas** como as distâncias entre cada par de pontos (Manhattan, no caso da FastBite).

4. **Formular a pergunta de decisão:** existe uma rota que parte da posição inicial do entregador, visita todos os `2k` pontos (respeitando a restrição de que o restaurante de cada pedido seja visitado antes do respectivo cliente) e retorna ao ponto de partida, com custo total menor que um limiar `C`?

Essa pergunta é uma instância do TSP com restrições de precedência — uma variante que continua sendo NP-Completo. O TSP clássico (sem precedência) é obtido simplesmente relaxando as restrições de ordem.

A transformação acima é executada em tempo polinomial (construção do grafo é O(k²)), confirmando que o problema da FastBite é **NP-difícil** (ao menos tão difícil quanto o TSP) e, como também está em NP, é **NP-Completo**.

---

### c) Inviabilidade da força bruta — cálculo combinatório

**Cenário:** 8 pedidos, 3 entregadores (cada um podendo receber até 3 pedidos).

A solução por força bruta exige enumerar todas as combinações possíveis de:

1. **Atribuição dos pedidos aos entregadores:** quantas maneiras existem de distribuir 8 pedidos entre 3 entregadores respeitando a capacidade máxima de 3 por entregador?

   Uma distribuição válida seria, por exemplo, (3, 3, 2). O número de formas de fazer essa partição específica é:

   ```
   C(8,3) × C(5,3) × C(2,2) = 56 × 10 × 1 = 560
   ```

   Somando todas as distribuições válidas (3+3+2, 3+2+3, 2+3+3, 3+1+4 — inválida, etc.), o total supera **600 partições distintas**.

2. **Ordem de visita dentro de cada entregador:** para cada atribuição, cada entregador com `k_i` pedidos pode visitá-los em `k_i!` ordens diferentes. No pior caso (3 pedidos por entregador):

   ```
   3! × 3! × 2! = 6 × 6 × 2 = 72 ordens por partição
   ```

3. **Total de combinações:**

   ```
   600 partições × 72 ordens ≈ 43.200 soluções candidatas
   ```

   Para apenas 8 pedidos e 3 entregadores. Em horário de pico, com 50 pedidos e 20 entregadores, esse número cresce para magnitudes astronômicas — na ordem de `50! / (distribuição)`, facilmente acima de `10^{64}`.

**Complexidade assintótica:**

O número de rotas possíveis para `n` pedidos distribuídos entre `m` entregadores cresce como **O(n!)** no mínimo (somente as permutações de visita), e mais precisamente como **O(m^n × n!)** quando se considera também todas as atribuições possíveis.

Mesmo com hardware moderno capaz de avaliar 10⁹ soluções por segundo, avaliar 10⁶⁴ soluções levaria mais tempo do que a idade do universo. A força bruta é, portanto, **computacionalmente inviável** para qualquer cenário de produção da FastBite.

---

## Questão 2 — Abordagem Gulosa (Greedy) (25 pontos)

### a) Funcionamento passo a passo no cenário

O algoritmo proposto pela equipe júnior opera em dois estágios: atribuição e roteamento.

**Estágio 1 — Atribuição (do pedido mais prioritário ao entregador mais próximo):**

Processando pedidos em ordem de prioridade (Urgente → Premium → Padrão):

**Iteração 1 — P1 (Urgente, restaurante em (0, 2)):**

| Entregador | Posição | Dist. Manhattan a (0,2) | Capacidade livre |
|------------|---------|--------------------------|-----------------|
| E1 | (1, 1) | \|1-0\| + \|1-2\| = **2** | 2 |
| E2 | (5, 3) | \|5-0\| + \|3-2\| = 6 | 2 |
| E3 | (7, 6) | \|7-0\| + \|6-2\| = 11 | 3 |

→ **E1 recebe P1** (menor distância = 2). E1 agora tem 1 pedido, capacidade restante: 1.

**Iteração 2 — P5 (Urgente, restaurante em (5, 5)):**

| Entregador | Posição | Dist. Manhattan a (5,5) | Capacidade livre |
|------------|---------|--------------------------|-----------------|
| E1 | (1, 1) | \|1-5\| + \|1-5\| = 8 | 1 |
| E2 | (5, 3) | \|5-5\| + \|3-5\| = **2** | 2 |
| E3 | (7, 6) | \|7-5\| + \|6-5\| = 3 | 3 |

→ **E2 recebe P5** (menor distância = 2). E2 agora tem 1 pedido, capacidade restante: 1.

**Iteração 3 — P3 (Premium, restaurante em (4, 4)):**

| Entregador | Posição | Dist. Manhattan a (4,4) | Capacidade livre |
|------------|---------|--------------------------|-----------------|
| E1 | (1, 1) | \|1-4\| + \|1-4\| = 6 | 1 |
| E2 | (5, 3) | \|5-4\| + \|3-4\| = **2** | 1 |
| E3 | (7, 6) | \|7-4\| + \|6-4\| = 5 | 3 |

→ **E2 recebe P3** (menor distância = 2). E2 agora tem 2 pedidos, capacidade restante: 0.

**Iteração 4 — P2 (Padrão, restaurante em (1, 1)):**

| Entregador | Posição | Dist. Manhattan a (1,1) | Capacidade livre |
|------------|---------|--------------------------|-----------------|
| E1 | (1, 1) | \|1-1\| + \|1-1\| = **0** | 1 |
| E2 | (5, 3) | — | 0 (cheio) |
| E3 | (7, 6) | \|7-1\| + \|6-1\| = 11 | 3 |

→ **E1 recebe P2** (menor distância = 0, entregador já no restaurante). E1 agora tem 2 pedidos, capacidade restante: 0.

**Iteração 5 — P4 (Padrão, restaurante em (6, 1)):**

| Entregador | Posição | Dist. Manhattan a (6,1) | Capacidade livre |
|------------|---------|--------------------------|-----------------|
| E1 | (1, 1) | — | 0 (cheio) |
| E2 | (5, 3) | — | 0 (cheio) |
| E3 | (7, 6) | \|7-6\| + \|6-1\| = **6** | 3 |

→ **E3 recebe P4** (único disponível). E3 agora tem 1 pedido.

**Resultado da atribuição:**

| Entregador | Pedidos atribuídos |
|------------|-------------------|
| E1 | P1, P2 |
| E2 | P5, P3 |
| E3 | P4 |

**Estágio 2 — Roteamento (nearest neighbor a partir da posição atual):**

- **E1** em (1,1): próximo ponto mais próximo entre restaurantes de P1(0,2) e P2(1,1). Dist. a P2_rest = 0, dist. a P1_rest = 2. → Vai a P2_rest(1,1) → coleta P2 → vai ao ponto mais próximo: P1_rest(0,2), dist. = 3 → coleta P1 → entrega P2 em (7,2), dist. = 9 → entrega P1 em (4,5), dist. = 6.

- **E2** em (5,3): próximos pontos P5_rest(5,5) dist.=2 e P3_rest(4,4) dist.=2 (empate). Prioridade urgente: P5_rest(5,5) → coleta P5 → P3_rest(4,4), dist.=2 → coleta P3 → entrega P5 em (8,1), dist.=7 → entrega P3 em (0,0), dist.=9.

- **E3** em (7,6): somente P4_rest(6,1), dist.=6 → coleta P4 → entrega P4 em (3,6), dist.=8.

---

### b) Por que o algoritmo é classificado como guloso

O algoritmo é guloso porque toma **decisões localmente ótimas e irrevogáveis** a cada passo, sem considerar o impacto global dessas escolhas.

A **propriedade de escolha local** aplicada é o critério do **vizinho mais próximo** (*nearest neighbor*): a cada iteração, o pedido não atribuído é alocado ao entregador com menor distância atual ao restaurante correspondente, sem avaliar se essa escolha compromete atribuições futuras.

Não há retrocesso (*backtracking*): uma vez que um pedido é atribuído a um entregador, essa decisão não é revisitada mesmo que uma atribuição posterior revele que outra distribuição seria globalmente mais eficiente.

---

### c) Contraexemplo — quando o greedy leva a solução subótima

**Cenário hipotético adaptado:**

Suponha que E1 esteja em (1,1) e existam dois pedidos:

- **PA:** restaurante em (1,2) → cliente em (10,10) — distância total da rota: 1 + 17 = 18
- **PB:** restaurante em (1,1) → cliente em (2,2) — distância total da rota: 0 + 2 = 2

E2 está em (8,8).

**Decisão gulosa para PA** (escolher entregador mais próximo do restaurante de PA):
- E1 dist. a PA_rest(1,2) = 1 → E1 recebe PA
- E2 então recebe PB: dist. de E2(8,8) a PB_rest(1,1) = 14 → custo total de E2: 14 + 2 = 16
- Custo total do sistema: 18 + 16 = **34**

**Solução alternativa (não encontrada pelo greedy):**
- E2 recebe PA: dist. de E2(8,8) a PA_rest(1,2) = 13 → custo de E2: 13 + 17 = 30
- E1 recebe PB: dist. de E1(1,1) a PB_rest(1,1) = 0 → custo de E1: 0 + 2 = 2
- Custo total do sistema: 30 + 2 = **32**

Nesse caso, a solução gulosa (custo 34) é pior que a solução alternativa (custo 32). O algoritmo greedy falha porque ao minimizar localmente a distância de E1 ao restaurante de PA, ignora que E1 é o único agente eficiente para PB, e que E2 absorveria PA com custo marginal relativamente menor no contexto global.

O mesmo fenômeno ocorre no cenário real da FastBite quando um entregador bem posicionado é "consumido" por um pedido de baixa prioridade, enquanto um pedido urgente — que precisaria dele — acaba sendo atribuído a um entregador mais distante.

---

### d) Complexidade de tempo do algoritmo guloso

**Fase de atribuição:**

Para cada um dos `n` pedidos, o algoritmo consulta os `m` entregadores disponíveis para encontrar o mais próximo. Isso requer O(m) operações por pedido, resultando em:

```
O(n × m)
```

**Fase de roteamento (nearest neighbor por entregador):**

Cada entregador com `k_i` pedidos atribuídos precisa ordenar suas paradas pelo critério de vizinho mais próximo. No pior caso, isso é equivalente a uma ordenação por distância a cada passo, com custo O(k_i²) por entregador. Somando sobre todos os entregadores e sabendo que `Σk_i = n`:

```
O(n²/m)  no caso médio  →  O(n²) no pior caso
```

Uma implementação simplificada que pré-ordena todas as paradas de uma vez tem custo O(n log n).

**Complexidade total:**

```
O(n × m + n log n)
```

Para os valores típicos da FastBite (n ~ 50-100 pedidos por ciclo, m ~ 20-50 entregadores), essa operação é executada em microsegundos — bem dentro do limite de 2 segundos exigido pelo sistema.

---

## Questão 3 — Programação Dinâmica e Divisão e Conquista (25 pontos)

### a) Aplicabilidade da Programação Dinâmica

**Sim, a Programação Dinâmica é aplicável** ao problema de roteamento de um único entregador com `k` pedidos. A abordagem clássica é o algoritmo de **Held-Karp**, que resolve o TSP com memoização.

**Definição informal do subproblema:**

```
dp[S][i] = custo mínimo de visitar todos os pontos do conjunto S,
           começando na posição inicial do entregador e terminando no ponto i,
           onde S ⊆ {todos os pontos de coleta e entrega} e i ∈ S
```

Para cada estado `(S, i)`, o algoritmo armazena o menor custo de percorrer exatamente os pontos em `S` e terminar em `i`. A transição é:

```
dp[S][i] = min_{j ∈ S \ {i}} { dp[S \ {i}][j] + dist(j, i) }
```

**Custo de tempo e espaço:**

Com `k` pedidos, há `2k` pontos (um restaurante e um cliente por pedido), mais o ponto de partida.

- **Tempo:** O(2^(2k) × (2k)²) = **O(2^(2k) × k²)**  
  Para k=3 (3 pedidos): 2^6 × 9 = 576 estados — trivial.  
  Para k=15: 2^30 × 225 ≈ **2,4 × 10¹¹** operações — inviável em 2 segundos.

- **Espaço:** O(2^(2k) × 2k) = **O(2^(2k) × k)**  
  Para k=15: 2^30 × 30 ≈ **32 GB de memória** — inviável em hardware convencional.

**Limite prático:**

A Programação Dinâmica com bitmask torna-se impraticável para k > 12-15 pontos em tempo real. Para a FastBite, onde um entregador pode ter até 3 pedidos simultâneos (6 pontos), a PD seria viável — mas, considerando expansões do sistema ou cenários com mais paradas, rapidamente deixa de ser aplicável. Ela é adequada como solução **off-line** ou para instâncias muito pequenas.

---

### b) Aplicabilidade de Divisão e Conquista

**Possibilidade de dividir o problema em subproblemas independentes:**

A Divisão e Conquista é aplicável ao problema da FastBite com ressalvas importantes. A ideia central seria **dividir geograficamente a cidade em zonas ou quadrantes** e resolver o problema de roteamento independentemente dentro de cada zona.

**Em que condições a divisão funciona bem:**

A divisão em subproblemas independentes só é eficaz quando os pedidos de uma zona são atendidos exclusivamente por entregadores daquela mesma zona. Isso ocorre de forma mais natural quando:

- A demanda está distribuída uniformemente entre as zonas.
- Existem entregadores suficientes em cada região.
- Os pedidos de uma zona raramente requerem passagem por outra zona.

**Como a divisão geográfica poderia ser explorada:**

1. Dividir a cidade em `z` zonas (por exemplo, quadrantes Norte/Sul/Leste/Oeste).
2. Atribuir entregadores a zonas com base em sua posição atual.
3. Resolver o problema de roteamento de forma independente em cada zona.
4. Recombinar os resultados (não há fase de *merge* significativa — cada entregador executa sua rota independentemente).

O custo total seria O(n/z × m/z + roteamento_por_zona), com ganho de escala pelo fator de divisão `z`.

**Limitações da abordagem:**

1. **Problema das fronteiras:** pedidos cujo restaurante está em uma zona e o cliente em outra não podem ser atribuídos a um entregador de uma única zona sem cruzar a fronteira. Forçar a divisão nesses casos produz rotas artificialmente longas.

2. **Desequilíbrio de carga:** em horários de pico, a demanda se concentra em zonas específicas (bairros comerciais, por exemplo). Uma zona pode ter 40 pedidos enquanto outra tem 5, tornando a divisão ineficiente.

3. **Entregadores móveis:** entregadores se deslocam entre zonas ao longo do dia. Um entregador que acabou de entregar na zona A pode estar bem posicionado para atender um pedido urgente na zona B, mas a divisão rígida impediria essa atribuição.

4. **Ausência de independência real:** ao contrário do Merge Sort, onde as metades do array são verdadeiramente independentes, as zonas da cidade compartilham recursos (entregadores) e restrições (pedidos urgentes com prazo global). A "independência" é uma aproximação, não uma propriedade formal.

**O que acontece nas fronteiras:**

Pedidos fronteiriços ficam em uma zona arbitrária, podendo ser atendidos por entregadores distantes. O custo de recombinação é implícito: rotas subótimas para pedidos que cruzam fronteiras, entregadores ociosos em uma zona enquanto outra está sobrecarregada. Na prática, sistemas reais resolvem isso com zonas sobrepostas (*overlapping zones*) ou com um componente de reatribuição dinâmica para pedidos fronteiriços.

---

## Questão 4 — Comparação das Abordagens (15 pontos)

| Critério | Greedy | Programação Dinâmica | Divisão e Conquista |
|---|---|---|---|
| **Qualidade da solução** | Boa localmente; subótima globalmente — sem garantia de otimalidade | Ótima para o subproblema isolado (roteamento de 1 entregador) | Boa dentro de cada zona; subótima nas fronteiras e para pedidos inter-zona |
| **Complexidade de tempo** | O(n·m + n log n) | O(2^(2k) · k²) por entregador | O((n/z) · (m/z) + roteamento_por_zona) |
| **Complexidade de espaço** | O(n + m) | O(2^(2k) · k) | O(n/z) por zona |
| **Viabilidade em tempo real (2s)** | Sim — executa em milissegundos mesmo para n=100, m=50 | Não para k > 12-15; memória e tempo explodem rapidamente | Sim, se as zonas forem pequenas e bem balanceadas |
| **Escalabilidade com aumento de n** | Alta — crescimento linear ou polinomial baixo | Muito baixa — cresce exponencialmente com k | Média — depende do balanceamento das zonas |
| **Facilidade de adaptação a mudanças** | Alta — novo pedido ou entregador é inserido no próximo ciclo sem reprocessamento total | Baixa — qualquer mudança na instância invalida os estados memoizados e exige recálculo | Média — mudança em uma zona não afeta as demais, mas pedidos fronteiriços exigem reatribuição |

**Análise crítica:**

Para o contexto operacional da FastBite — 80.000 pedidos por dia, decisões a cada 30 segundos, limite estrito de 2 segundos por ciclo — o algoritmo **Greedy** é a escolha mais adequada como solução principal. Sua complexidade polinomial baixa garante resposta em tempo real mesmo sob carga máxima, e sua simplicidade de implementação facilita a manutenção e a adaptação a novas restrições operacionais (novos tipos de veículo, regras de prioridade, mudanças de capacidade).

A **Programação Dinâmica** oferece solução ótima, mas ao custo de um crescimento exponencial inaceitável para qualquer `k` relevante em produção. Pode ser usada de forma complementar em cenários controlados: roteamento off-line de um entregador com poucas paradas, ou pré-computação de rotas em horários de baixa demanda.

A **Divisão e Conquista** geográfica é uma estratégia de escalabilidade horizontal válida, especialmente para cidades grandes com zonas naturalmente bem definidas. Contudo, não resolve o problema de forma ótima e introduz complexidade operacional adicional para tratar fronteiras. Funciona melhor como camada de **pré-processamento** que reduz o espaço de busca antes de aplicar o Greedy dentro de cada zona.

A combinação das três abordagens — D&C para particionamento, Greedy como heurística inicial, PD pontualmente para otimizar rotas pequenas — é o padrão adotado por sistemas de delivery em produção.

---

## Questão 5 — Solução de Engenharia Real (10 pontos)

### a) O que é uma heurística e por que é preferível

Uma **heurística** é um método de resolução de problemas que busca soluções **suficientemente boas em tempo computacionalmente aceitável**, sem garantir a otimalidade. Diferentemente de algoritmos exatos, heurísticas trocam a certeza da solução ótima pela viabilidade prática.

No contexto de algoritmos, heurísticas são especialmente valiosas quando:

- O problema é NP-Completo e a solução ótima é computacionalmente intratável.
- O tempo disponível para a decisão é estritamente limitado.
- A diferença entre a solução ótima e uma solução "quase ótima" tem impacto prático negligenciável.

Para a FastBite, a heurística é preferível à solução ótima por três razões:

1. **Intratabilidade:** o problema é NP-Completo; não existe algoritmo polinomial conhecido para resolvê-lo de forma ótima.

2. **Restrição de tempo:** o sistema precisa de respostas em até 2 segundos. Uma solução que entrega 95% da qualidade ótima em 0,1 segundos é imensamente superior a uma solução ótima que leva 10 minutos.

3. **Impacto operacional marginal:** a diferença de 5-10% entre uma rota heurística e a rota ótima se traduz, na prática, em poucos minutos por entrega — muito menos relevante do que a latência de um sistema lento que deixa pedidos urgentes sem atribuição por 30 segundos.

---

### b) Estrutura de uma solução de engenharia real para a FastBite

Uma arquitetura eficiente para o sistema de otimização da FastBite poderia seguir o pipeline abaixo, executado a cada ciclo de 30 segundos:

**Etapa 1 — Particionamento geográfico (< 10ms):**

Agrupar os pedidos do ciclo em clusters geográficos usando um algoritmo simples como k-means com `k` fixo (por exemplo, k=4 para uma capital com 4 regiões). Isso reduz o espaço de busca de forma dramática: em vez de considerar 50 pedidos e 20 entregadores globalmente, o sistema trabalha com 4 subproblemas de ~12 pedidos e ~5 entregadores cada.

**Etapa 2 — Heurística gulosa como solução inicial (< 100ms):**

Dentro de cada cluster, aplicar o algoritmo nearest-neighbor para gerar uma atribuição inicial. Essa solução pode ser subótima, mas fornece um ponto de partida válido rapidamente. Pedidos urgentes recebem tratamento prioritário nesta fase.

**Etapa 3 — Refinamento local por busca 2-opt (< 1.500ms):**

Aplicar melhorias incrementais à solução greedy por meio de **trocas 2-opt**: para cada par de entregadores (i, j), verificar se trocar um pedido de i para j (ou trocar dois pedidos entre eles) melhora o custo total. Aceitar qualquer troca que reduza o custo e repetir até não haver mais melhorias ou o limite de tempo ser atingido.

Essa etapa transforma uma solução "boa" em uma solução "muito boa" com custo computacional controlado — cada iteração de 2-opt tem custo O(m²) e geralmente converge em poucas iterações.

**Etapa 4 — Interrupção por limite de tempo (deadline: 1.800ms):**

O sistema mantém um temporizador. Ao atingir 1,8 segundos (com folga de 0,2s para transmissão), o refinamento é interrompido e a melhor solução encontrada até o momento é retornada. Isso garante que o sistema **nunca** exceda o limite de 2 segundos, independentemente da carga.

---

### c) Quando vale a pena buscar a solução ótima

A busca pela solução ótima é razoável quando:

1. O **tamanho da instância é pequeno** e o tempo não é crítico.
2. O **custo de uma decisão subótima é alto** (segurança, cirurgia, missões críticas).
3. O problema **será resolvido apenas uma vez** (planejamento estratégico, não operacional).

**Exemplo no contexto de delivery:**

O planejamento de rotas de reposição de embalagens e equipamentos para as bases da FastBite. Uma vez por semana, o sistema precisa definir a rota de um veículo de carga que visitará 8-10 armazéns regionais para entregar suprimentos. Como:

- O problema é resolvido uma vez por semana (não em tempo real);
- O número de paradas é pequeno (k ≤ 10 → Held-Karp executa em milissegundos);
- O custo de combustível e tempo do veículo justifica a busca pela rota mínima;

...nesse caso, calcular a solução exata é razoável e preferível. O mesmo vale para otimização de rotas de entregadores em horários de baixíssima demanda (madrugada), onde há tempo disponível e poucas paradas.

---

## Questão 6 — Reflexão Crítica (5 pontos)

A dicotomia entre "solução ideal" e "solução possível" é um dos dilemas mais fundamentais da engenharia de software em escala. A teoria da complexidade computacional nos dá uma resposta clara: para problemas NP-Completos como o VRP/TSP, não existe algoritmo polinomial conhecido capaz de garantir otimalidade. Portanto, para qualquer sistema com restrições de tempo real, a pergunta correta não é "como encontrar a solução ótima?" mas sim "qual é o nível de qualidade alcançável dentro das restrições operacionais?".

"Bom o suficiente" torna-se a melhor decisão técnica quando o custo marginal de aumentar a qualidade da solução supera o benefício prático obtido. No caso da FastBite, uma rota 5% mais longa que a ótima representa, em média, 1-2 minutos de diferença por entrega — imperceptível para o cliente e absolutamente irrelevante frente ao risco de um sistema que leva 10 segundos para responder, deixando pedidos urgentes sem atribuição.

Essa lógica se estende além dos algoritmos: vale para arquitetura de sistemas (um design simples e robusto supera uma arquitetura "perfeita" que nunca é entregada), para testes (cobertura de 85% com testes reais supera 100% com mocks frágeis) e para decisões de produto. O engenheiro maduro reconhece que **otimizar além do necessário é um desperdício de recurso computacional e humano**. O limiar muda conforme o contexto — sistemas de controle aéreo ou cirurgia assistida por robô demandam soluções muito mais próximas do ótimo — mas o princípio permanece: o valor de uma solução é determinado pelo seu impacto real, não pela sua perfeição teórica.

---

*Professor Alexandre Montanha — Estruturas de Dados e Análise de Algoritmos (0006963) — UniBH 2026/1*
