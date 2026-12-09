# Roteiros da apresentação do SafeFood

Dois roteiros da fala da banca, slide por slide.

- **Roteiro novo (24/11/2026).** O slide mostra o quê, e você conta o porquê, com um exemplo. Cada slide diz o que já está na tela, para não ser repetido. Total de 25:55.
- **Roteiro anterior.** A primeira versão, mais próxima do texto dos slides. Total de 25:15.

Os slides em PDF estão em `slides-apresentacao.pdf`, na mesma pasta.

---

## Roteiro novo

Pontos de controle: fim do slide 10 em 9:40, início da demonstração em 19:40 e início da conclusão em 23:40.

### Abertura

#### Slide 1. Capa

*Duração: 0:40. Terminar em 0:40.*

**Na tela:** Título, seu nome e o orientador. Não leia, a banca já está vendo.

Boa tarde a todos. Meu nome é João Lucas Maggi e vou apresentar o meu Trabalho de Conclusão de Curso. Ele trata de um problema bem prático, que é como um pequeno negócio de alimentação consegue cumprir a norma sanitária no dia a dia. A minha proposta é o SafeFood, um aplicativo baseado na RDC 216 da ANVISA. O trabalho foi orientado pelo professor Alexandre Feitosa.

**Passagem:** Para chegar lá, a apresentação segue esta ordem.

#### Slide 2. Roteiro

*Duração: 0:30. Terminar em 1:10.*

**Na tela:** As seis partes da apresentação. Não leia, a banca já está vendo.

Primeiro, a norma e por que ela é difícil de cumprir para quem é pequeno. Depois, o que o mercado já oferece. Em seguida, como o aplicativo foi construído e o que ele entrega. A parte principal é a demonstração no celular. E fecho com o que o trabalho conseguiu e o que ainda falta.

**Passagem:** Começando pela norma.

### Introdução

#### Slide 3. A RDC nº 216/2004 da ANVISA

*Duração: 1:15. Terminar em 2:25.*

**Na tela:** As doze seções, o Manual, os quatro POPs, a fiscalização e as sanções. Não leia, a banca já está vendo.

A RDC 216 é a norma de boas práticas para quem serve comida. Ela vai do restaurante ao ambulante. O que pesa para o pequeno é que ela é escrita como texto de lei, artigo por artigo, e muito concreta. Por exemplo, o alimento cozido tem que chegar a 70 graus em todas as partes, e o manipulador tem que lavar as mãos em momentos definidos, como ao chegar e depois de ir ao sanitário. Além disso, ela pede documentos, como o Manual de Boas Práticas e os quatro POPs. Quem cobra é a vigilância sanitária do município, e o descumprimento pode virar multa ou interdição.

**Passagem:** E, na prática, como os pequenos estão diante dela?

> **Atenção:** Os quatro POPs: higienização, pragas, reservatório de água e higiene e saúde dos manipuladores. Não leia a lista do slide, ela já está lá.

#### Slide 4. O problema

*Duração: 1:15. Terminar em 3:40.*

**Na tela:** Os dois números dos estudos (até 75% e 0 de 11). Não leia, a banca já está vendo.

Os dois números do slide vêm de estudos que aplicaram listas da própria RDC 216. No Ceará, a maioria dos 34 serviços avaliados por Oliveira e colegas não passou de 75%. E dos 11 ambulantes avaliados por Aguiar e Costa, nenhum chegou à faixa mais alta. Ou seja, o problema não é só falta de vontade. Num negócio pequeno, quem cozinha é quem atende e quem cuida da limpeza, e o controle, quando existe, fica numa ficha de papel. No papel é difícil perceber o que se repete e o que já venceu. E as plataformas digitais do setor foram pensadas para operações maiores.

**Passagem:** Foi daí que saiu o objetivo.

> **Atenção:** Não diga que as plataformas "não servem" ao pequeno. Isso não foi medido.

#### Slide 5. Objetivos

*Duração: 0:45. Terminar em 4:25.*

**Na tela:** O objetivo geral e os três específicos. Não leia, a banca já está vendo.

O objetivo foi levar a norma para dentro de um aplicativo que o próprio dono consiga usar. Os três objetivos específicos são, na verdade, três passos em sequência. Primeiro entender o que já existe, para não refazer o que o mercado já faz bem. Depois transformar a norma em checklist, que é a parte mais trabalhosa. E por fim construir o aplicativo.

**Passagem:** O primeiro passo foi olhar o mercado.

### Fundamentação

#### Slide 6. Soluções do mercado

