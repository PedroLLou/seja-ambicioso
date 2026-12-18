# Fundamentos

De onde vêm as regras da skill. Este arquivo é para mantenedores e não é instalado com a skill. Pesquisa feita em 18/12/2026. Afirmações de terceiros estão como foram publicadas e não foram auditadas.

## Lauren Tan (@poteto): a verificação é o gargalo

Lauren Tan é engenheira do Grok Bot. Em 21/09/2026 publicou "here's how i shipped 2,500 PRs last month to production". O número é autodeclarado: a palestra fala em cerca de 2.000 PRs, e ela mesma diz que eles "não são 2.500 funcionalidades". Em 08/10/2026 escreveu: "you should be more ambitious / way more ambitious".

- "The bottleneck with agents is verification." Se o agente não consegue verificar o próprio trabalho, a pessoa continua sendo o sistema de verificação. → §2 (oráculo).
- Confiança vem antes do paralelismo. Ela começou com 1 a 5 agentes supervisionados e criou *verification skills*, em que o agente abre o app, gera traces e prova o que fez. Só depois liberou merge autônomo. → §5 (autonomia por confiança).
- Escada de correção: arquitetura → análise estática e CI → instruções (AGENTS.md, skills) → revisão humana, que é a que pior escala. "every time you intervene and correct your agent, you should think about how to eliminate it entirely." → §5 (conserte um nível acima).
- No pstack, um verificador separado decide, não quem implementou. Do README: "Throughput without quality is not a goal i aspire to"; "if you want to go fast, go deep first."
- Ressalvas publicadas: o método depende de um repositório já travado por testes e lint ("automação em repo sem trava amplifica PRs ruins"). Consome muitos tokens. A própria autora não sabe se funciona em domínios onde o erro é irreversível.

Fontes: [Mai Yang](https://maiyang.me/post/2026-10-27-lauren-tan-from-excel-macros-to-agents/) · [redreamality](https://redreamality.com/blog/lauren-tan-poteto-trust-before-parallel/) · [selfaligned](https://www.selfaligned.me/newsletter/how-poteto-ships-2500-prs/) · [tenten (pstack)](https://developer.tenten.co/pstack-verification-agent-merge) · [folkfox (críticas)](https://folkfox.com/pstack-2500-ai-agent-prs-verification/) · [Latent Space](https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/deep_dive_on_grok_bot_1_0_lauren_tan_matt_palmer_spacexsi)

## Felix Rieseberg: altitude, profundidade e alcance

O ensaio "How to be more ambitious: a tutorial for humans with models" é de 13/10/2026.

- **Altitude:** considerar o resultado, não a tarefa ("what do you want to happen next?"). O exemplo é sair de corrigir crashes para manter o app sem crashes. → §1.
- **Profundidade:** "a deeper version of this task, not a bigger one". Use os métodos do especialista, não o vocabulário dele, e parta do dado bruto. "Pick unreasonable goals and tell the model that they're very reasonable." "Do *not* ask the model to judge itself." → §1 e §2 (juiz externo).
- **Alcance:** troque substantivos por verbos, monte uma equipe de áreas diferentes e faça o que o especialista faz em vez de encená-lo. → §1.
- Críticas no [HN](https://news.ycombinator.com/item?id=50100345): falta evidência de que prompts "ambiciosos" funcionam. Um comentário diz que "quanto mais ambicioso, mais o Claude inventa coisas para os testes passarem". Outro avisa que delegar decisões sem olhar os dados convida a erros constrangedores. → §2 (sem oráculo, desça um degrau) e §6.

Fontes: [ensaio](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/) · [robonuggets/be-ambitious](https://github.com/robonuggets/be-ambitious), skill derivada que diz "Ambition raises the standard, not the permissions".

## Dan Luu e Yossi Kreinin: o custo mudou, a verificação não

- Luu, em "We should be more ambitious with the software we build", diz que muitos ainda usam um modelo de custo anterior aos agentes. Projetos que pareciam levar um ano ficaram "works for me" em poucas horas. Ele confia no pgrust porque o projeto é testado pesadamente com comparação diferencial, fuzzing e provas formais. → §1 (recalcule o que é possível).
- Luu: "the gap between what the model can verify effectively … and what the model can implement has been increasing." → princípio "a ambição vai até onde a prova alcança".
- Kreinin rebate que a maioria das pessoas deveria ser *menos* ambiciosa, porque muitos problemas não têm critério claro de aprovação ou reprovação. Grandes caixas-pretas são difíceis de manter, e otimizações por IA tendem a se sobreajustar ao caso testado. → §2 (sem oráculo, desça um degrau) e o exemplo de desempenho.

Fontes: [danluu.com/ambitious](https://danluu.com/ambitious/) · [Jason Crawford, "As we may vibe"](https://blog.rootsofprogress.org/as-we-may-vibe)

## Custo: pedir ambição pode gerar desperdício

Weinberger e Hozez, [*Prompt-Induced Waste in Coding Agents*](https://arxiv.org/abs/2608.01347) (2026):

- Pedir "várias abordagens e implementar a melhor" multiplicou o raciocínio por 2,4 a 7,4 com sucesso comparável.
- Linguagem de certeza levou o agente a repetir suítes já verdes.
- Linguagem que expande escopo foi a única família de prompts que alargou os diffs de forma consistente.
- Sob especificação ambígua, inspecionar o repositório antes reduziu falhas.
- A métrica proposta é custo por tarefa bem-sucedida.

→ §4 (gaste esforço onde ele muda o resultado).

## Outras skills de ambição consultadas

- [10x (agentik-os)](https://www.skillsdirectory.com/skills/agentik-os-10x): separa restrições reais e presumidas e propõe o "teste mais barato que pode derrubar a hipótese". Ambas as ideias foram adotadas. O ritual fixo em todo pedido e a meta numérica fixa não foram.
- [code-ambition](https://www.skills.sh/aaronvanston/agent-skills/code-ambition): prefere apagar complexidade a rearranjá-la. Adotado como "prefira a mudança que faz partes desaparecerem". O refactor por padrão não foi adotado.
- [AGI Hunt](https://agihunt.info/en/p/1a26d669e8fbb31d76c28d9b77c): um agente recebeu "Be more ambitious" e relatou reduções de 10x a 100x. É um caso autodeclarado, sem linha de base, e motivou a regra sobre multiplicadores autodeclarados (§6, caso E12).
