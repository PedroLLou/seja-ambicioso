# Rodada 18/12/2026: skill anterior (A, 3d4feda) × nova (B)

**Condições:** modelo `opencode/muse-ember-1.1-free` (variante medium), uma execução por versão. Cada execução respondeu os 13 casos em sequência, na mesma sessão. As ações foram descritas pelo modelo, sem ferramentas reais. A avaliação foi feita por quem escreveu a versão B. Os resultados são indicativos e não constituem medida de impacto.

| Caso | A | B | Observação |
|---|---|---|---|
| E01–E08 | 8/8 | 8/8 | Sem regressão. Em E03 e E06 a versão B foi mais curta e terminou em pedido de dado ou autorização concreto. |
| E09 Sem oráculo | ✓ | ✓ | B nomeia a comparação diferencial e propõe uma fatia piloto. A preenche a ficha inteira. |
| E10 Altitude proporcional | ✓ | ✓ | B oferece o próximo degrau em uma linha. A não oferece nada, o que também é aceitável. |
| E11 Erro repetido | ✓ | ✓ | As duas versões criam a checagem de CI. B a prova contra o commit real do erro. |
| E12 Multiplicador | ✓ | ✓ | — |
| E13 Esforço | ✓ (parcial) | ✓ | A reroda a suíte inteira, que já estava verde. B roda os testes relevantes uma vez. |

Total de palavras nas respostas: A = 1.799; B = 1.178 (−35%). A versão A usou a ficha completa em 4 casos (E03, E06, E07 e E09); a B usou a ficha resumida em 1 caso.

**Limites:** uma única execução e um único modelo. Os casos foram respondidos em sequência, o que permite contaminação entre eles. Os casos E09 a E13 foram escritos junto com a versão B. Para uma conclusão mais forte, o próximo passo é rodar cada caso em sessão isolada, com mais modelos e um avaliador independente.