*Duração: 1:30. Terminar em 5:55.*

**Na tela:** As três ferramentas, com uma frase sobre cada uma. Não leia, a banca já está vendo.

São três ferramentas boas, e cada uma aposta numa coisa diferente. O TraqFood, da Mérieux NutriSciences, aposta em sensor. Ele mede a temperatura sozinho, mas o estabelecimento precisa comprar o equipamento. O Checklist Fácil, da Softplan, aposta em flexibilidade. Ele serve para qualquer área, mas é a empresa que precisa montar os próprios questionários, ou seja, precisa já saber o que a norma pede. E o FoodDocs aposta em inteligência artificial, mas foi feito para normas internacionais, como a ISO 22000, e é cobrado em dólar. Na avaliação deste trabalho, o que as três têm em comum é que pressupõem dinheiro ou conhecimento técnico que o pequeno nem sempre tem.

**Passagem:** Colocando lado a lado, fica claro onde está o espaço.

#### Slide 7. Análise comparativa

*Duração: 0:45. Terminar em 6:40.*

**Na tela:** A tabela de funcionalidades. Não leia, a banca já está vendo.

A coluna do SafeFood é a única com o checklist da RDC 216 já pronto e com filtro pelo tipo de estabelecimento. É essa a lacuna que o trabalho ocupa. Mas a tabela também mostra o que eu escolhi não fazer. Sem sensor e sem inteligência artificial, o app automatiza menos. Foi uma troca consciente, em favor de algo simples e barato.

**Passagem:** Agora, como ele foi construído.

### Desenvolvimento

#### Slide 8. Tecnologias e ferramentas

*Duração: 1:00. Terminar em 7:40.*

**Na tela:** As quatro tecnologias e as ferramentas de apoio. Não leia, a banca já está vendo.

Cada tecnologia foi escolhida por um motivo. React Native, porque um único código gera Android e iOS. Expo, porque permitiu testar no celular desde o primeiro dia e trouxe prontas as notificações e o PDF. SQLite, porque o feirante pode estar sem sinal, então o banco tem que morar no próprio celular. E o Supabase só cuida do login e do backup, e as duas coisas são opcionais. Como apoio, usei o Claude Code, um assistente de programação com inteligência artificial. As decisões, os testes no aparelho e a revisão final foram minhas.

**Passagem:** E o jeito de organizar o trabalho.

> **Atenção:** Supabase é login e BACKUP, não "o banco". Se perguntarem quanto a IA escreveu, seja honesto e use o mesmo tom em todas as respostas.

#### Slide 9. Metodologia de desenvolvimento

*Duração: 1:00. Terminar em 8:40.* *Pode encurtar.*

**Na tela:** Os princípios do Scrum Solo e as oito fases. Não leia, a banca já está vendo.

Como trabalhei sozinho, usei o Scrum Solo, que adapta o Scrum para uma pessoa. A regra que eu mais segui foi entregar uma fase por vez, sempre funcionando no celular antes de começar a próxima. Por exemplo, o score só foi feito depois que a inspeção já gravava as respostas, porque ele é calculado a partir delas. As reuniões com o orientador funcionaram como revisão, e algumas funcionalidades nasceram delas.

**Passagem:** O resultado dessas fases é esta arquitetura.

#### Slide 10. Arquitetura do aplicativo

*Duração: 1:00. Terminar em 9:40.*

**Na tela:** O diagrama e as quatro características. Não leia, a banca já está vendo.

A ideia central é separar a tela da regra. A tela só mostra e chama funções. Regras como o vencimento das trilhas e as pendências ficam em módulos separados, que dá para testar no computador sem abrir o app. Isso se pagou no meio do projeto. As abas do app eram Início, Nova Inspeção e Histórico, e eu redesenhei tudo para Hoje, Conformidade e Estabelecimento. Como as regras estavam separadas, nenhum teste precisou mudar.

**Passagem:** E dentro do banco, três decisões.

#### Slide 11. Modelo de dados

*Duração: 1:00. Terminar em 10:40.*

**Na tela:** Doze tabelas, as três decisões e as treze migrações. Não leia, a banca já está vendo.

As três decisões respondem a três riscos. Tratar a norma como dado evita que corrigir o texto de um item exija mexer no código. Não gravar o que se calcula evita ter um score salvo que discorde das respostas. E congelar a inspeção evita reescrever o passado. Se o dono muda o horário de funcionamento hoje, a diária de ontem continua com o horário de ontem. O banco passou por treze versões, e o app aplica só as que faltam no aparelho, sem perder os dados de quem já usava.

