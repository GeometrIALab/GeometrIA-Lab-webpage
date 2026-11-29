---
title: "Contraexemplos à conjectura de Eells"
description: "Edward Hirst, Henrique N. Sá Earp e Jakob Stein, do GeometrIA, e Daniel Platt, do Imperial College London, constroem novas aplicações harmônicas de S³ em S² e refutam as conjecturas de Eells e de Ding, com uma prova assistida por computador."
news: "Novo artigo do laboratório refuta a conjectura de Eells sobre aplicações harmônicas de S³ em S²."
kind: news
key: eells-contraexemplos
---
{%- assign img = "/assets/img/blog/eells/" -%}

Os pesquisadores do GeometrIA Edward Hirst, Henrique N. Sá Earp e Jakob Stein, com Daniel Platt (Imperial College London), publicaram o artigo [“Numerical verification for harmonic maps: Counterexamples to Eells’ conjecture”](https://arxiv.org/abs/2611.17697), arXiv:2611.17697. O trabalho constrói aplicações harmônicas da esfera de dimensão 3 na esfera de dimensão 2 de um tipo que, até onde os autores sabem, não aparecia na literatura, nem com demonstração nem em experimentos numéricos. Com isso, refuta uma conjectura de James Eells e outra, mais fraca, atribuída a Ding.

<figure>
  <img src="{{ img | append: 'hopf-q2-fibre-torus.webp' | relative_url }}" alt="Animação de uma curva fechada no espaço, a fibra de um ponto da esfera, que se move junto com o ponto. Em seguida, várias fibras lado a lado formam um toro." width="800" height="450" loading="lazy">
  <figcaption>Fibras da aplicação u<sub>2</sub>, de invariante de Hopf 2, projetadas no espaço tridimensional. Primeiro, um único ponto da esfera S² (à direita) e a curva fechada de S³ que é levada nele. Depois, pontos ao longo de um círculo de latitude, cujas fibras formam um toro.</figcaption>
</figure>

## Aplicações harmônicas e a fibração de Hopf

Uma aplicação entre dois espaços é harmônica quando é um ponto crítico da energia de Dirichlet, que mede o quanto ela estica e deforma o domínio. As aplicações harmônicas generalizam as geodésicas e as funções harmônicas e são um tema central da análise geométrica desde o trabalho de Eells e Sampson, nos anos 1960.

Entre as esferas S³ e S², encontrá-las é difícil. Toda aplicação harmônica não constante de S³ em S² é instável, isto é, um ponto de sela da energia e não um mínimo, e por isso não pode ser obtida simplesmente minimizando a energia.

O exemplo clássico é a fibração de Hopf. Ela leva S³ em S² de modo que a pré-imagem de cada ponto de S², a sua fibra, é um círculo, e duas fibras quaisquer ficam enlaçadas uma vez, como dois elos de uma corrente. Compondo a fibração de Hopf com uma isometria de S³ e com uma aplicação conforme de S² em S², obtêm-se outras aplicações harmônicas. A conjectura de Eells afirma que não existem outras. Ela seguia em aberto e recebia atenção recente. Em 2025, por exemplo, Georgakopoulos, Magliaro, Mari e Savas-Halilaj provaram que ela vale sob condições adicionais sobre a hessiana e os valores singulares da aplicação ([arXiv:2511.16522](https://arxiv.org/abs/2511.16522)).

## O invariante de Hopf e a conjectura de Ding

Toda aplicação de S³ em S² tem um invariante de Hopf, um número inteiro que não muda quando a aplicação é deformada continuamente. Geometricamente, ele conta quantas vezes as fibras de dois pontos distintos se enlaçam. Para a fibração de Hopf ele vale 1. Para as aplicações harmônicas previstas por Eells, é sempre um quadrado perfeito, o quadrado do grau da aplicação conforme.

Daí vem a conjectura de Ding, que é consequência da de Eells. Ela afirma que uma classe de homotopia de aplicações de S³ em S² contém uma aplicação harmônica se, e somente se, o seu invariante de Hopf é um quadrado perfeito.

## O resultado

O teorema principal do artigo garante a existência de aplicações harmônicas de S³ em S² com invariantes de Hopf 2, 3, 4, 5 e 6. Nenhuma delas é do tipo previsto por Eells. As energias, divididas por 8π² e arredondadas, são as seguintes.

| Invariante de Hopf | Energia ÷ 8π² |
|---|---|
| 2 | 1,587 |
| 3 | 1,971 |
| 4 | 2,251 |
| 5 | 2,472 |
| 6 | 2,652 |

Como 2, 3, 5 e 6 não são quadrados perfeitos, as aplicações com esses invariantes já refutam a conjectura de Ding e, portanto, a de Eells. O caso 4 também é novo. Uma aplicação do tipo previsto por Eells tem energia igual a 8π² vezes a raiz quadrada do seu invariante de Hopf, o que daria 2 para o invariante 4, e não 2,251.

O método dá ainda informações finas sobre as soluções. As energias ficam determinadas com muitas casas decimais. Para o invariante 2, por exemplo, a energia está entre 125,2744885848 e 125,2744885858. Para essa mesma aplicação, os autores mostram que o índice de Morse é pelo menos 9, ou seja, há ao menos nove direções independentes em que a energia diminui.

## Da rede neural à demonstração

O trabalho começou com redes neurais informadas pela física, na linha do trabalho anterior do laboratório sobre [energia de Willmore e fluxos neurais](https://arxiv.org/abs/2604.04321). Para manter o invariante de Hopf fixo durante o treino, a rede modelava uma deformação que partia de uma aplicação conhecida em cada classe e era treinada para minimizar a energia na outra ponta. O treino produziu muitos candidatos promissores em várias classes, e o estudo dessas aproximações revelou uma simetria comum, uma ação do grupo O(2) × Z<sub>2</sub> em S³ e em S² que depende do invariante q.

Com essa simetria, o problema fica mais tratável. Os autores reescrevem a equação das aplicações harmônicas como uma equação polinomial e procuram a solução como uma combinação de harmônicos esféricos de S³ com a simetria escolhida, de grau 40 para q = 2 até grau 184 para q = 6. Um método de Newton amortecido, em precisão dupla, produz aproximações com resíduo da ordem de 10⁻⁸ a 10⁻¹¹.

Uma boa aproximação, porém, ainda não é uma demonstração. O passo decisivo é um argumento de ponto fixo, consequência do teorema do ponto fixo de Banach, que garante a existência de uma aplicação harmônica genuína, com a mesma simetria, a uma distância explícita de cada aproximação. Todas as constantes da prova são calculadas com aritmética intervalar e quadratura exata, de modo que os erros de arredondamento ficam sob controle. O invariante de Hopf de cada solução é obtido comparando-a, por uma homotopia explícita, com uma aplicação de referência de invariante conhecido.

O artigo descreve com transparência o uso de ferramentas de IA. Depois da fase com redes neurais, o Claude (Anthropic) ajudou a construir a função candidata, a escrever o código numérico e a redigir etapas centrais da prova assistida por computador, e o Codex (OpenAI) foi usado para avaliar e revisar o que foi produzido. Tudo foi revisado de novo e redigido pelos autores, que mantêm total responsabilidade pelo conteúdo matemático e pelos resultados computacionais. O código e os certificados da prova estão disponíveis no [GitHub](https://github.com/edhirst/eells_counterexamples).

Esse percurso resume bem a [forma de trabalho do GeometrIA]({{ site.data.routes.approach.pt | relative_url }}). Redes neurais exploram o problema e sugerem estrutura, métodos numéricos clássicos aproximam a solução e uma demonstração rigorosa fecha o argumento.

## O que as animações mostram

Cada ponto de S² tem como pré-imagem por u<sub>q</sub> uma curva fechada em S³, a sua fibra. As animações mostram essas fibras projetadas estereograficamente no espaço tridimensional, e a esfera menor, no canto, indica os pontos de S² cujas fibras estão desenhadas.

Nas animações abaixo, os pontos percorrem um meridiano de S², de um polo ao outro. Suas fibras formam uma faixa entre as fibras dos dois polos, e essa faixa dá q voltas. Duas fibras quaisquer se enlaçam q vezes, e é assim que o invariante de Hopf aparece na figura.

<figure>
  <div class="post-gallery">
    <figure class="wide">
      <img src="{{ img | append: 'hopf-q2-meridian.webp' | relative_url }}" alt="Fibras sobre um meridiano para a aplicação de invariante de Hopf 2." width="720" height="406" loading="lazy">
      <figcaption>q = 2</figcaption>
    </figure>
    <figure>
      <img src="{{ img | append: 'hopf-q3-meridian.webp' | relative_url }}" alt="Fibras sobre um meridiano para a aplicação de invariante de Hopf 3." width="560" height="316" loading="lazy">
      <figcaption>q = 3</figcaption>
    </figure>
    <figure>
      <img src="{{ img | append: 'hopf-q4-meridian.webp' | relative_url }}" alt="Fibras sobre um meridiano para a aplicação de invariante de Hopf 4." width="560" height="316" loading="lazy">
      <figcaption>q = 4</figcaption>
    </figure>
    <figure>
      <img src="{{ img | append: 'hopf-q5-meridian.webp' | relative_url }}" alt="Fibras sobre um meridiano para a aplicação de invariante de Hopf 5." width="560" height="316" loading="lazy">
      <figcaption>q = 5</figcaption>
    </figure>
    <figure>
      <img src="{{ img | append: 'hopf-q6-meridian.webp' | relative_url }}" alt="Fibras sobre um meridiano para a aplicação de invariante de Hopf 6." width="560" height="316" loading="lazy">
      <figcaption>q = 6</figcaption>
    </figure>
  </div>
  <figcaption>Fibras sobre os pontos de um meridiano de S², para as aplicações u<sub>q</sub> de invariante de Hopf q = 2, …, 6.</figcaption>
</figure>

O artigo completo está em [arXiv:2611.17697](https://arxiv.org/abs/2611.17697).
