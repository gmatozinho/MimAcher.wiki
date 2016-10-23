Como nosso projeto guarda os dados num banco de dados disponível via webservice, nós optamos por fazer os testes de performance de banco localmente, bem como os testes para implementação de funções, triggers, etc. Para tal, construímos dois bancos de dados locais: um Postgres e um SQL Server.  

#Dicionário de dados
###Usuário
Esta tabela guarda os dados básicos de um usuário qualquer.  
* email: guarda o email de um usuário, utilizado para fazer login no sistema
* senha: guarda a senha do usuário  

###Participante
Esta tabela guarda os dados de um participante registrado no aplicativo mobile.  
* nome: guarda o nome de um participante
* dt_nascimento: guarda a data de nascimento de um participante
* telefone: guarda o telefone de um participante
* geolocalização: guarda a localização atual de um participante
* imagem: guarda a fotografia de um participante  

###Item
Esta tabela guarda os diversos tipos de preferências de cada participante.  
* nome: guarda o nome de um item (futebol, violão, php, etc)  

###NAC
Esta tabela guarda os NAC's de cada campus do IFES.  
* nome_representante: guarda o nome do responsável por um NAC
* telefone: guarda o telefone de contato do NAC  

###Campus
Esta tabela guarda os diversos campus do IFES.  
* local: guarda o nome do local onde fica o respectivo campus do IFES  

###Area_atuação
Esta classe guarda as diversas áreas de atuação dos NAC.  
* nome: guarda uma área de atuação de um NAC  

###Participante_Hobbie, Participante_Aprender e Participante_Ensinar
Estas tabelas guardam as diferentes relações entre participantes e itens.  

###Nac_Area_Atuação
Esta tabela guarda as relações entre NAC's e áreas de atuação.  

#Decisões de projeto
* Imagem: decidimos guardar as imagens em uma tabela separada. Na verdade, não guardamos a imagem no banco de dados, e sim o path onde esta imagem pode ser encontrada no diretório do servidor
* Participante_Aprender, Participante_Ensinar e Participante_Hobbie: escolhemos centralizar os itens numa única tabela e guardar as relações em tabelas separadas para facilitar a utilização do banco nas funções de match do aplicativo mobile e aumentar a clareza na visualização do banco
* Usuario: escolhemos centralizar o login tanto de participante quanto NAC em uma única tabela, de forma a facilitar a modularização do código e aplicação de criptografia no futuro
* Area_atuação: resolvemos guardar as areas de atuação dos NAC separadamente para facilitar a criação de relações entre NAC's num projeto futuro