**Passagem:** E o que tem dentro desse catálogo.

#### Slide 12. A norma estruturada em dados

*Duração: 0:45. Terminar em 11:25.* *Pode encurtar.*

**Na tela:** 89 itens, 12 seções, 6 perfis, 32/55/2, 16 críticos, 447 regras. Não leia, a banca já está vendo.

A norma não traz uma lista pronta. Cada exigência virou um item, com o artigo citado, e a divisão em diária, periódica e semestral é decisão do app, porque a norma quase nunca diz a frequência. A exceção é a água. A higienização do reservatório e o laudo de potabilidade têm prazo de seis meses na própria norma, e é por isso que a trilha semestral existe.

**Passagem:** As 447 regras são o que faz o checklist mudar de um negócio para outro.

> **Atenção:** Os números estão no slide. Se precisar falar, são 32 diários, 55 periódicos e 2 semestrais, e 447 regras, não 847.

#### Slide 13. Checklist dinâmico por tipo

*Duração: 0:45. Terminar em 12:10.*

**Na tela:** A tabela por perfil e o que muda. Não leia, a banca já está vendo.

Na prática, o feirante não precisa responder sobre piso, ventilação ou reservatório, porque ele não tem prédio. Em troca, recebe os itens de transporte. Por isso ele fica com 57 itens, e um restaurante com 86. E se ainda sobrar algo que não vale para aquele negócio, o próprio usuário marca Não se Aplica, e o item some das próximas inspeções.

**Passagem:** Com isso, os requisitos da proposta.

> **Atenção:** Food truck tem 75 itens, não 35.

#### Slide 14. Requisitos funcionais atendidos

*Duração: 0:30. Terminar em 12:40.* *Pode encurtar.*

**Na tela:** A tabela dos nove requisitos. Não leia, a banca já está vendo.

Os nove requisitos da proposta foram implementados, e vários deles vão aparecer na demonstração. Três deles mudaram no caminho, e vale explicar por quê.

**Passagem:** São estes três.

#### Slide 15. Adaptações em relação à proposta

*Duração: 1:00. Terminar em 13:40.*

**Na tela:** RF 01, RF 05 e RF 03 com a adaptação de cada um. Não leia, a banca já está vendo.

As três mudanças vieram do mesmo lugar, que foi olhar o uso real. O login ficou opcional porque um app que exige conta não abre sem internet no primeiro acesso, e isso trava justamente o feirante na rua. As verificações viraram três trilhas porque conferir as mãos e conferir o reservatório não têm a mesma frequência. E o filtro passou a ser pelo tipo, e não pelo porte, porque a norma não muda com o tamanho do negócio, muda com a estrutura. Um restaurante pequeno tem as mesmas exigências de prédio que um grande.

**Passagem:** Agora, a conta da conformidade.

#### Slide 16. Score de conformidade

*Duração: 1:00. Terminar em 14:40.*

**Na tela:** A fórmula e o exemplo com 63% e 70%. Não leia, a banca já está vendo.

Vou fazer a conta do exemplo. São 6 críticos e 13 comuns adequados. Seis vezes três mais treze dá 31. Com os inadequados, o total avaliado pesa 49. 31 de 49 dá 63%. Se todo item valesse um, seriam 19 de 27, 70%. Os sete pontos de diferença são os cinco críticos reprovados. Esse é o motivo do peso. Uma falha grave não pode ficar escondida na média. E o peso três é decisão do app, porque a RDC não gradua os requisitos.

**Passagem:** Vamos ver como isso aparece nas telas.

> **Atenção:** O roteiro do Rio é precedente para classificar por gravidade, e não para o número 3.

### Resultados

#### Slide 17. O aplicativo: inspeção e aba Hoje

*Duração: 0:45. Terminar em 15:25.*

**Na tela:** Duas capturas e a lista das três abas. Não leia, a banca já está vendo.

Cada aba responde a uma pergunta do dono. Hoje responde "o que eu faço agora". Conformidade responde "como eu estou". Estabelecimento, "como o app está configurado". Na inspeção, o item aparece em poucas palavras, porque a pessoa está no meio do expediente. Quem quiser o texto completo toca e abre.

**Passagem:** Quando a inspeção termina, vem o resultado.

#### Slide 18. Resultado de uma rotina diária

*Duração: 1:00. Terminar em 16:25.*

**Na tela:** As três partes da tela de resultado. Não leia, a banca já está vendo.

