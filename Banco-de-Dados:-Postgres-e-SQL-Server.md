#Introdução e motivação

[Introdução](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#introdu%C3%A7%C3%A3o)

Como nosso projeto guarda os dados num banco de dados disponível via webservice, nós optamos por fazer os testes de performance de banco localmente, bem como os testes para implementação de funções, triggers, etc. Para tal, construímos dois bancos de dados locais: um Postgres e um SQL Server.  

#Mini-Mundo

[Descrição do Mini-Mundo](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#mini-mundo)

#Interface

[Telas do Sistema Mobile](https://github.com/gmatozinho/MimAcher/wiki/Telas-Mobile)

#Modelo Conceitual
##Notação Entidade Relacionamento
![Modelo Conceitual](http://i.imgur.com/wTWrzs3.jpg)

##Notacao UML
![diagrama de classe](http://i.imgur.com/1grgBpM.png)

#Decisões de projeto
* Imagem: decidimos guardar as imagens em uma tabela separada. Na verdade, não guardamos a imagem no banco de dados, e sim o path onde esta imagem pode ser encontrada no diretório do servidor
* Participante_Aprender, Participante_Ensinar e Participante_Hobbie: escolhemos centralizar os itens numa única tabela e guardar as relações em tabelas separadas para facilitar a utilização do banco nas funções de match do aplicativo mobile e aumentar a clareza na visualização do banco
* Usuario: escolhemos centralizar o login tanto de participante quanto NAC em uma única tabela, de forma a facilitar a modularização do código e aplicação de criptografia no futuro
* Area_atuação: resolvemos guardar as areas de atuação dos NAC separadamente para facilitar a criação de relações entre NAC's num projeto futuro

#Descrição dos dados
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

#Modelo Lógico
![Modelo Lógico](http://i.imgur.com/lVSTcEA.jpg)

#Modelo Físico
O SQL de criação do banco pode ser encontrado no nosso [Dropbox](https://www.dropbox.com/sh/jcpmb6l3upjss9q/AABtfa4x8QNAhj-Un5X8tdDba?dl=0). O nome do arquivo é CreateDBPostgres.sql.


#Insert Aplicado nas Tabelas do Banco de Dados

##Detalhamento das Informações

O nosso grupo optou por construir nossa própria biblioteca de geração de dados, focada diretamente no escopo do nosso trabalho. Para tal, foram utilizados três listas contendo todos os nomes, nomes do meio e sobrenomes registrados nos Estados Unidos.  
Essa biblioteca gera objetos do tipo participante (utilizados pelo sistema mobile para trabalhar com os participantes inscritos no aplicativo), e foi implementado um cursor para cada banco onde são feitas a carga de dados para o banco.  
Nosso grupo optou por fazer a carga utilizando as funções que serão posteriormente citadas, construídas especificamente para ser utilizadas em testes. Essas funções fazem verificação de dados no banco para validar uma inserção, por isso são bem mais lentas que um INSERT cru.  
O tempo para executar o insert inicial foi de 31 horas. Foram inseridos 250 mil participantes, cada um gerando um total de 1 milhão de linhas em cada uma das três tabelas de relações entre participante/item.  
Após diversar otimizações nas procedures visando aumento na performance, o tempo total para inserir a mesma quantidade de dados foi o seguinte:  

![Tempo total](http://i.imgur.com/8co2DRp.png)
Lembrando que a segunda carga foi feita com o banco já populado, enquanto a primeira foi feita com o banco vazio. Logo, o tempo pós-otimização poderia ser ainda menor!  
Já no SQL Server, tivemos o seguinte resultado:  
![](http://i.imgur.com/T6CiZNA.png)
Diferença razoável, né?  

Os arquivos de nomes podem ser obtidos no link http://www.outpost9.com/files/WordLists.html.

##Inclusão do Script para criação de tabela e inserção dos dados
O script de geração de dados está neste repositório do github, na pasta [MimAcher.GeradorDados](https://github.com/gmatozinho/MimAcher/tree/master/MimAcher.GeradorDados). O script de inserção está em [MimAcher.Postgres](https://github.com/gmatozinho/MimAcher/tree/master/MimAcher.Postgres). Conforme dito anteriormente, os Insert's foram feitos utilizando as functions do banco, que serão detalhadas posteriormente.

#Tabelas e Principais consultas

##Selects das tabelas
###Usuario
`SELECT * FROM ma_usuario fetch first 10 rows only`   
![](http://i.imgur.com/4UrOn9y.png)

###Participante
`SELECT * FROM ma_participante fetch first 10 rows only`  
![](http://i.imgur.com/Q6Vr5pE.png)

###NAC e NAC_AREA_ATUACAO
Referente ao sistema Web. Não impacta nos testes e a quantidade é pequena (menor que 20), e por isso não preenchemos.

###Item
`SELECT * FROM ma_item fetch first 10 rows only`  
![](http://i.imgur.com/uRelUJo.png)

###Campus
Só temos 6 campus cadastrados manualmente.  
`SELECT * FROM ma_campus fetch first 10 rows only`  
![](http://i.imgur.com/16h4FpJ.png)

###Participante_Aprender, Participante_Ensinar, Participante_Hobbie
Essas são as principais tabelas, contendo no mínimo 1.5 milhão de entradas cada uma. As três tabelas são idênticas, só especificam relações diferentes, por isso coloquei aqui o print de apenas uma.  
`SELECT * FROM ma_participante_aprender fetch first 10 rows only;  `  
`SELECT * FROM ma_participante_ensinar fetch first 10 rows only;  `  
`SELECT * FROM ma_participante_hobbie fetch first 10 rows only;`  
![](http://i.imgur.com/YGOXBuL.png) 

##Selects das views
Temos uma única view no nosso trabalho, que junta os dados de um participante que são informados em caso de combinação.  
`SELECT * FROM dados_participante fetch first 10 rows only;`  
![](http://i.imgur.com/l1QeRh4.png)

##Códigos das funções, asserções e triggers
O código das functions, assertions e triggers pode ser encontrado no nosso [Dropbox](https://www.dropbox.com/sh/jcpmb6l3upjss9q/AABtfa4x8QNAhj-Un5X8tdDba?dl=0).  
Temos, no total, 7 functions (1 para inserir novo usuario, 3 para inserir as relações de interesse desse novo usuário e 3 para obter os diferentes casos de match) e uma trigger (que impede que um email esteja associado tanto a um usuario quanto a um NAC).  

##Backup do banco de dados
Comando (backup)  
![](http://i.imgur.com/jWrmWuS.png)

Comando (sql)  
![](http://i.imgur.com/yqZbBQ7.png)

Tempo de execução  
Aproximadamente 15 segundos nos 2 casos  

Tamanho do arquivo gerado (backup)  
![](http://i.imgur.com/gzp6s5f.png)

Tamanho do arquivo gerado (sql)  
![](http://i.imgur.com/7MGxfUq.png)

Comando restore (backup)  
![](http://i.imgur.com/uIJrx7B.png)

Tempo restore (backup)  
Aproximadamente 40 segundos.  

Comando restore (sql)  
![](http://i.imgur.com/JBpeL4x.png)

Tempo restore (sql)  
Aproximadamente 54 segundos.

##Aplicação dos índices e testes de performance
###Definição dos índices potenciais
O grupo fez uma análise das principais operações à serem utilizadas no bancos. Como nós optamos por criar funções para as principais consultas e operações, foram levadas em conta principalmente as consultas realizadas por tais funções. Segue abaixo a lista de campos com índices e suas justificativas:

* email (ma_usuario): a busca por email é realizada constantemente nos procedimentos de cadastro de novo usuário e login de usuário existente. O impacto maior seria no tempo de cadastro de usuário, mas este processo é mais raro que o login, logo deve haver ganho de performance geral;
* cod_usuario (ma_participante, ma_usuario): é o campo de junção entre as tabelas ma_usuário e ma_participante. Ambas são acessadas à cada login (para validação do email e senha), e o join entre alguns campos dessas tabelas forma a view dados_participante, que é utilizada no procedimento de obter os matchs de um participante (que ocorre também ocorre toda vez que um usuário loga no sistema). Esse campo também é utilizado na consulta da trigger que verifica se há algum email associado a um nac e a um participante simultaneamente. Novamento, o impacto é no tempo de cadastro, mas os ganhos nos casos de uso mais comuns (login e match) justificam o índice;
* cod_item (ma_participante_hobbie, ma_participante_aprender, ma_participante_ensinar): esses campos são responsáveis por definir os matchs entre usuário. Como foi dito anteriormente, o procedimento de match é feito à cada login de um usuário no sistema, logo esse também é um índice interessante. Entretanto, esse índice foi descartado, já que os itens de interesse de um participante podem ser alterados à qualquer instante, então o ganho na busca pode não compensar o suficiente já que a alteração pode ocorrer à qualquer momento. Além disso, esse índice impactaria ainda mais no tempo de cadastro de novo participante, e como os dois primeiros índices já impactam nesse tempo, preferimos descartar este índice para diminuir o risco de fugir das nossas métricas de qualidade (ver seção de Gerência de Qualidade para mais detalhes). 

 
O grupo decidiu criar índices concorrentes, considerando que o aplicativo que usará o banco permitirá inclusões e alterações em tempo real, logo não podemos travar a tabela e potencialmente impedir um participante de efetuar seu cadastro.  
As comparação dos campos com índice lida apenas com comparação de igualdade, logo foi considerado o tipo de índice HASH para ambos os índices aplicados. Entretanto, conforme ensinado pelo professor, os índices HASH podem gerar falhas onde as transações ficariam comprometidas. Como nosso sistema é de alta disponibilidade e com uma alta taxa de transações, optamos então pelo tipo de índice BTREE.   

###Testes realizados
* Carga de 20 mil participantes: para testar o impacto negativo dos índices no procedimento de carga de dados;
* Consulta de dados de 5 participantes por email: para testar o aumento de velocidade obtido com os índices no campo email e cod_usuario;
* Consulta dos matchs em 3 itens diferentes: para testar o impacto dos índices na velocidade de consulta na view dados_participante.  

###Testes realizados
* Teste 1: Carga de 5 mil participantes: para testar o impacto negativo dos índices no procedimento de carga de dados;
* Teste 2: Consulta de dados de 5 participantes por email: para testar o aumento de velocidade obtido com os índices no campo email e cod_usuario;
* Teste 3: Consulta dos matchs em 3 itens diferentes: para testar o aumento de velocidade obtido com os índices nos campos cod_item.
As consultas foram feitas no PGAdmin3 e SQL Server Management Studio. Foi utilizado EXPLAIN ANALYZE para o Postgres e set statistics time on/off para o SQL Server.  

Os resultados registrados são a média em 5 execuções (exceto a carga, que só foi executada 3 vezes).  
O teste 1 foi feito utilizando nosso gerador de dados. O código dos testes 2 e 3 encontram-se no nosso [Dropbox](https://www.dropbox.com/sh/jcpmb6l3upjss9q/AABtfa4x8QNAhj-Un5X8tdDba?dl=0)

###Performance sem índices
Postgres
* Tempo teste 1: 376ms
* Tempo teste 2: 352.275ms
* Tempo teste 3: 2.321ms


SQL Server
* Tempo teste 1: 102s
* Tempo teste 2: 615ms
* Tempo teste 3: 1494ms


###Performance com índices
Postgres
* Tempo teste 1: 43s
* Tempo teste 2: 343ms
* Tempo teste 3: 2634ms


SQL Server
* Tempo teste 1: 79s
* Tempo teste 2: 165ms
* Tempo teste 3: 1225ms

##Conclusões dos testes
###Teste 1
Neste teste, o ganho foi massivo para o Postgres. Nós tinhamos feito a suposição de que haveria uma perda de performance, mas nos esquecemos de que o processo de carga de dados, no nosso caso, também faz diversas consultas para validação dos dados. E eram exatamente essas consultas o gargalo do processo de carga. Com a aplicação dos índices, tal gargalo desapareceu e o Postgres ultrapassou a performance do SQL Server.  
O SQL Server obteve ganhos na performance, mas se mostrou inferior ao Postgres. Nossa suposição é de que o SQL Server já aplica algum tipo de índice em background. Assim, quando acrescentamos índices extras, melhoramos algumas consultas mas outras se mantiveram pois já existia um índice sendo utilizado ocultamente. E por fim, como agora o SQL Server está criando mais índices em background (os ocultos e os que nós criamos), provavelmente é por isso que a performance da carga de dados é pior que a do Postgres.


###Teste 2
Novamente, o Postgres obteve um ganho de performance massivo graças aos índices. O SQL Server também obteve um ganho considerável e se manteve melhor que o Postgres. Os resultados deste teste foram dentro do esperado: ganho considerável de performance devido à aplicação dos índices nas tabelas.  


###Teste 3
Esse teste foi o que mais surpreendeu. Nós havíamos suposto que a performance aumentaria, já que a view de onde obtemos os dados de match é "montada" utilizando um join entre as tabelas ma_usuario e ma_participante no campo cod_usuario, onde foram criados os dois índices. Entretanto, não houve ganho algum.  
Pesquisando sobre como é feita a implementação de Views em ambos os bancos, não obtivemos resultados conclusivos. No caso do Postgres, Views são implementadas como Rules, que deveriam refletir o ganho de performance com o índice (visto que, na prática, acaba sendo utilizada um subconsulta). O mesmo ocorre com o SQL Server. Em ambos os casos, poderiam ser utilizadas Views Materializadas com índices, o que com certeza geraria o ganho de performance esperado, mas em contrapartida geraria duplicidade de dados no banco e consequentemente aumento no tamanho do mesmo.  

##Análise de dados com Orange

#Dificuldades encontradas
* A idéia inicial não era criar um gerador de dados do zero. Entretando, todas as tecnologias encontradas não iriam gerar mais trabalho para serem implementadas nas tecnologias da Microsoft do que criar o gerador do zero, então escolhemos esse caminho