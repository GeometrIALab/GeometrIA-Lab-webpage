---
title: "A hipótese de Riemann, provada em Lean"
description: "Resumo de novembro de 2026 sobre IA e matemática. Uma prova formal da hipótese de Riemann, verificada de forma independente, abriu uma nova fase, em que o desafio passa a ser compreender o que foi provado."
news: "Resumo de novembro de 2026, a hipótese de Riemann provada em Lean."
kind: digest
key: resumo-2026-11
---
{%- capture convite -%}{% include invite-href.html %}{%- endcapture -%}

Em setembro e outubro, a pergunta era como verificar resultados produzidos por modelos em grande escala. Em novembro, essa pergunta foi posta à prova no caso mais simbólico possível. Em 20 de novembro, Levent Alpöge, matemático da Anthropic, divulgou uma prova da **hipótese de Riemann**, obtida trabalhando com o Claude e escrita inteiramente em Lean. Em menos de uma semana, a prova foi conferida por vários verificadores independentes, e a equipe responsável pelo Lean e pela Mathlib certificou publicamente que o enunciado e a prova estão corretos.

No mesmo dia apareceram provas de explosão em tempo finito para as equações de Euler e de Navier–Stokes sem força externa. Dias depois, Anthropic e OpenAI anunciaram, quase ao mesmo tempo, provas de que **VP ≠ VNP**, a versão algébrica de P versus NP. O resultado do mês, portanto, não é apenas uma lista de problemas famosos. É uma mudança de fase. **A questão central deixou de ser se uma afirmação foi provada e passou a ser como transformar provas certificadas por máquina em compreensão matemática humana.**

## Visão geral do mês

| Data | Evento | Situação em 6/12/2026 |
|---|---|---|
| 9 e 10 de novembro | Comitê presidido por David Gross avalia a construção de Yang–Mills da OpenAI | Avaliação favorável à existência, sem tratar da lacuna de massa |
| 12 de novembro | Kevin Buzzard publica quatro critérios para levar a sério uma prova “verificada em Lean” | Referência adotada depois na certificação da prova de Riemann |
| 13 de novembro | Hirst, Platt, Sá Earp e Stein constroem contraexemplos à conjectura de Eells | Preprint com prova assistida por computador, código e certificados públicos |
| 13 de novembro | Lançamento do MathHelm, fórum para discutir os manuscritos da OpenAI | Espaço aberto de discussão |
| 20 de novembro | Alpöge divulga uma prova em Lean da hipótese de Riemann e da hipótese generalizada para funções L de Dirichlet | Verificada formalmente por vários verificadores, ainda sem exposição legível por humanos |
| 20 de novembro | Provas de explosão sem força externa para Euler e Navier–Stokes | Textos e formalizações públicos, sem revisão independente conclusiva |
| 21 de novembro | Lean FRO e Mathlib Initiative certificam enunciado e prova de Riemann | Declaração restrita à correção formal |
| 23 de novembro | Anthropic e OpenAI anunciam provas de VP ≠ VNP | Formalizações em Lean, sem verificação humana independente |
| 24 de novembro | Início do G.R.H. Polymath | Projeto aberto para extrair uma prova compreensível |
| 25 de novembro | Google publica seis artigos produzidos pelo agente Cogentic | Alegações não verificadas, com formalização prometida |
| 4 de dezembro | Clay Mathematics Institute comenta o anúncio sobre Riemann | Sem veredito, acompanha o processo |

## A hipótese de Riemann

### 1. O anúncio