A tela é lida de cima para baixo, na ordem de importância. Primeiro, como foi o dia, com o score e os críticos. Depois, o que fazer, com os itens a corrigir e o prazo de cada um. E por último os detalhes. Um deles é a pendência, que é o item que ninguém respondeu antes de a etapa fechar. Ela fica fora do score porque não verificar é diferente de verificar e estar errado. Por isso ela aparece ao lado do score, e não dentro dele.

**Passagem:** Os itens a corrigir viram o plano de ação.

#### Slide 19. Plano de ação corretiva

*Duração: 1:00. Terminar em 17:25.*

**Na tela:** A captura do plano e o plano pronto de pragas no PDF. Não leia, a banca já está vendo.

Cada item inadequado ganha uma ação, mas uma só. Se a borracha da geladeira falha cinco dias seguidos, é um conserto só, e não cinco. Na diária, o "Corrigi na hora" serve para o que se resolve na hora, como uma touca esquecida. Aí não nasce ação, mas o item continua inadequado no score. Para o controle de pragas, há um plano pronto, com oito passos, e cada passo cita o artigo da norma de onde saiu. Escolhi pragas porque vale para os seis perfis e a correção está quase toda escrita na própria norma.

**Passagem:** Tudo isso pode sair do celular num relatório.

#### Slide 20. Relatório em PDF

*Duração: 0:45. Terminar em 18:10.*

**Na tela:** A primeira página do PDF e o que ele traz. Não leia, a banca já está vendo.

O PDF é gerado no celular, sem internet, e sai pelo compartilhamento do próprio sistema, por WhatsApp ou e-mail. Ele traz a inspeção inteira, inclusive a hora de cada resposta. Na auditoria periódica, mostra também a faixa da RDC 275. Essa norma é da indústria, mas tem faixas de classificação, que a 216 não tem. Por isso ela entra como critério adaptado, e o relatório diz isso.

**Passagem:** Além do que foi proposto, o app ganhou mais algumas coisas.

> **Atenção:** Faixas da RDC 275: 76 a 100%, 51 a 75% e até 50%.

#### Slide 21. Funcionalidades além da proposta

*Duração: 0:45. Terminar em 18:55.* *Pode encurtar.*

**Na tela:** A tabela com origem de cada funcionalidade. Não leia, a banca já está vendo.

A tabela mostra de onde veio cada uma. As do orientador mudaram a diária, que passou a ter horário e a registrar o que ficou sem resposta. Das minhas, a que eu mais gosto é a reincidência. Se um item já falhou antes, ele aparece com um aviso, por exemplo, "inadequado em 3 das últimas 7 diárias". É o tipo de coisa que no papel ninguém percebe.

**Passagem:** E como eu garanti que tudo isso funciona.

#### Slide 22. Testes

*Duração: 0:45. Terminar em 19:40.*

**Na tela:** 281 testes, 21 arquivos, SQLite real e o que foi testado no aparelho. Não leia, a banca já está vendo.

Os testes cuidam principalmente das regras, que é onde um erro passa despercebido. Um exemplo é a sequência de dias. Quando acrescentei os dias de funcionamento, a primeira versão checava se o dia era de expediente antes de checar se havia inspeção. Um teste mostrou o erro. Quem fazia a inspeção num dia de folga não ganhava aquele dia na sequência. E as consultas rodam contra um SQLite de verdade, não contra uma imitação. No celular, cada fase foi testada antes de passar para a próxima.

**Passagem:** Agora, o aplicativo funcionando.

### Demonstração

#### Slide 23. Demonstração do protótipo

*Duração: 4:00. Terminar em 23:40.*

**Na tela:** As seis etapas numeradas da demonstração. Use a lista como guia enquanto mostra o celular.

Coloque o celular em modo avião e diga "o aplicativo funciona sem internet". Narre o que está fazendo como o dono faria, e não como programador. Siga esta ordem.

1. Hoje. Mostre o cartão "Dia concluído" (87, 10 críticos ok, 2 pendências) e a sequência de dias. Fale: "a rotina diária de hoje já foi feita. Cada etapa só aceita resposta na sua janela de horário".
2. Resultado da diária. Toque no cartão e mostre o score e os críticos. Em "Itens a corrigir", o 4.8.18 aparece como "Corrigido na hora": é aí que você explica esse botão. Mostre também as pendências do fechamento (2) e "onde você perdeu ponto".
3. PDF. Na mesma tela, toque em "Exportar relatório em PDF". Quando abrir a janela de compartilhar, diga "sai por WhatsApp, e-mail, Drive" e feche. Não abra o arquivo, para os contatos ficarem pouco tempo na tela.
4. Conformidade. Mostre as quatro leituras. Toque na auditoria periódica de 02/11, desça até "Itens a corrigir" e toque no 4.3.1 (pragas): aparece o plano pronto com os artigos. Esse caminho não passa pela lista das 36 ações.
5. Execução ao vivo. Toque no "+" da aba Hoje e em Auditoria periódica, que retoma a de 25/11. Mostre os tópicos curtos, o "Ver descrição completa" e o selo "Inadequado na auditoria anterior". Responda um item. Marque como "Não se aplica" um item que faça sentido (não a água). Não conclua.
6. Estabelecimento. Mostre o cadastro com o horário e o item oculto, e toque em "Voltar a exibir". Assim o celular termina do jeito que começou.

