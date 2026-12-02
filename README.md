# Qualidade em Jogo

Jogo educativo de decisões sobre **qualidade e melhoria de processos de software**, baseado no **MR-MPS-SW** (MPS.BR). Você é o gerente de um projeto de software e, a cada sprint, precisa decidir entre **seguir o processo** ou **pegar um atalho**. Os atalhos ganham tempo ou dinheiro agora, mas derrubam a qualidade e voltam como retrabalho.

**Jogar online:** https://eballotari.github.io/Quality_Reigns_Game/

> Trabalho da disciplina de Qualidade de Software (UniFil). Jogo original, desenvolvido pelo grupo, com a mecânica de decisões e consequências inspirada em jogos como Reigns.

## Resumo

| | |
|---|---|
| **Jogadores** | 1 (single player) |
| **Duração** | 5 a 10 minutos |
| **Formato** | Digital, no navegador (HTML, CSS e JavaScript puro, arquivo único) |
| **Situações** | 32 situações no baralho, 10 por partida, com variações a cada jogada |
| **Objetivo** | Entregar o projeto em 10 sprints mantendo os 4 indicadores em equilíbrio |

## História

A **FarmaBem**, rede de farmácias, contratou o seu time para entregar um app de pedidos em 10 sprints. A cada sprint, alguém do time ou do cliente traz uma situação:

- **Dona Marta**, cliente
- **Diego**, diretor
- **Ana**, desenvolvedora sênior
- **Beto**, desenvolvedor novo no time
- **Carla**, analista de qualidade

As decisões de um sprint mudam as situações dos seguintes. Por exemplo, ignorar a sobrecarga da Ana pode levar à demissão dela, pular a revisão pode causar um bug na homologação, e aceitar uma mudança sem avaliar pode levar ao “não era isso que eu pedi”. A cena de cada sprint é sorteada entre 2 e 5 situações, então as partidas não se repetem.

## Como jogar

1. Em cada sprint, leia a situação e escolha uma das duas opções.
2. Abaixo de cada opção aparecem os 4 indicadores: **+ verde** quando ganha, **− vermelho** quando perde. Quanto maior o símbolo, maior o impacto.
3. Depois da escolha, o jogo mostra o resultado, se foi prática, atalho ou uma decisão sem resposta certa, e a base no guia do MPS.
4. Nos sprints 3, 6 e 9 há uma **retrospectiva**: escolha uma prática para institucionalizar (melhoria contínua).
5. No fim, um **diagnóstico** mostra o que aconteceu, a causa dos problemas e o que fazer diferente.

## Indicadores

Todos começam em **50** (de 0 a 100).

| Indicador | Representa |
|---|---|
| **Qualidade** | Resultado das práticas de processo (requisitos, verificação e validação, avaliação objetiva, medição) |
| **Prazo** | Folga no cronograma |
| **Orçamento** | Recursos financeiros disponíveis |
| **Equipe** | Moral e capacidade de trabalho |

## Regras principais

- **Derrota imediata:** se qualquer indicador chegar a 0, o projeto acaba.
- **Vitória:** terminar o sprint 10 com os 4 indicadores em pelo menos 50 **e** Qualidade em pelo menos 60.
- **Atalhos:** ganham Prazo ou Orçamento agora, mas as perdas são mais pesadas e a maioria gera **retrabalho**.
- **Decisões sem resposta certa:** algumas situações são dilemas, como cortar escopo ou pedir mais prazo e verba, aceitar hora extra, contratar uma freelancer ou escolher qual fluxo testar. As duas opções têm vantagem e preço, e o jogador precisa pesar o que mais importa naquele momento.
- **Retrabalho:** dois sprints depois, cada atalho cobra de volta (Qualidade −15, Prazo −15, Orçamento −10).
- **Processo em dia:** se não houver retrabalho pendente no fim do sprint, o Prazo ganha +5.
- **Finais:** projeto de excelência, entregue com ressalvas ou fracasso (com uma cena de encerramento para cada indicador que zera).

### Práticas das retrospectivas

| Prática | Efeito no jogo |
|---|---|
| Plano e acompanhamento (GPR) | Reduz em 5 a maior perda entre Prazo e Orçamento em cada carta |
| Gerência de requisitos (REQ) | Cartas de requisitos nunca reduzem a Qualidade |
| Avaliação objetiva (CP-F, GPC 3) | A cada sprint, 1 retrabalho pendente é detectado e cancelado |
| Medição (MED) | Mostra o valor exato de cada efeito |
| Capacitação e gestão de pessoas (CAP / GPE) | Reduz em 5 as perdas de Equipe |

## Conceitos da disciplina aplicados

O jogo usa o **MR-MPS-SW** (Guia Geral MPS de Software:2024) junto com **GPR**, **REQ**, **ISO/IEC/IEEE 12207** e **MR-MPS-RH**. Os conceitos funcionam como regras do jogo, e cada carta mostra o resultado esperado do guia em que se baseia.

| Conceito | Como aparece no jogo |
|---|---|
| **Gerência de Projetos (GPR)** | Estimativas, riscos, acompanhamento do planejado e ações corretivas, ligados a Prazo e Orçamento |
| **Engenharia de Requisitos (REQ)** | Entendimento dos requisitos, mudanças avaliadas e registradas, rastreabilidade, ligados a Qualidade |
| **Verificação e Validação (VV)** | Revisão por pares, registro e tratamento de defeitos, aceite do cliente, escolha do que testar |
| **Avaliação objetiva (capacidade CP-F)** | Checklist do processo, tratamento de não conformidades |
| **Gerência de Configuração (GCO)** | Controle de versões e baselines quando o time sobrescreve o trabalho um do outro |
| **Medição (MED)** | Decisões baseadas em medidas simples |
| **Gestão de pessoas (MR-MPS-RH e CAP)** | Integração de quem entra, conflitos, capacitação, reconhecimento, dependência de pessoas, ligados a Equipe |
| **Ciclo de vida (ISO/IEC/IEEE 12207)** | Seguir as atividades do ciclo de vida em vez de codificar direto |
| **Melhoria contínua** | Retrospectivas nos sprints 3, 6 e 9 |

O guia do MPS descreve propósitos e resultados esperados, e não prescreve atividades. As cartas são uma interpretação desses resultados na forma de decisões.

## Como rodar localmente

Não precisa instalar nada.

1. Baixe o arquivo `index.html`.
2. Dê dois cliques nele para abrir no navegador.

Para editar, abra o `index.html` no VS Code. As cartas ficam na constante `K`, os personagens em `CH`, o roteiro dos sprints em `BT` e as práticas em `PR`.

## Estrutura

```
index.html   # jogo completo (HTML, CSS e JavaScript)
README.md    # este arquivo
```

## Referências

- SOFTEX. *Guia Geral MPS de Software:2024*. MR-MPS-SW.
- SOFTEX. *Guia Geral MPS de Gestão de Pessoas:2016*. MR-MPS-RH.
- ISO/IEC/IEEE 12207:2017. *Systems and software engineering: Software life cycle processes*.
- ISO/IEC 29110-5-1-2. *Software engineering: Lifecycle profiles for Very Small Entities (VSEs)*, como material de apoio.
- Material das aulas de MPS (Introdução à melhoria de processos, Diagnóstico de processos de software e Estrutura do MR-MPS-SW), UniFil.

## Integrantes

- Nome 1
- Nome 2
- Nome 3

## Uso de inteligência artificial

Ferramentas de inteligência artificial foram usadas como apoio ao desenvolvimento, e os integrantes compreendem e conseguem explicar o que foi produzido.
