#Apresentação das necessidades do projeto

##MPS.Br
A gestão de requisitos (GRE, na MPS.BR) do projeto MimAcher implementa os resultados de atributo de processo 15 ( Um processo padrão é descrito, incluindo diretrizes para sua adaptação), 16 (A sequência e interação do processo padrão com outros processos são determinadas), 17 (Os papéis e competências requeridos para executar o processo são identificados como parte do processo padrão) e 18 (A infra-estrutura e o ambiente de trabalho requeridos para executar o processo são identificados como parte do processo padrão).  
Tais RAP's buscam principalmente definir com clareza o processo de execução do sistema, o que este deve fazer, quais são os resultados esperados e a escopo de responsabilidade de cada parte do sistema.  

##Introdução
Visto que muitos alunos ingressantes (ou até mesmo veteranos) possuem problemas para encontrar pessoas com gostos em comum e pessoas com quem possam compartilhar conhecimento, seja aprendendo ou ensinando algo, enxergamos a possibilidade de desenvolver um aplicativo mobile, onde podemos obter informações sobre gostos dos alunos e coisas que eles gostariam de ensinar e/ou aprender, permitindo assim que possamos sugerir pessoas com base nas necessidades, ou seja, pessoas com gosto em comum, pessoas que possam lhe ensinar algo ou até mesmo pessoas as quais você possa ensinar algo, facilitando assim o compartilhamento de conhecimento entre alunos e permitindo que você encontre pessoas com objetivos semelhantes aos seus.  

O outro lado da moeda é que possuindo informações sobre os interesses dos alunos, podemos permitir ao NAC a conhecer melhor o perfil dos estudantes, facilitando assim a geração de eventos com base nos interesses desses alunos, e ao mesmo tempo permitir que o NAC saiba que alunos buscar na hora de, por exemplo, criar uma oficina de desenho ou de instrumentos musicais.

##Mini mundo
O projeto Mim Acher procura efetuar um cadastro de alunos, de forma que seja possível combinar estes alunos com outros que possuem interesses parecidos. De um aluno, deseja-se saber nome, telefone, e-mail, fotografia, endereço da instituição em que estuda e endereço do aluno. Também devem ser registrados seus gostos, o que querem aprender e o que querem ensinar. De cada gosto e competência, deseja-se saber o tipo (futebol, cinema, violão).

Para o aluno cadastrado devem ser indicados outros alunos que tenham gostos e competências que combinem com as do aluno em questão. Estas combinações devem ser divididas por tipo, isto é: pessoas com gostos iguais, pessoas com competência nas suas áreas de interesse e pessoas com interesse em suas área de competência. As combinações devem ser atualizadas à cada login do usuário no sistema. Os alunos devem ser capazes de modificar ou excluir seus dados cadastrados a qualquer momento.

O acesso ao sistema deve ser controlado por login e senha pessoais para cada usuário. Também deve haver um login especial para os NAC de cada campus, onde este deve ter acesso à relatórios gerados pelo sistema. O sistema é subdividido em duas partes: mobile e web. A parte mobile provê acesso às funcionalidades de match entre dois usuários, enquanto a parte web dá acesso aos sistemas de emissão de relatórios. Os usuários tem acesso apenas ao sistema mobile, enquanto os NAC tem acesso apenas ao sistema Web.  

Devem ser gerados relatórios que estabeleçam perfis para os alunos cadastrados e perfis de eventos que atendam as expectativas e preferências dos alunos. Também deve ser possível encontrar alunos com certa competência, para que ele possa ser buscado para ajudar numa oficina ou caso do tipo.  

###NAC
O Núcleo de Arte e Cultura (NAC) é uma organização presente no IFES - Campus Serra, que visa promover a arte e cultura regionais no IFES. Para tal, o NAC promove diversos eventos, como a Festa Cultural que ocorre semestralmente e trás eventos como apresentações de Ballet e feiras de comidas típicas brasileiras.

#Especificação dos requisitos

As especificações são resultado da implementação dos RAP's 11 (Os requisitos dos produtos de trabalho do processo são identificados), 12 (Requisitos para documentação e controle dos produtos de trabalho são estabelecidos), 13 (Os produtos de trabalho são colocados em níveis apropriados de controle) e 14 (Os produtos de trabalho são avaliados objetivamente com relação aos padrões, procedimentos e requisitos aplicáveis e são tratadas as não conformidades).

###Requisitos Funcionais
![funcionais](http://i.imgur.com/6IcEeAo.jpg)

###Regras de Negócio
![negocio](http://i.imgur.com/W37OL5B.jpg)

###Requisitos Não Funcionais
![n_funcionais](http://i.imgur.com/M75kYqo.jpg)
#Diagramas para exemplificar o domínio
##Diagrama de Classe
![diagrama de classe](http://i.imgur.com/dGpvexh.gif)

Temos as seguintes classes:  
* Participante: representa um usuário final do sistema, que procura obter matchs com gostos parecidos;
* Competencia: representa uma área de interesse de um ou mais participantes. A relação entre o participante e tal competência pode ser de querer aprender ou de querer ensinar;
* Gosto: representa uma área de interesse de um ou mais participantes, na qual o participante tem interesse em conversar com outras pessoas que possuem interesse nessa mesma área;
* Campus: representa um campus do IFES. Cada participante está ligado a um campus específico, e cada campus possui um Núcleo de Arte e Cultura específico associado.
* NAC: representa o Núcleo de Arte e Cultura de um campus.  

##Diagramas de Casos de uso
###Aluno
####Login
![Login](http://i.imgur.com/3pUrAIQ.jpg)

####Fazer Cadastro
![Fazer Cadastro](http://i.imgur.com/mbUpykr.jpg)

####Definir Interesses
![Definir Interesses](http://i.imgur.com/swKa9la.jpg)

####Checar Combinações
![Checar Combinações](http://i.imgur.com/xQW9OGd.jpg)

####Editar Perfil
![Editar Perfil](http://i.imgur.com/y93DCRD.jpg)

###Nac
####Login
![Fazer login](http://i.imgur.com/U7n5jo2.png)

####Gerar perfil de participantes
![Gerar perfil](http://i.imgur.com/Gc23WIR.png)

####Gerar relatorio de localidade dos participantes
![Gerar relatorio localidade](http://i.imgur.com/HlAs2aN.png)

O cadastro de NAC's será feito exclusivamente pelo admnistrador do sistema

#Rastreabilidade de requisitos
![requisito_matriz](http://i.imgur.com/VTbzPQT.jpg)

As especificações dos requisitos se encontram na parte de Especificação de Requisitos.