**Passagem:** Volte aos slides para concluir.

> **Atenção:** Plano B: um PDF já salvo e um vídeo curto da demonstração. Antes: Wi-Fi e dados desligados, bolha do Meet fora da tela, e NÃO rode o "Apagar dados de teste" (a demonstração usa o histórico que está no celular).

### Conclusão

#### Slide 24. Conclusão

*Duração: 1:00. Terminar em 24:40.*

**Na tela:** Os três objetivos e o que cada um entregou. Não leia, a banca já está vendo.

Voltando à pergunta do começo, como o pequeno negócio cumpre a norma no dia a dia. O trabalho entregou um protótipo que transforma a norma num checklist do tamanho do negócio, que funciona sem internet e que diz o que corrigir. Os três objetivos foram cumpridos. Mas é importante dizer o que isso é. É uma validação técnica, de que dá para construir. Ainda não é a prova de que o dono vai usar.

**Passagem:** E isso leva às limitações.

#### Slide 25. Limitações e trabalhos futuros

*Duração: 1:00. Terminar em 25:40.*

**Na tela:** As limitações e os trabalhos futuros. Não leia, a banca já está vendo.

A maior limitação é essa, não houve teste com estabelecimentos reais. Além disso, o app só foi testado em Android, a trava de horário confia no relógio do aparelho e a faixa da 275 é adaptada. Por isso o primeiro trabalho futuro é levar o app para alguns estabelecimentos pequenos e ver se ele é usado e se de fato custa menos que as alternativas. Depois disso vêm a versão iOS, a sincronização entre aparelhos e mais planos de ação prontos.

**Passagem:** Essas foram as referências.

#### Slide 26. Referências (1/2)

*Duração: 0:08. Terminar em 25:48.*

Não leia. Passe direto para o próximo slide.

#### Slide 27. Referências (2/2)

*Duração: 0:07. Terminar em 25:55.*

Muito obrigado pela atenção. Agradeço também ao professor Alexandre pela orientação. Fico à disposição para as perguntas.

---

## Roteiro anterior

Pontos de controle: fim do slide 10 em 9:30, início da demonstração em 19:30 e início da conclusão em 23:00.

### Abertura

#### Slide 1. Capa

*Duração: 0:30. Terminar em 0:30.*

Boa tarde a todos. Meu nome é João Lucas Maggi e vou apresentar o meu Trabalho de Conclusão de Curso, um aplicativo móvel para gestão e adequação de segurança alimentar em pequenos estabelecimentos, baseado na RDC 216 de 2004. O aplicativo se chama SafeFood. O trabalho foi orientado pelo professor Alexandre Feitosa.

**Passagem:** Primeiro, como a apresentação está organizada.

#### Slide 2. Roteiro

*Duração: 0:30. Terminar em 1:00.*

Começo pela norma e pelo problema, depois mostro as soluções que já existem no mercado. Em seguida explico como o aplicativo foi desenvolvido, mostro os resultados e faço uma demonstração no celular. No fim, trago a conclusão, as limitações e os trabalhos futuros.

**Passagem:** Então, que norma é essa?

### Introdução

#### Slide 3. A RDC nº 216/2004 da ANVISA

*Duração: 1:15. Terminar em 2:15.*

A RDC 216 é o regulamento técnico de boas práticas para serviços de alimentação. Vale para restaurantes, lanchonetes, padarias e também para ambulantes. Ela é organizada em doze seções, da edificação até a responsabilidade. Além das condições do local, ela exige documentação, como o Manual de Boas Práticas e quatro Procedimentos Operacionais Padronizados, os POPs. Quem fiscaliza é, em regra, a vigilância sanitária do município. E o descumprimento é infração sanitária, que pode levar a multa e até à interdição do estabelecimento.

**Passagem:** E como os pequenos estabelecimentos estão em relação a ela?

