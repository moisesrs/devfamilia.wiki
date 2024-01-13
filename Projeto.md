## Projeto  
Criar um site com funcionalidades semelhantes ao do Cartola FC.  

### Dinâmica:
- dada a descrição do projeto, cada pessoa, individualmente, deverá criar tudo que é necessário para atingir o objetivo.
- serão realizadas reuniões periódicas para que todos discutam as soluções adotadas, pois cada um poderá pensar de uma forma diferente
- haverá um projeto master, que será a solução final, que poderá conter partes das melhores ideias de cada um
- nas reuniões também poderemos ter instruções técnicas para auxiliar, tirar dúvidas, ensinar e aprender questões técnicas
- embora cada um fará seu projeto individualmente, não é uma competição para ver qual é o melhor ou quem faz mais rápido. A proposta é que todos evoluam em seu conhecimento técnico de desenvolvimento de software
- sempre ao final de reunião, se possível já deveremos deixar agendada a próxima reunião

### Organização:
- todos deverão deixar todo o material produzido no github
- haverá um github do projeto master, com todo código fonte, toda documentação técnica e outros documentos que forem necessários

### Descrição total da funcionalidade:

O site que será elaborado remete ao funcionamento do Cartola FC, que se trata de um jogo de escalação dos times do campeonato brasileiro, série A.
O objetivo do jogo é ser o ganhador do maior número de pontos ao final do campeonato.

### Funcionamento macro:
- A cada rodada do campeonato oficial brasileiro série A, quem está utilizando o jogo deverá fazer a escalação do time da rodada
- Os jogadores que podem ser escalados, estão disponíveis para escalação na relação de jogadores de todos os times do Brasil.
- A escalação pode possuir jogador de qualquer time, ou seja, a escalação pode misturar jogadores de diferentes times
- Cada ação de cada jogador do campeonato recebe uma pontuação: positiva ou negativa, dependendo da ação. Esta pontuação faz o jogador ser valorizado ou desvalorizado ao longo do campeonato
- O utilizador do jogo pode manter um time escalado na rodada anterior ou pode substituir quantos jogadores quiser
- Cada escalação, ao longo de cada rodada, tem um prazo para acontecer. Se o prazo para escalação não for cumprido, o time da rodada será o mesmo da rodada anterior

### Sequência de funcionamento:
- Os jogadores ficam disponíveis para escalação e o prazo para escalação é determinado
- A escalação é feita
- Os eventos de cada jogo são lançados
- A pontuação é atribuída a cada jogador
- Uma apuração geral é realizada
- O resumo da rodada é feito e o ranking é estabelecido

### O que é preciso garantir:  
- Cadastro de todos os times  
- Cadastro de todos os jogadores  
- Cadastro dos esquemas táticos  
- Cadastro de eventos e os valores que cada evento deverá possuir  
- Escalação do time em cada rodada, mantendo histórico  
- Ranking dos maiores pontuadores  
- Tabela de pontuação dos jogos já ocorridos  
- Registro dos eventos que cada jogador fez em cada jogo, e a pontuação obtida  
- Criar uma formula de geração de valorização ou desvalorização dos jogadores  

### Passos:  
- Fazer a modelagem do banco de dados  
- Criar stored procedures para o funcionamento do site  
- Criar o backend para uso no site  
- Criar o frontend do site  

### Tecnologias:  
- Banco de dados: Oracle e MongoDb  
- Backend: Java e NodeJs  
- Frontend: Angular e Next  
