# Exemplos de aplicação

Exemplos ilustrativos, não casos comprovados nem metas universais.

| Contexto | Ambição superficial | Redesenho útil | Oráculo e limite |
|---|---|---|---|
| Produto | Mais funcionalidades | Atacar a maior perda entre cadastro e primeiro valor; testar uma mudança de baixo risco | Ativação em coorte madura, retorno; QA e aprovação de produto |
| Conteúdo | Dez vezes mais posts | Identificar formatos com maior utilidade e retenção, reaproveitar uma base original com ganchos chamativos verdadeiros | Resultados por impressão/alcance comparável, conversão atribuível; manter aprovação e cadência |
| Comercial | Dez vezes mais contatos | Melhorar qualificação, oferta e próximo passo a partir de objeções reais | Reuniões qualificadas, conversão e receita comprovada; consentimento, supressão e regras da campanha |
| Engenharia | Mais PRs e commits | Diminuir gargalo de integração, revisar em paralelo quando independente e reutilizar evidência válida | PRs sobreviventes (sem reversão), defeitos, tempo de entrega e aceite independente; nenhuma supressão de QA |
| Desempenho | "Otimize tudo" | Meta difícil tratada como razoável (ex.: 5 s → 200 ms), medida com o instrumento do especialista (profiler, trace) | Benchmark em carga real e separada da usada no ajuste; código sobreajustado ao teste não conta |
| Operações | Mais alertas | Detector confiável, julgamento e recuperação; tratar exceções e causa da falha | Cobertura e tempo de recuperação; validar equivalência, deduplicação e rollback antes de retirar mecanismo de contingência |
| Mercado | Mais relatórios | Encontrar trabalho manual recorrente e hipótese falsificável de valor; compare alternativas | Sinais primários, contraprova, uso em decisão; hipótese não é demanda comprovada |
| Gestão de agentes | Criar mais bots | Mapear lacuna real, comparar ampliar responsabilidade, especializar, melhorar fluxo, manter ou encerrar | Trabalho elegível, uso n/N e efeito observado; mudança de agentes exige autorização |
| Finanças | Mais dashboards | Conciliar receita, margem e obrigações, identificar uma decisão que muda caixa | Valores conferidos, cenários separados do realizado; nenhum gasto ou transferência não autorizado |
| Aprendizagem | Mais materiais | Escolher projeto real, prática deliberada e feedback em dificuldade relevante | Entrega, competência demonstrada, erros corrigidos; respeitar autoria e regras |

## Altitude em degraus

Pedido: "Resuma os números do trimestre."

1. **Entender:** o que mudou, por quê, com os dados brutos citados.
2. **Decidir:** as três decisões mais urgentes, com argumentos a favor e contra e os dados consultados.
3. **Substituir o ritual:** propor um processo que detectaria as mudanças antes, provado contra o histórico, rodando em paralelo ao atual por um ciclo.

Entregue o degrau pedido. Suba quando o seguinte couber na autorização e tiver oráculo; caso contrário, ofereça-o em uma linha.

## Conserte um nível acima

O agente esqueceu de atualizar a migração pela segunda vez. Em vez de mais um lembrete no prompt: um teste de CI que falha quando o schema muda sem migração, provado contra o commit que causou o erro. Lembrete em AGENTS.md só se nenhuma camada mais forte resolver.

## Ficha mínima de decisão/resultado

- Objetivo, beneficiário e meta além da meta:
- Linha de base / fonte / janela:
- Restrições reais × presumidas:
- Gargalo e alternativa 2x/5x/10x/100x:
- Maior hipótese elegível e alternativa descartada:
- Oráculo e teste mais barato que pode derrubá-la:
- Próximo passo A/B/C e autorização vigente:
- Critério de aceite/métrica/limiar, responsável, prazo:
- Resultado verificado, sobreviventes n/N, custo por resultado, efeito ou lacuna:
- Aprendizado, estrutura criada e condição de escala/retomada:
