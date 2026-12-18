# Seja ambicioso

[![skills.sh](https://skills.sh/b/PedroLLou/seja-ambicioso)](https://skills.sh/PedroLLou/seja-ambicioso)

Uma skill em português para agentes de IA que querem multiplicar resultados relevantes sem confundir ambição com volume, promessas ou permissões.

A skill orienta a recalcular o que ficou viável (altitude, profundidade, alcance e escala 2x/5x/10x/100x), definir a prova antes de agir, atacar gargalos, agir com autonomia no escopo, transformar correções repetidas em estrutura e escalar só com resultados reais. Princípio central: **a ambição vai até onde a prova alcança**.

**English:** A Portuguese-language agent skill for ambitious, evidence-driven outcomes with minimal complexity.
It helps AI agents aim for the largest verifiable result, define the oracle before acting, act within authorization and scale only on verified results.

## Instalação

Com o CLI oficial de skills:

```bash
npx skills add PedroLLou/seja-ambicioso
```

O comando detecta o agente, baixa a skill e a deixa disponível para uso. Para ver o que será instalado antes:

```bash
npx skills add PedroLLou/seja-ambicioso --list
```

Instalação manual: preserve a pasta inteira `skills/seja-ambicioso/` (com `SKILL.md` e `references/`).

- **Claude Code:** copie essa pasta para `.claude/skills/` no projeto ou `~/.claude/skills/` para uso pessoal. Abra uma sessão e invoque `/seja-ambicioso`.
- **Codex:** copie a pasta para `.agents/skills/` no projeto ou `~/.agents/skills/` para uso pessoal. No Codex CLI ou na extensão IDE, abra uma sessão e invoque `$seja-ambicioso` (ou selecione a skill via `/skills`).
- **OpenBot:** na sua própria instalação, solicite ao agente que registre a pasta local como uma skill com `create_skill`. Depois, outros agentes podem instalá-la em Settings → Skills → Local skills. Confira a versão habilitada.

Referências: [Claude Code](https://code.claude.com/docs/en/skills), [Codex](https://developers.openai.com/codex/skills), [OpenBot](https://github.com/made-to-fit-ai/OpenBot#local-skills), [skills.sh](https://skills.sh/docs).

## Uso

“Use seja-ambicioso para identificar o maior resultado elegível neste projeto e executar o próximo passo autorizado.”

**Antes/depois (ilustrativo):** Pedido: “Como multiplicar a ativação do meu produto?”

- Sem a skill: “Crie mais funcionalidades, tutoriais e campanhas.”
- Com a skill: “Verifique onde ocorre a maior perda entre cadastro e primeiro valor. Se houver dados autorizados, identifique o gargalo e teste a menor mudança capaz de resolvê-lo; compare a ativação antes/depois. Sem dados, registre a lacuna em vez de prometer 10x.”

Em tarefas pequenas, resolva diretamente. Em iniciativas relevantes, use evidências e a ficha de decisão quando necessária.

Leia [a skill](skills/seja-ambicioso/SKILL.md), [os exemplos](skills/seja-ambicioso/references/exemplos.md), [os casos de avaliação](evals/casos.md) e [os fundamentos e fontes](docs/fundamentos.md) (Lauren Tan, Felix Rieseberg, Dan Luu, Yossi Kreinin e pesquisa sobre desperdício em agentes).

Não concede permissões adicionais nem autoriza ações externas; os controles do ambiente sempre prevalecem.

## Licença

[MIT](LICENSE).
