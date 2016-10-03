#Diagramas para exemplificar a solução
## Diagrama de Projeto
![Diagrama de projeto](http://i.imgur.com/sEezYNG.jpg)

À nível de projeto, surgem mais algumas classes no nosso sistema:

* Usuário: é uma classe abstrata que define que um objeto possui a capacidade de fazer login no sistema;
* TipoParticipante: apesar de não haver distinção entre os usuários do sistema mobile, na hora de gerar relatórios é interessante para o NAC ter a capacidade de filtrar os gostos e interesse por tipo de usuário (professores e alunos são os dois tipos iniciais aceitos). Então, fizemos essa diferenciação da forma mais simples: utilizando um enumerate. Isso facilita tanto a utilização quanto a possível adição futura de novos tipos de usuário;
* Imagem: tomamos a decisão de projeto de separar a imagem de cada usuário em uma tabela separada, por motivos de clareza e facilidade de uso.

Apesar da exclusividade de acesso de cada sistema (participantes só acessam mobile, NAC's só acessam web), o diagrama de projeto não se altera:

* No sistema web, os NAC's buscam informações sobre os participantes, logo estes estão presentes;
* No sistema mobile, os participantes se associam à campus. Na implementação, como temos uma relação de 1:1 entre NAC e Campus, estas duas entidades são reunidas numa única tabela. Logo, as informações do NAC acabam sendo levadas conjuntamente para o sistema mobile. 


## Diagrama 1 - Participante com Perfil cadastrado
![aluno_c/perfil](http://i.imgur.com/27THBN9.jpg)

## Diagrama 2 - Participante sem Perfil cadastrado e desativado
![aluno_s/perfil](http://i.imgur.com/DdqT41r.jpg)

## Diagrama 3 - NAC cadastrado
![nac_cadastrado](http://i.imgur.com/5eTBn7Y.jpg)

## Diagrama 4 - Combinações de Alunos
![match](http://i.imgur.com/sS4mgkg.jpg)

## Diagrama 5 - Relação de NACs
![relação_nacs](http://i.imgur.com/MoDxd51.jpg)


#Definição da arquitetura de software

#Descrição das tecnologias utilizadas
* [_Visual Studio 2015_](https://www.visualstudio.com/pt-br/vs/community/)  - é um ambiente de desenvolvimento Microsoft, que trabalha muito bem em .NET e oferece suporte a diversos frameworks.  
* [_Xamarin_](https://www.xamarin.com/download) - é um conjunto de ferramentas integrado ao Visual Studio, utilizado para desenvolvimento de aplicações mobile em C#.  
* [_C#_](https://msdn.microsoft.com/pt-br/library/kx37x362.aspx)  - é uma linguagem de programação desenvolvida para criar aplicações que rodam na plataforma .NET. C# é simples, type-safe e orientada a objetos.  
* [_Git_](https://git-scm.com/downloads) -  é um sistema de controle de versão distribuído e um sistema de gerenciamento de código fonte, com ênfase em velocidade. O Git foi inicialmente projetado e desenvolvido por Linus Torvalds para o desenvolvimento do kernel Linux, mas foi adotado por muitos outros projetos.  
* [_AppVeyor_](https://www.appveyor.com/) - é um sistema de CI focado em desenvolvimento para .NET, tornando a criação e manutenção de um servidor de builds uma ação simples.  
* [_Slack_](https://slack.com/) - é um sistema de notificação que utilizamos em conjunto com uma ferramenta de CI para obtermos notificações sobre builds do projeto.  
* [_SQL Server Express 2012_](https://www.microsoft.com/pt-br/download/details.aspx?id=29062) - é um sistema de Bancos de Dados gratuito, ideal para utilização em aplicações pequenas com até 10GB de armazenamento.
* [_Entity Framework_](https://www.asp.net/entity-framework) - é um framework de mapeamento Objeto-relacional de código aberto que visa facilitar o trabalho com Bancos de dados em serviços que se utilizam do paradigma orientado a objetos.
* [_Astah_](http://astah.net/download) - Astah é uma ferramenta de design de software livre que suporta diagramas UML.

#Telas do sistema
###Tela Inicial
![Tela principal](http://i.imgur.com/zECUtnS.png)  
Ao entrar no sistema, o usuário é levado a esta tela. Casos já esteja cadastrado, ele deve preencher os campos e clicar em Entrar. Caso contrário, deve clicar em Inscreva-se e será direcionado à tela de novo cadastro.

###Tela de Novo Cadastro
![Tela Novo cadastro](http://i.imgur.com/aQlBbo9.png)  
Nesta tela, o usuário preenche os dados de cadastro e deve clicar em Avançar para pular para a tela de escolher foto.

###Tela de Escolher Foto
![Tela de escolher foto](http://i.imgur.com/2yK4iRn.png)  
Nesta tela o usuário pode (ou não) escolher uma foto clicando na imagem vazia, e clicar em avançar para ir para a tela de cadastrar gostos.

###Telas de cadastrar gostos, aprender e ensinar
![Gostos, ensinar, aprender](http://i.imgur.com/3KQErRR.png)  
Nessas telas, o usuário indica do que gosta, o que quer aprender e o que pode ensinar, nesta sequencia. Após passar pelas 3 telas clicando em OK, o usuário é direcionado para a tela de matchs (WIP)

###Tela dos Resultados do match
![Tela Resultados](http://i.imgur.com/mRdd62C.png)  
Nessa tela será exibido os usuários com interesses compatíveis, dentre outras palavras, serão listados usuários que tenham gostos iguais aos seus, usuários que queiram ensinar o que você quer aprender e usuários que querem aprender o que você quer ensinar.
Você poderá selecionar qual categoria você quer através deste TabHost, que está dividido em gosto, aprender e ensinar.

###Perfil do match
![Perfil match](http://i.imgur.com/8iMGp3k.png)  
Ao encontrar alguém com interesses compatíveis, o usuário pode clicar na foto ou nome do match para visualizar seus dados nesta tela.

###Perfil do usuário
![Tela perfil](http://i.imgur.com/Lsr5V1d.png)  
Ao clicar na sua própria foto, o usuário é direcionado a esta tela, onde pode visualizar seus dados e solicitar alteração de senha.

###Tela de alterar senha
![Tela alterar senha](http://i.imgur.com/sh3tlBq.png)  
Nesta tela, o usuário pode alterar sua senha preenchendo os campos com o mesmo valor e clicando em Confirmar.


#Modelo do banco de dados
[[http://i.imgur.com/EhTNQnk.jpg|alt=modeloER]]