> **Atenção:** Se perguntarem os quatro POPs: higienização, pragas, reservatório de água e higiene e saúde dos manipuladores.

#### Slide 4. O problema

*Duração: 1:15. Terminar em 3:30.*

Os estudos que aplicaram listas baseadas na RDC 216 mostram uma adequação baixa. Oliveira e colegas, em 2020, avaliaram 34 serviços de alimentação no interior do Ceará, e a maioria ficou em até 75% de conformidade. Aguiar e Costa, em 2018, avaliaram 11 ambulantes em Fortaleza, e nenhum chegou à faixa de maior adequação. Nos pequenos negócios, esse controle ainda costuma ser feito em papel. Já as plataformas digitais do setor são voltadas principalmente a empresas maiores.

**Passagem:** Daí vem o objetivo do trabalho.

> **Atenção:** Não diga que as plataformas "não servem" ao pequeno. Isso não foi medido.

#### Slide 5. Objetivos

*Duração: 0:45. Terminar em 4:15.*

O objetivo geral foi implementar um aplicativo móvel para automatizar o fluxo de trabalho de pequenos estabelecimentos de alimentação, com base na legislação. Para isso, defini três objetivos específicos. Estudar as soluções de mercado, traduzir as exigências da RDC 216 em checklists adaptados ao tipo do estabelecimento e implementar o sistema com React Native, Supabase e SQLite.

**Passagem:** Começando pelo primeiro, o estudo do mercado.

### Fundamentação

#### Slide 6. Soluções do mercado

*Duração: 1:30. Terminar em 5:45.*

Analisei três ferramentas. O TraqFood, da Mérieux NutriSciences, monitora temperatura com sensores Bluetooth, o que traz custo de hardware. O Checklist Fácil, da Softplan, é uma plataforma genérica, em que a própria empresa monta os questionários, e usa inteligência artificial e sensores. O FoodDocs gera planos de APPCC com inteligência artificial, mas segue normas internacionais, como a ISO 22000 e as diretrizes da FDA, e é cobrado em dólar. Na avaliação deste trabalho, essas características criam barreiras de custo e de conhecimento técnico para o pequeno empreendedor.

**Passagem:** Comparando as funcionalidades lado a lado.

#### Slide 7. Análise comparativa

*Duração: 0:45. Terminar em 6:30.*

Nenhuma das três traz checklists prontos da RDC 216 e adaptados ao tipo do estabelecimento. Esse é o espaço do SafeFood. E a escolha tem um custo, que eu assumo. Sem sensores e sem inteligência artificial, o aplicativo automatiza menos do que elas, em troca de simplicidade e baixo custo.

**Passagem:** Agora, como o aplicativo foi construído.

### Desenvolvimento

#### Slide 8. Tecnologias e ferramentas

*Duração: 1:00. Terminar em 7:30.*

O aplicativo foi feito em React Native com TypeScript, que gera Android e iOS a partir de um único código. O Expo deu as bibliotecas de navegação, notificações e geração de PDF. O SQLite é o banco dentro do celular, e é ele que permite o uso sem internet. O Supabase faz só a autenticação e o backup, e os dois são opcionais. Usei Git e GitHub para versionar e o EAS Build para gerar o instalador. Como apoio, usei o Claude Code, um assistente de programação baseado em inteligência artificial. As decisões de projeto, a validação no aparelho e a revisão final foram minhas.

**Passagem:** E o método de trabalho.

> **Atenção:** Se perguntarem quanto a IA escreveu: seja honesto e use o mesmo tom em todas as respostas.

#### Slide 9. Metodologia de desenvolvimento

*Duração: 1:00. Terminar em 8:30.* *Pode encurtar.*

O desenvolvimento foi inspirado no Scrum Solo, uma adaptação do Scrum para quem trabalha sozinho. Aproveitei os ciclos curtos, com uma entrega testável ao fim de cada um, e a lista priorizada, que foi o plano dividido em oito fases. Cada fase seguiu o mesmo ciclo, com implementação, teste no aparelho e registro no Git. As reuniões com o orientador funcionaram como revisão das entregas e trouxeram novos requisitos.

**Passagem:** Com essas fases, chegamos a esta arquitetura.

#### Slide 10. Arquitetura do aplicativo

*Duração: 1:00. Terminar em 9:30.*

Todo o núcleo do aplicativo roda no aparelho. As telas não têm regra de negócio, elas só exibem e chamam funções. As regras, como o vencimento das trilhas, as janelas de horário e as pendências, ficam em módulos puros, que recebem os dados e devolvem o resultado. Isso permitiu testá-las no computador e até redesenhar a navegação inteira sem mexer nelas. A nuvem é opcional e só recebe o backup, de mão única.