Em 20 de novembro, Alpöge publicou uma [nota curta](https://alpo.ge/remark.pdf) e um arquivo com a prova formal. Na nota, ele afirma acreditar ter descoberto, trabalhando com o Claude, uma prova da hipótese de Riemann, e diz que o método se estende à hipótese de Riemann generalizada. A cronologia que acompanha a nota vai de 6 de outubro a 16 de novembro, e Alpöge atribui ao modelo passos decisivos da reta final.

A escolha de publicação também é nova. Alpöge decidiu apresentar **apenas a prova em Lean**, em vez de um texto informal que, segundo ele, seria ilegível no estado atual. A biblioteca tem cerca de **175 mil arquivos e 17,4 milhões de linhas**, construída sobre a Mathlib. Ele reconhece que o argumento é extremamente longo, que pode conter escolhas estranhas e pouco econômicas e que espera o surgimento de argumentos mais curtos. A cifra de “250 mil páginas” que circulou na imprensa se refere a textos exploratórios que ele produziu com o Claude, e não ao tamanho da prova publicada.

### 2. O que foi verificado

Oito dias antes do anúncio, Kevin Buzzard havia publicado no blog Xena um [guia para interpretar a frase “a prova foi verificada em Lean”](https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/), organizado em quatro perguntas.

1. O enunciado em Lean corresponde ao enunciado informal?
2. O código compila?
3. O código prova exatamente o teorema enunciado?
4. O código explora algum erro do próprio verificador?

A prova de Riemann foi submetida às quatro. O [registro de verificação mantido por Andrew Sutherland](https://math.mit.edu/~drew/grh/), do MIT, lista os resultados. O teorema principal usa a definição `RiemannHypothesis` que já existia na Mathlib, construída a partir da função zeta da própria biblioteca. Os cinco teoremas centrais dependem apenas dos três axiomas padrão do Lean. A biblioteca foi recompilada em uma máquina independente, com resultado idêntico byte a byte, e a exportação foi aceita pelo núcleo do Lean (em cerca de 48 horas), por seu modo mais rigoroso (em cerca de 72 horas) e por verificadores escritos de forma independente, como nanoda, lean4lean, con-leche e con-ron. A ferramenta comparator confirmou que o teorema provado é exatamente o enunciado da Mathlib.

Além da hipótese de Riemann, a prova formal cobre a **hipótese de Riemann generalizada para todas as funções L de Dirichlet**, de qualquer módulo e caráter. Ela não cobre funções zeta de Dedekind, funções L de Hecke nem funções L automorfas gerais.

Em 21 de novembro, o Lean FRO e a Mathlib Initiative publicaram uma [declaração conjunta](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) dizendo ter total confiança na correção da prova e certificando que tanto o enunciado quanto a prova estão corretos. A declaração se limita, de propósito, à correção formal, e termina dizendo esperar que a comunidade matemática ajude a explicar as novas ideias.

### 3. O que ainda não sabemos

Ninguém leu a prova. Terence Tao [escreveu no dia do anúncio](https://terrytao.wordpress.com/2026/11/20/unforced-euler-singularity-unforced-navier-stokes-singularity-and-the-generalized-riemann-hypothesis/) que a digestão vai levar tempo, que uma análise muito inicial sugere o uso de toda a força do programa de Langlands e da geometria aritmética modernos, e que ao menos há um autor humano com quem conversar. Em 24 de novembro, Anurag Sahay, Will Sawin e Lior Silberman lançaram, no blog de Tao, o [G.R.H. Polymath](https://terrytao.wordpress.com/2026/11/24/g-r-h-polymath/), um projeto aberto com quatro objetivos. São eles reunir os esforços espalhados pelo mundo, obter uma prova legível e compreensível de RH e GRH, esclarecer a literatura relacionada e explorar os avanços matemáticos embutidos na prova formal. As discussões acontecem em um [fórum público](https://rh-polymath.zulipchat.com).

O trabalho de simplificação já começou. Em 25 de novembro surgiu uma [versão muito mais curta da prova em Lean](https://math.mit.edu/~drew/shortgrh/), também verificada. É um sinal de que a primeira prova provavelmente está longe de ser a mais econômica, como o próprio Alpöge antecipou.

As reações institucionais refletem essa situação incomum. A Association for Human Mathematics publicou, no próprio dia 20, uma [declaração](https://www.ahmath.org/statements) dizendo que nenhum ser humano pode ainda afirmar compreender o documento, pedindo supervisão democrática das empresas de IA e argumentando que o valor da hipótese de Riemann sempre esteve no papel que ela desempenha como guia da pesquisa. Em 4 de dezembro, o [Clay Mathematics Institute](https://www.claymath.org/news/millennium-prize-problems-update/) chamou o anúncio de um momento de enorme significado histórico, disse que vai acompanhar de perto o esforço para estabelecer uma compreensão humana rigorosa e lembrou que suas regras se apoiam na correção e na ampla aceitação que vem da compreensão. Não houve veredito sobre o prêmio.

**Classificação.** Prova formal completa, com enunciado conferido contra a definição da Mathlib e verificada por vários verificadores independentes. Ainda não há exposição legível por humanos nem revisão por pares, e a compreensão matemática da prova está em andamento.
{: .post-note}

## Euler e Navier–Stokes sem força externa

O anúncio da OpenAI sobre Navier–Stokes, em setembro, dependia de uma força externa suave, permitida pelo enunciado do problema do milênio, mas considerada por muitos especialistas uma versão menos natural do problema. Em 20 de novembro, Tao registrou dois resultados que removem essa força.

- Alpöge, Tristan Buckmaster e Matei Coiculescu escreveram, com uso intenso de IA, uma [prova legível de explosão em tempo finito para as equações de Euler incompressíveis em três dimensões](https://cims.nyu.edu/~tristanb/cc.pdf), sem força externa, também formalizada em Lean. Coiculescu [apresentou o trabalho](https://terrytao.wordpress.com/2026/11/23/finite-time-singularity-formation-for-the-three-dimensional-euler-equations/) no blog de Tao em 23 de novembro.
- Alpöge e Buckmaster publicaram uma [prova de explosão em tempo finito para Navier–Stokes incompressível em três dimensões, sem força externa](https://github.com/tristanbuckmaster/navier-stokes), com um texto de 79 páginas e uma formalização em Lean de cerca de 600 mil linhas.

Tao descreveu o texto de Navier–Stokes como tecnicamente legível, com uma estratégia esperada, que constrói numericamente uma solução aproximada discretamente autossimilar e depois usa teoria de perturbação rigorosa para obter uma solução exata. Ele ressaltou que ainda falta trabalho para chegar a uma prova escrita profissionalmente. O próprio repositório aponta pendências. O certificado numérico citado no artigo ainda não foi publicado, a verificação desse certificado por aritmética intervalar não está formalizada, e uma correção de 20 de novembro não havia sido recompilada quando o repositório foi montado.

**Classificação.** Resultados com texto e formalização públicos, que tratam a versão sem força externa. A parte numérica de Navier–Stokes ainda depende de material a ser liberado, e não há revisão independente conclusiva.
{: .post-note}

## VP ≠ VNP, duas vezes no mesmo dia

Em 23 de novembro, a Anthropic publicou um artigo, creditado ao Claude, que afirma provar que [VP ≠ VNP sobre qualquer corpo](https://github.com/anthropics/formal-math/tree/main/vp-vnp). É a conjectura de Valiant, de 1979, versão algébrica de P versus NP, que pergunta se o permanente pode ser calculado por circuitos aritméticos de tamanho polinomial. O artigo obtém cotas inferiores superpolinomiais para o permanente e, em característica 2, para o polinômio dos ciclos hamiltonianos. A formalização em Lean, com cerca de 73 mil linhas sobre a Mathlib, usa apenas os axiomas padrão e foi aceita pelo núcleo do Lean e por um verificador independente. No mesmo dia, a OpenAI publicou um [texto próprio](https://github.com/openai/math/blob/main/preprints/VP-and-VNP-are-different-November-23-2026/paper.pdf) com a mesma conclusão por outro caminho, também acompanhado de Lean.

Dois cuidados são importantes. A própria página da Anthropic observa que nenhuma máquina verifica se o arquivo de enunciados diz exatamente o que se afirma, e informa que nenhum matemático humano conferiu a prova. Além disso, o resultado **não resolve P versus NP**. Circuitos aritméticos calculam polinômios como objetos formais, e não se conhece nenhuma implicação que leve de VP ≠ VNP a separações entre classes booleanas, como P ≠ NP.

**Classificação.** Duas alegações independentes com formalização em Lean, sem auditoria humana do enunciado formal nem da prova.
{: .post-note}

## Seis artigos do Cogentic

Em 25 de novembro, o Google Research publicou em seu [repositório no GitHub](https://github.com/google-research/google-research/tree/master/cogentic_research_papers) seis artigos produzidos pelo agente de pesquisa Cogentic, baseado no Gemini, segundo os autores sem intervenção humana além do pedido inicial. O mais comentado afirma dar um algoritmo de fatoração de inteiros com tempo L<sub>N</sub>[1/3], probabilístico e sem hipóteses não demonstradas, enquanto a melhor cota rigorosa conhecida era L<sub>N</sub>[1/2]. A constante envolvida torna o resultado irrelevante para a segurança do RSA na prática. Os demais tratam de fatoração determinística, logaritmos discretos em característica pequena, equilíbrios de Nash aproximados, a conjectura do log-posto e a conjectura de reconstrução por arestas para grafos densos. As formalizações em Lean foram anunciadas, mas ainda não publicadas, e não há verificação externa.

## Outras atualizações

**Yang–Mills.** O grupo de especialistas presidido por David Gross, que acompanha a construção de teorias de Yang–Mills anunciada pela OpenAI em outubro, divulgou em novembro uma avaliação [favorável ao resultado de existência](https://www.scientificamerican.com/article/openais-shepherds-affirm-blockbuster-physics-result/), segundo a cobertura da imprensa. A lacuna de massa, que é a parte mais famosa do problema do milênio, não é tratada pela construção, e os próprios avaliadores disseram ainda não compreender a prova por completo.

**Os manuscritos da OpenAI.** Em 13 de novembro foi lançado o [MathHelm](https://terrytao.wordpress.com/2026/11/13/introducing-mathhelm-a-place-to-discuss-ai-generated-papers/), um fórum para discutir os 722 manuscritos divulgados pela OpenAI em outubro. É mais uma peça da infraestrutura comunitária de leitura e verificação que começou a surgir no mês anterior.

## A comunidade em novembro

O debate se intensificou. Em um painel no MIT sobre o futuro da matemática, [noticiado em 20 de novembro](https://news.mit.edu/2026/following-mathocalypse-mathematicians-consider-future-1120), Bryna Kra resumiu o sentimento ao dizer que a matemática mudou mais em dois meses do que em cem anos, e o texto chama de “mathocalypse” a publicação em massa de outubro. O blog coletivo [Proofs and Prompts](https://proofsandprompts.com/) passou de 200 textos em novembro, com contribuições que vão de uma defesa da exposição escrita a críticas à própria formalização e à colaboração com as empresas. No blog de Tao, Frank Calegari abriu o mês com um [texto sobre o descontentamento de muitos matemáticos com o avanço da IA](https://terrytao.wordpress.com/2026/11/01/mathematics-has-changed-lets-act-like-it/).

Duas iniciativas anunciadas no início de dezembro apontam para onde o debate está indo. O [First Proof](https://1stproof.org/fourth-batch.html) abriu sua quarta rodada exclusivamente para sistemas de código aberto, com inscrições até 9 de dezembro e testes em janeiro de 2027, e um prêmio para o melhor sistema de pesos abertos. A SAIR, cujo conselho é presidido por Tao, anunciou uma nova competição, o [Understanding challenge](https://terrytao.wordpress.com/2026/12/04/new-sair-competition-the-understanding-challenge/), com inscrições a partir de 10 de dezembro.

## Na América Latina e no GeometrIA

Em 13 de novembro, pesquisadores do GeometrIA, com Daniel Platt (Imperial College London), publicaram [contraexemplos à conjectura de Eells]({{ '/blog/contraexemplos-conjectura-de-eells/' | relative_url }}) sobre aplicações harmônicas de S³ em S². O percurso é um exemplo do uso de IA que defendemos. Redes neurais sugeriram a simetria certa, o Claude ajudou a escrever o código e a redigir etapas da prova, o Codex foi usado na revisão, e um argumento de ponto fixo com aritmética intervalar fechou a demonstração, com código e certificados públicos ([arXiv:2611.17697](https://arxiv.org/abs/2611.17697)). Em 24 de novembro, Guo, Magliaro, Mari e Savas-Halilaj publicaram uma [construção variacional de um contraexemplo à mesma conjectura](https://arxiv.org/abs/2611.32603), que descrevem como apoiada em um contraexemplo gerado por IA.

A pesquisa “IA e a prática da matemática”, conduzida pelo laboratório com Daniel Fadel e Cristiano Torezzan, foi encerrada em 15 de novembro. Agradecemos a todos que responderam. Os resultados agregados serão divulgados em português e inglês.

## O que mudou em novembro

### 1. A verificação formal ganhou um padrão

Os quatro critérios de Buzzard deixaram de ser uma recomendação e passaram a ser o roteiro seguido pela comunidade do Lean. No caso de Riemann, o problema da correspondência entre enunciado formal e enunciado matemático, que dominou o debate sobre Navier–Stokes em outubro, foi resolvido da forma mais limpa possível, porque o enunciado já estava na Mathlib antes da prova existir. Isso não vale automaticamente para outros resultados, como mostra a própria ressalva da Anthropic sobre VP ≠ VNP.

### 2. A compreensão virou o gargalo

Quando uma prova de 17 milhões de linhas é aceita por máquinas em poucos dias, a pergunta que resta é por que o teorema é verdadeiro. O G.R.H. Polymath, a versão curta da prova e os esforços de leitura de Navier–Stokes e Yang–Mills mostram que entender passou a ser um trabalho coletivo, aberto e de longo prazo.

### 3. Os resultados vêm de poucos lugares

Riemann, Euler, Navier–Stokes e VP ≠ VNP vieram de pessoas e modelos ligados a poucas empresas. Ao mesmo tempo, a quarta rodada do First Proof e os fóruns abertos indicam uma reação na direção de ferramentas e espaços acessíveis a toda a comunidade.

## Para a MathIA AmLat

Algumas ações concretas parecem oportunas agora.

1. **Participar do G.R.H. Polymath.** O fórum é público. Grupos da região com tradição em teoria analítica dos números, formas automorfas e geometria aritmética podem contribuir para extrair e explicar partes da prova.
2. **Formar grupos de leitura em português e espanhol** sobre os ingredientes da prova e sobre os novos resultados de Euler e Navier–Stokes.
3. **Investir em Lean.** Saber ler e auditar uma formalização, e não apenas confiar nela, tornou-se uma habilidade matemática básica.
4. **Montar equipes para competições abertas**, como a quarta rodada do First Proof, que agora exige sistemas de código aberto.

## Conclusão

Novembro de 2026 provavelmente será lembrado como o mês em que a hipótese de Riemann foi provada, mas também como o mês em que ficou claro que uma prova pode estar certificada sem estar compreendida. A verificação por máquina respondeu, com um grau de confiança inédito, à pergunta sobre a verdade do enunciado. A pergunta sobre o significado continua aberta, e é a ela que a comunidade matemática, incluindo a da América Latina, pode e deve se dedicar.

A MathIA AmLat é o nosso canal no Zulip, onde matemáticos latino-americanos discutem e acompanham as novidades sobre IA e matemática. Para participar, [peça um convite]({{ convite | strip }}).
{: .post-note}

## Fontes principais

- Levent Alpöge, [nota sobre a prova da hipótese de Riemann](https://alpo.ge/remark.pdf)
- Andrew Sutherland, [registro da verificação da prova](https://math.mit.edu/~drew/grh/) e [da versão curta](https://math.mit.edu/~drew/shortgrh/)
- Lean FRO e Mathlib Initiative, [declaração conjunta sobre a hipótese de Riemann](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/)
- Kevin Buzzard, [And the proof is checked in Lean](https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/)
- Terence Tao, [Unforced Euler singularity, unforced Navier–Stokes singularity, and the Generalized Riemann Hypothesis](https://terrytao.wordpress.com/2026/11/20/unforced-euler-singularity-unforced-navier-stokes-singularity-and-the-generalized-riemann-hypothesis/)
- Sahay, Sawin e Silberman, [G.R.H. Polymath](https://terrytao.wordpress.com/2026/11/24/g-r-h-polymath/)
- Association for Human Mathematics, [declarações](https://www.ahmath.org/statements)
- Clay Mathematics Institute, [Millennium Prize Problems update](https://www.claymath.org/news/millennium-prize-problems-update/)
- Alpöge, Buckmaster e Coiculescu, [explosão para Euler](https://cims.nyu.edu/~tristanb/cc.pdf), e Alpöge e Buckmaster, [explosão para Navier–Stokes](https://github.com/tristanbuckmaster/navier-stokes)
- Anthropic, [VP ≠ VNP over every field](https://github.com/anthropics/formal-math/tree/main/vp-vnp), e OpenAI, [VP and VNP are different](https://github.com/openai/math/blob/main/preprints/VP-and-VNP-are-different-November-23-2026/paper.pdf)
- Google Research, [artigos do Cogentic](https://github.com/google-research/google-research/tree/master/cogentic_research_papers)
- MIT News, [Following the “mathocalypse,” mathematicians consider the future](https://news.mit.edu/2026/following-mathocalypse-mathematicians-consider-future-1120)
- [MathHelm](https://terrytao.wordpress.com/2026/11/13/introducing-mathhelm-a-place-to-discuss-ai-generated-papers/), [Proofs and Prompts](https://proofsandprompts.com/) e [First Proof, quarta rodada](https://1stproof.org/fourth-batch.html)
- Hirst, Platt, Sá Earp e Stein, [Counterexamples to Eells’ conjecture](https://arxiv.org/abs/2611.17697), e Guo, Magliaro, Mari e Savas-Halilaj, [Equivariant harmonic maps from S³ to S²](https://arxiv.org/abs/2611.32603)
