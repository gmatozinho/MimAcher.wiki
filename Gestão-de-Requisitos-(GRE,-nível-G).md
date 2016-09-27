#Apresentação das necessidades do projeto (AP 3.1, RAP 15, 16)
##Introdução
Visando que muitos alunos ingressantes ou até mesmo veteranos possuem problemas para encontrar pessoas com gostos em comum, e pessoas com quem possam compartilhar conhecimento seja aprendendo ou ensinando algo, enxergamos a possibilidade de desenvolver um aplicativo mobile, onde podemos obter informações sobre gostos dos alunos, coisas que eles gostariam de ensinar e/ou aprender permitindo assim que possamos sugerir pessoas com base nas necessidades, ou seja, pessoas com gosto em comum, pessoas que possam lhe ensinar algo ou até mesmo pessoas as quais você possa ensinar algo, facilitando assim o compartilhamento de conhecimento entre alunos e permitindo que você encontre pessoas com objetivos semelhantes aos seus.

O outro lado da moeda, é que possuindo informações sobre os interesses dos alunos, podemos permitir ao NAC a conhecer melhor o perfil dos estudantes, facilitando assim a geração de eventos com base nos interesses desses alunos e também ao mesmo tempo, permitir que o NAC saiba que alunos buscar na hora de por exemplo criar uma oficina de desenho ou de instrumentos musicais.

##Minimundo
O projeto Mim Acher procura efetuar um cadastro de alunos, de forma que seja possível combinar estes alunos com outros que possuem interesses parecidos.  
De um aluno, deseja-se saber nome, telefone, e-mail, fotografia, endereço da instituição em que estuda e endereço do aluno. Também devem ser registrados seus gostos, o que querem aprender e o que querem ensinar.  
De cada gosto e competência, deseja-se saber o tipo (futebol, cinema, violão).  
Para o aluno cadastrado devem ser indicados outros alunos que tenham gostos e competências que combinem com as do aluno em questão. Estas combinações devem ser divididas por tipo, isto é: pessoas com gostos iguais, pessoas com competência nas suas áreas de interesse e pessoas com interesse em suas área de competência.  
As combinações devem ser atualizadas à cada login do usuário no sistema.  
O acesso ao sistema deve ser controlado por login e senha pessoais para cada usuário. Também deve haver um login especial para os NAC de cada campus, onde este deve ter acesso à relatórios gerados pelo sistema.  
O sistema é subdividido em duas partes: mobile e web. A parte mobile provê acesso às funcionalidades de match entre dois usuários, enquanto a parte web dá acesso aos sistmas de emissão de relatórios.  
Os usuários tem acesso apenas ao sistema mobile, enquanto os NAC tem acesso apenas ao sistema Web.  
Devem ser gerados relatórios que estabeleçam perfis para os alunos cadastrados e perfis de eventos que atendam as expectativas e preferências dos alunos. Também deve ser possível encontrar alunos com certa competência, para que ele possa ser buscado para ajudar numa oficina ou caso do tipo.  
Os alunos devem ser capazes de modificar ou excluir seus dados cadastrados a qualquer momento.

###NAC
O Núcleo de Arte e Cultura (NAC) é uma organização presente no IFES - Campus Serra, que visa promover a arte e cultura regionais no IFES. Para tal, o NAC promove diversos eventos, como a Festa Cultural que ocorre semestralmente e trás eventos como apresentações de Ballet e feiras de comidas típicas brasileiras.

#Especificação dos requisitos (AP 2.2, RAP 11, 12)
###Requisitos Funcionais
[[http://i.imgur.com/5RN789E.jpg|alt=requisitosfuncionais]]

###Regras de Negócio
[[http://i.imgur.com/eilzrZo.jpg|alt=regrasnegocio]]

###Requisitos Não Funcionais
[[http://i.imgur.com/iHH4wb0.jpg|alt=requisitosnaofuncionais]]

#Diagramas para exemplificar o domínio
##Diagrama de Classe
[[http://i.imgur.com/l67tDoV.png]]

Temos as seguintes classes:  
* Participante: representa um usuário final do sistema, que procura obter matchs com gostos parecidos;
* Imagem: representa a fotografia de um participante específico;
* Competencia: representa uma área de interesse de um ou mais participantes. A relação entre o participante e tal competência pode ser de interesse (quer aprender) ou de capacitação (quer ensinar);
* Gosto: representa uma área de interesse de um ou mais participantes, na qual o participante tem interesse em conversar com outras pessoas que possuem interesse nessa mesma área;
* Campus: representa um campus do IFES. Cada participante está ligado a um campus específico, e cada campus possui um Núcleo de Arte e Cultura específico associado.
* NAC: representa o Núcleo de Arte e Cultura de um campus.  

##Diagramas de Casos de uso
###Aluno
[[http://i.imgur.com/EOpk7GO.png|alt=usecasealuno]]

###Nac
[[http://i.imgur.com/rPJ8dSS.png|alt=usecasenac]]

#Rastreabilidade de requisitos
[[http://i.imgur.com/fRMv5Ut.jpg|alt=rastreabilidadesrequisitos]]

As especificações dos requisitos se encontram na parte de Especificação de Requisitos.