**Passagem:** Dentro do banco local, três decisões guiaram o modelo.

#### Slide 11. Modelo de dados

*Duração: 1:00. Terminar em 10:30.*

O banco tem doze tabelas. A primeira decisão foi tratar a norma como dado, então mudar um item não exige mudar a lógica. A segunda foi não gravar o que pode ser calculado. O score e os vencimentos são recalculados a cada leitura, então não existe um número gravado que discorde das respostas. A terceira foi congelar os fatos de cada inspeção, como os itens previstos e o horário daquele dia. Assim, mudar o cadastro hoje não reescreve o passado. O esquema passou por treze versões, aplicadas sem perder os dados de quem já usava o app.

**Passagem:** E o conteúdo desse catálogo é este.

#### Slide 12. A norma estruturada em dados

*Duração: 0:45. Terminar em 11:15.* *Pode encurtar.*

A norma não traz uma lista pronta, então estruturei as exigências em 89 itens, nas doze seções. São 32 itens diários, 55 periódicos e 2 semestrais. Dezesseis são críticos, com peso maior no score. E 447 regras dizem quais itens valem para cada um dos seis perfis.

**Passagem:** Essas regras são o checklist dinâmico.

#### Slide 13. Checklist dinâmico por tipo

*Duração: 0:45. Terminar em 12:00.*

Restaurante, lanchonete e padaria recebem 86 itens. O food truck recebe 75, e feirante e ambulante, 57. Eles deixam de responder por exigências de edificação, como piso, ventilação e reservatório, e recebem os itens de transporte. A segunda personalização é o Não se Aplica, que oculta o item nas próximas inspeções e o tira do score.

**Passagem:** Com isso, os requisitos da proposta.

#### Slide 14. Requisitos funcionais atendidos

*Duração: 0:30. Terminar em 12:30.* *Pode encurtar.*

Os nove requisitos funcionais da proposta foram implementados. Vou mostrar cada um nas telas e na demonstração, então passo rápido por aqui.

**Passagem:** Três deles foram adaptados.

#### Slide 15. Adaptações em relação à proposta

*Duração: 1:00. Terminar em 13:30.*

No RF 01, o login ficou opcional. Um aplicativo que exige conta não abre sem internet no primeiro acesso, e isso trava justamente o feirante sem sinal. O requisito foi atendido, só deixou de ser obrigatório. No RF 05, as verificações viraram três trilhas, a diária, a periódica e a semestral. Só a semestral tem frequência fixada pela norma, que é a do reservatório de água. E no RF 03, o filtro passou a ser pelo tipo, e não pelo porte, porque na norma o que muda a exigência é a estrutura do local.

**Passagem:** Agora, como o aplicativo calcula a conformidade.

#### Slide 16. Score de conformidade

*Duração: 1:00. Terminar em 14:30.*

O score é cem vezes o peso dos itens adequados, dividido pelo peso dos itens avaliados. Item crítico pesa três e comum pesa um. Não se Aplica e Não Observado ficam fora da conta, e se nada foi avaliado o app mostra que não há nota, em vez de zero. O peso três é uma decisão do aplicativo, porque a RDC não gradua os requisitos. No exemplo, o score deu 63%, enquanto a contagem simples daria 70%. A diferença vem dos críticos reprovados.

**Passagem:** Vamos ver isso nas telas.

> **Atenção:** O roteiro do Rio é precedente para classificar por gravidade, e não para o número 3.

### Resultados

#### Slide 17. O aplicativo: inspeção e aba Hoje

*Duração: 0:45. Terminar em 15:15.*

O app tem três abas. Hoje, que é a própria rotina diária. Conformidade, com quatro leituras e o histórico. E Estabelecimento, com o cadastro. Na inspeção, cada item aparece em tópicos, com a descrição completa a um toque, e a resposta é gravada na hora, com o horário.

**Passagem:** Ao concluir, o usuário vê o resultado.

#### Slide 18. Resultado de uma rotina diária

*Duração: 1:00. Terminar em 16:15.*

Esta é a tela de resultado, dividida em três partes. Primeiro o score e os críticos inadequados. Depois os itens a corrigir, cada um com o prazo da ação, no mesmo dia para os críticos e em sete dias para os demais. Por fim, a cobertura, as pendências e o score por categoria. Pendência é item sem resposta quando a etapa encerra, e não entra no score, porque não verificar é diferente de verificar e estar errado.

