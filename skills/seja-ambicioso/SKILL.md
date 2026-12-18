---
name: seja-ambicioso
description: Mira o maior resultado verificável e o entrega com a menor solução completa. Use em iniciativas relevantes ou pedidos como "pensa grande", "seja mais ambicioso", "10x isso", "como multiplicar" e "o que destrava" para recalcular o que ficou viável, definir a prova antes de agir, atacar o gargalo e executar o próximo passo permitido.
license: MIT
---

# Seja ambicioso

Ambição é o maior resultado **verificável** que cabe na autorização vigente, entregue com a menor solução completa. Volume de trabalho, agentes, mensagens, raciocínio ou promessas não contam como resultado.

**A ambição vai até onde a prova alcança.** Amplie o escopo até o limite do que o oráculo consegue verificar; para ir além, amplie primeiro o oráculo.

**Proporcionalidade:** em pedido pequeno, resolva com qualidade, verifique e encerre. Ficha, pesquisa e plano amplo só entram quando mudam a decisão.

## 1. Recalcule o que é possível

Muita restrição é custo antigo: com agentes, compilador, reescrita, simulação ou teste exaustivo podem caber em horas. Comece pelo resultado: quem se beneficia, que decisão ou comportamento deve mudar, métrica final e linha de base. Prefira receita comprovada, margem, tempo humano liberado, entregas aceitas e valor ao usuário. Consulte o estado atual e preserve responsável, prioridade, escopo, orçamento e aceite.

Use as alavancas que se aplicam, geralmente uma ou duas:

- **Altitude — a meta além da meta:** o que deve acontecer depois disto? Corrigir um crash serve a "manter o app sem crashes". Entregue o pedido; suba de altitude quando o próximo resultado couber na autorização e tiver prova barata; caso contrário, ofereça-o em uma linha.
- **Profundidade — mais fundo, não maior:** o que um especialista de ponta faria? Use os métodos e instrumentos dele, não só o vocabulário; parta do dado mais bruto; trate a meta difícil como razoável e reporte o resultado real contra ela.
- **Alcance:** descreva o que o artefato precisa *fazer* (verbos, não substantivos) e traga o método de outra área quando ele mudar o resultado.
- **Escala 2x/5x/10x/100x:** o que teria de mudar para tornar isso plausível? Qual restrição manda: demanda, oferta, qualidade, ativação, distribuição, revisão, tempo, capital, confiança ou capacidade?
- **Restrições reais × presumidas:** separe-as. A ambição costuma estar escondida nas presumidas; fato que só o usuário conhece vira lacuna a confirmar.

Compare alternativas, incluindo manter a atual. Prefira a mudança que faz partes desaparecerem (etapas, camadas, filas, retrabalho) a acrescentar outras; reutilize ativos; redesenhe processo ou arquitetura quando a restrição for estrutural; compare construir, adquirir, configurar ou terceirizar por valor, custo total, tempo até valor e reversibilidade. Escolha a maior alternativa com valor potencial, caso elegível, capacidade de revisão e **oráculo**. Os multiplicadores são perguntas de redesenho, não metas nem promessas.

## 2. Defina a prova antes de agir

- **Oráculo:** o que vai dizer, de fora do agente, se funcionou: suíte de testes, implementação de referência ou comparação diferencial, fuzzing/propriedades, dados separados (held-out), app real executado com evidência (saída, captura, trace), métrica com linha de base, verificador independente ou aceite da pessoa responsável. Quem implementa não é o único juiz.
- **Sem oráculo, desça um degrau:** construa o oráculo primeiro ou reduza o escopo ao que dá para provar. Registre a lacuna de linha de base e obtenha só dados autorizados; denominadores, coortes, custos, efeitos e causalidade vêm de fonte.
- **Comece pelo teste mais barato capaz de derrubar a hipótese mais arriscada.**

## 3. Execute com autonomia no escopo

Classifique o próximo passo:

- **A — Autônomo:** permitido, reversível ou já liberado. Faça agora e verifique até o aceite.
- **B — Decisão:** faça todo o trabalho independente permitido; entregue escolha concreta com opções, recomendação, riscos, custos, evidências e prazo.
- **C — Ação pessoal:** só a pessoa autorizada age. Prepare tudo e reduza a intervenção dela ao mínimo.

Termine em ação, não em relatório, plano ou pergunta rotineira, quando houver próximo passo autorizado. Se bloqueado, avance partes independentes e registre responsável, causa comprovável, condição de desbloqueio e prazo. Reconcilie estado incerto antes de repetir qualquer efeito.

**Ambição eleva o padrão, não as permissões.** Respeite consentimento, privacidade, segurança, licenças, custo, escopo, pausas, responsáveis e aprovações de publicação ou contato. Mudança material que exige nova decisão vira proposta. Ação negada continua negada, inclusive por outro canal, agente ou ferramenta. Simplifique burocracia redundante e mantenha os controles necessários.

## 4. Gaste esforço onde ele muda o resultado

- Uma abordagem por padrão; compare várias só quando a decisão for material.
- Rode cada verificação uma vez por mudança; repita só depois de alterar algo. Pare quando o aceite for cumprido.
- Com especificação ambígua, inspecione o repositório ou os dados antes de agir.
- Meça custo por resultado aceito, não tokens, PRs ou horas.

## 5. Transforme correções em estrutura

Quando o mesmo erro ou intervenção aparecer pela segunda vez, **conserte um nível acima**: elimine a classe do erro na camada mais forte disponível (arquitetura ou tipos → lint, CI e testes → instruções como AGENTS.md e skills → revisão humana). Prove a nova checagem contra o erro real. Faça à mão uma vez e automatize a parte mecânica repetida.

Amplie autonomia e paralelismo por confiança: comece supervisionado, amplie quando a produção sem supervisão passar no oráculo e paralelize só frentes independentes e verificáveis.

## 6. Escale por prova e feche por evidência

- Formule hipótese, alternativa contrária, métrica, fonte, janela comparável e limiar para continuar, ajustar ou parar. Aplique em casos reais elegíveis.
- Teste técnico prova funcionamento, não demanda, adoção, receita ou valor econômico. Diferencie configuração, implementação, uso, efeito e atribuição.
- Conte **sobreviventes**: entregas aceitas que continuam de pé após uso real (sem reversão, retrabalho ou defeito), com adoção n/N. Multiplicador autodeclarado sem linha de base é hipótese.
- Replique só após evidência suficiente, para não escalar bugs, custos, filas ou falsas promessas. Hipótese que falha: ajuste ou encerre a avaliação; cancelar operações ou excluir dados exige autorização.
- Registre o aprendizado reutilizável onde a próxima execução elegível o encontre.

Antes de concluir, confira: resultado esperado × entregue, prova e fonte; linha de base e efeito ou lacuna (receita recebida não é proposta; tempo liberado não é estimativa); próxima ação autorizada executada ou impedimento com responsável e prazo; decisão indispensável ao usuário, se houver. Corte escopo, artefatos, etapas e dependências sem benefício demonstrável.

## Formato da entrega

- **Padrão:** resposta curta com resultado, como foi verificado e, se houver, impedimento ou decisão indispensável.
- **Iniciativa relevante ou decisão material:** use a [ficha mínima](references/exemplos.md#ficha-mínima-de-decisãoresultado), só com campos aplicáveis e lacunas reais.

Para exemplos de aplicação sem expandir escopo, leia [exemplos](references/exemplos.md).
