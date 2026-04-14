# EDAA — Aula 07: Estudo de Caso A1

**Aluno:** Sérgio Pinton Pavanelli  
**RA:** 123220202  
**Unidade Curricular:** Estruturas de Dados e Análise de Algoritmos (0006963)  
**UniBH — 2026/1**  

---

## Sobre este repositório

Resolução do **Estudo de Caso A1 — O Problema da Entrega Inteligente**, atividade avaliativa preparatória para a A1 da disciplina de **Estruturas de Dados e Análise de Algoritmos**.

A atividade é inteiramente teórica (análise e raciocínio, sem implementação de código) e aborda a otimização logística da plataforma fictícia FastBite sob a perspectiva da teoria da complexidade computacional.

| Questão | Tema | Peso |
|---------|------|------|
| 1 | Classificação do problema (P / NP / NP-Completo) | 20% |
| 2 | Abordagem Gulosa (Greedy) | 25% |
| 3 | Programação Dinâmica e Divisão e Conquista | 25% |
| 4 | Tabela comparativa das abordagens | 15% |
| 5 | Solução de engenharia real e heurísticas | 10% |
| 6 | Reflexão crítica | 5% |

## Arquivos

| Arquivo | Descrição |
|---------|-----------|
| `resolucao_a1.md` | Respostas completas às 6 questões do estudo de caso |
| `exercicioestudodecasonp_20260413173117.pdf` | Enunciado original fornecido pelo professor |

## Tópicos abordados

- Classes de complexidade: P, NP e NP-Completo — definição formal e classificação de problemas reais
- Problema do Caixeiro Viajante (TSP) e Problema de Roteamento de Veículos (VRP)
- Redução polinomial entre problemas como prova de NP-Completude
- Inviabilidade da força bruta e análise combinatória (fatoriais, permutações)
- Algoritmos gulosos (Greedy): funcionamento, propriedade de escolha local e limitações
- Programação Dinâmica com bitmask (Held-Karp): subestrutura ótima, sobreposição de subproblemas e custo de memória
- Divisão e Conquista aplicada a particionamento geográfico: independência de subproblemas e problema das fronteiras
- Heurísticas, busca local (2-opt) e pipeline de engenharia para decisões em tempo real
- Trade-off entre qualidade de solução e custo computacional em sistemas de larga escala