**Passagem:** Esses itens a corrigir formam o plano de ação.

#### Slide 19. Plano de ação corretiva

*Duração: 1:00. Terminar em 17:15.*

O plano é gerado ao concluir a inspeção, com uma ação aberta por item, mesmo que ele falhe várias vezes. Na diária, o Corrigi na hora evita encher o plano com coisas resolvidas na hora, mas o item continua inadequado no score. Para o controle de pragas, fiz um plano pronto, com oito passos, cada um citando o artigo da norma. Os planos para os outros itens ficaram como trabalho futuro.

**Passagem:** Tudo isso vai para o relatório.

#### Slide 20. Relatório em PDF

*Duração: 0:45. Terminar em 18:00.*

O relatório é gerado no próprio celular, sem internet, e compartilhado pelo sistema. Ele traz a identificação, o score, as categorias, o plano de ação e a lista completa de itens, com a hora de cada resposta. Na auditoria periódica, mostra também o atendimento com as faixas da RDC 275, como critério adaptado.

**Passagem:** Além dos requisitos, o app ganhou outras funcionalidades.

> **Atenção:** Faixas da RDC 275: 76 a 100%, 51 a 75% e até 50%.

#### Slide 21. Funcionalidades além da proposta

*Duração: 0:45. Terminar em 18:45.* *Pode encurtar.*

As quatro primeiras foram pedidas pelo orientador em outubro. O horário de funcionamento, que trava cada etapa na sua janela, as pendências, os alertas por etapa e o plano pronto. As outras foram decisões minhas, como a rotina guiada, a reincidência dos itens e a sequência de dias.

**Passagem:** E como tudo isso foi testado.

#### Slide 22. Testes

*Duração: 0:45. Terminar em 19:30.*

São 281 testes automatizados, em 21 arquivos, e as consultas rodam contra um SQLite real. Eles cobrem o score, os vencimentos, o plano de ação, o backup e a própria base da norma. No aparelho, testei cada fase, o backup com o Supabase e o relatório em PDF.

**Passagem:** Agora vou mostrar o aplicativo funcionando.

### Demonstração

#### Slide 23. Demonstração do protótipo

*Duração: 3:30. Terminar em 23:00.*

Coloque o celular em modo avião e diga: "o aplicativo funciona sem internet". Siga esta ordem.

1. Aba Hoje. Abra a rotina guiada e responda duas ou três verificações. Mostre o horário gravado.
2. Marque um item como inadequado e use o Corrigi na hora em outro.
3. Conclua a diária e mostre o resultado, com o score e os críticos.
4. Abra o plano de ação e mostre o plano pronto de pragas.
5. Exporte o PDF e mostre a janela de compartilhamento.
6. Volte em Estabelecimento e mostre os itens ocultos pelo Não se Aplica.

**Passagem:** Volte aos slides para concluir.

> **Atenção:** Plano B: um PDF já salvo e um vídeo curto da demonstração.

### Conclusão

#### Slide 24. Conclusão

*Duração: 1:00. Terminar em 24:00.*

O trabalho validou o desenvolvimento de um protótipo de aplicativo para o microempreendedor, com requisitos que buscaram diminuir os custos de uso. Os três objetivos específicos foram cumpridos. O estudo do mercado mostrou que nenhuma ferramenta traz a RDC 216 pronta e adaptada ao tipo do negócio. A norma virou 89 itens e 447 regras. E os nove requisitos foram implementados, com o núcleo funcionando sem internet.

**Passagem:** Mas o trabalho tem limites, e eles apontam os próximos passos.

#### Slide 25. Limitações e trabalhos futuros

*Duração: 1:00. Terminar em 25:00.*

A validação foi técnica, sem um estudo com estabelecimentos reais. O app foi testado só em Android, a trava de horário depende do relógio do aparelho e a faixa da RDC 275 é um critério adaptado. Por isso, o primeiro trabalho futuro é testar com usuários reais, para validar se o aplicativo atende o pequeno empreendedor e se o custo é de fato menor que o das soluções do mercado, algo que este trabalho não comprovou. Depois disso, vêm a versão iOS, a sincronização entre aparelhos e mais planos de ação prontos.

**Passagem:** Essas foram as referências usadas.

#### Slide 26. Referências (1/2)

*Duração: 0:08. Terminar em 25:08.*

Não leia. Passe direto para o próximo slide.

#### Slide 27. Referências (2/2)

*Duração: 0:07. Terminar em 25:15.*

Muito obrigado pela atenção. Agradeço também ao professor Alexandre pela orientação. Fico à disposição para as perguntas.

