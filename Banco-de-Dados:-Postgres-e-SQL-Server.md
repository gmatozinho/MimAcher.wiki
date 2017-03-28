# Introdução e motivação

[Introdução](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#introdu%C3%A7%C3%A3o)

Como nosso projeto guarda os dados num banco de dados disponível via webservice, nós optamos por fazer os testes de performance de banco localmente, bem como os testes para implementação de funções, triggers, etc. Para tal, construímos dois bancos de dados locais: um Postgres e um SQL Server.  

# Mini-Mundo

[Descrição do Mini-Mundo](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#mini-mundo)

# Interface

[Telas do Sistema Mobile](https://github.com/gmatozinho/MimAcher/wiki/Telas-Mobile)

# Modelo Conceitual
## Notação Entidade Relacionamento
![Modelo Conceitual](http://i.imgur.com/wTWrzs3.jpg)

## Notação UML
![diagrama de classe](http://i.imgur.com/1grgBpM.png)

# Decisões de projeto
* Imagem: decidimos guardar as imagens em uma tabela separada. Na verdade, não guardamos a imagem no banco de dados, e sim o path onde esta imagem pode ser encontrada no diretório do servidor
* Participante_Aprender, Participante_Ensinar e Participante_Hobbie: escolhemos centralizar os itens numa única tabela e guardar as relações em tabelas separadas para facilitar a utilização do banco nas funções de match do aplicativo mobile e aumentar a clareza na visualização do banco
* Usuario: escolhemos centralizar o login tanto de participante quanto NAC em uma única tabela, para facilitar modularizar o código e a aplicação de criptografia no futuro
* Area_atuação: resolvemos guardar as áreas de atuação dos NAC separadamente para facilitar a criação de relações entre NAC's num projeto futuro

# Descrição dos dados
### Usuário
Esta tabela guarda os dados básicos de um usuário qualquer.  
* email: guarda o email de um usuário, utilizado para fazer login no sistema
* senha: guarda a senha do usuário  

### Participante
Esta tabela guarda os dados de um participante registrado no aplicativo mobile.  
* nome: guarda o nome de um participante
* dt_nascimento: guarda a data de nascimento de um participante
* telefone: guarda o telefone de um participante
* geolocalização: guarda a localização atual de um participante
* imagem: guarda a fotografia de um participante  

### Item
Esta tabela guarda os diversos tipos de preferências de cada participante.  
* nome: guarda o nome de um item (futebol, violão, php, etc)  

### NAC
Esta tabela guarda os NAC's de cada campus do IFES.  
* nome_representante: guarda o nome do responsável por um NAC
* telefone: guarda o telefone de contato do NAC  

### Campus
Esta tabela guarda os diversos campus do IFES.  
* local: guarda o nome do local onde fica o respectivo campus do IFES  

### Area_atuação
Esta classe guarda as diversas áreas de atuação dos NAC.  
* nome: guarda uma área de atuação de um NAC  

### Participante_Hobbie, Participante_Aprender e Participante_Ensinar
Estas tabelas guardam as diferentes relações entre participantes e itens.  

### Nac_Area_Atuação
Esta tabela guarda as relações entre NAC's e áreas de atuação.

# Modelo Lógico
![Modelo Lógico](http://i.imgur.com/lVSTcEA.jpg)

# Modelo Físico
O SQL de criação do banco pode ser encontrado no [GitHub forkado do Prof. Moisés](https://github.com/cayodonatti/Topicos-Trabalho-BD2). O nome do arquivo é CreateDBPostgres.sql.


# Insert Aplicado nas Tabelas do Banco de Dados

## Detalhamento das Informações  

O nosso grupo optou por construir nossa própria biblioteca de geração de dados, focada diretamente no escopo do nosso trabalho. Para tal, foram utilizados três listas contendo todos os nomes, nomes do meio e sobrenomes registrados nos Estados Unidos.  

Essa biblioteca gera objetos do tipo participante (utilizados pelo sistema mobile para trabalhar com os participantes inscritos no aplicativo), e foi implementado um cursor para cada banco onde são feitas a carga de dados para o banco.  
Nosso grupo optou por fazer a carga utilizando as funções que serão posteriormente citadas, construídas especificamente para ser utilizadas em testes. Essas funções fazem verificação de dados no banco para validar uma inserção, por isso são bem mais lentas que um INSERT cru.  

O tempo para executar o insert inicial foi de 31 horas. Foram inseridos 250 mil participantes, cada um gerando um total de 1 milhão de linhas em cada uma das três tabelas de relações entre participante/item.  
Após diversas otimizações nas procedures visando aumento na performance, o tempo total para inserir a mesma quantidade de dados foi o seguinte:  

![Tempo total](http://i.imgur.com/8co2DRp.png)  

Lembrando que a segunda carga foi feita com o banco já populado, enquanto a primeira foi feita com o banco vazio. Logo, o tempo pós-otimização poderia ser ainda menor!  
Já no SQL Server, tivemos o seguinte resultado:  

![](http://i.imgur.com/T6CiZNA.png)  
Diferença razoável, né?  

Os arquivos de nomes podem ser obtidos no link http://www.outpost9.com/files/WordLists.html.

## Inclusão do Script para criação de tabela e inserção dos dados  

O script de geração de dados está neste repositório do github, na pasta [MimAcher.GeradorDados](https://github.com/gmatozinho/MimAcher/tree/master/MimAcher.GeradorDados). O script de inserção está em [MimAcher.Postgres](https://github.com/gmatozinho/MimAcher/tree/master/MimAcher.Postgres). Conforme dito anteriormente, os Insert's foram feitos utilizando as functions do banco, que serão detalhadas posteriormente.

# Tabelas e Principais consultas

## Selects das tabelas  

### Usuário 

`SELECT * FROM ma_usuario fetch first 10 rows only`   
![](http://i.imgur.com/4UrOn9y.png)

### Participante  

`SELECT * FROM ma_participante fetch first 10 rows only`  
![](http://i.imgur.com/Q6Vr5pE.png)

### NAC e NAC_AREA_ATUACAO  

Referente ao sistema Web. Não impacta nos testes e a quantidade é pequena (menor que 20), e por isso não preenchemos.

### Item  

`SELECT * FROM ma_item fetch first 10 rows only`  
![](http://i.imgur.com/uRelUJo.png)

### Campus  

Só temos 6 campus cadastrados manualmente.  
`SELECT * FROM ma_campus fetch first 10 rows only`  
![](http://i.imgur.com/16h4FpJ.png)

### Participante_Aprender, Participante_Ensinar, Participante_Hobbie  

Essas são as principais tabelas, contendo no mínimo 1.5 milhão de entradas cada uma. As três tabelas são idênticas, só especificam relações diferentes, por isso coloquei aqui o print de apenas uma.  
`SELECT * FROM ma_participante_aprender fetch first 10 rows only;  `  
`SELECT * FROM ma_participante_ensinar fetch first 10 rows only;  `  
`SELECT * FROM ma_participante_hobbie fetch first 10 rows only;`  
![](http://i.imgur.com/YGOXBuL.png) 

## Selects das views  

Temos uma única view no nosso trabalho, que junta os dados de um participante que são informados em caso de combinação.  
`SELECT * FROM dados_participante fetch first 10 rows only;`  
![](http://i.imgur.com/l1QeRh4.png)

## Códigos das funções, asserções e triggers  

O código das functions, assertions e triggers pode ser encontrado no [GitHub forkado do Prof. Moisés](https://github.com/cayodonatti/Topicos-Trabalho-BD2).  
Temos, no total, 7 functions (1 para inserir novo usuário, 3 para inserir as relações de interesse desse novo usuário e 3 para obter os diferentes casos de match) e uma trigger (que impede que um email esteja associado tanto a um usuário quanto a um NAC).  

## Backup do banco de dados  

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

## Aplicação dos índices e testes de performance  

### Definição dos índices potenciais  

O grupo fez uma análise das principais operações à serem utilizadas no bancos. Como nós optamos por criar funções para as principais consultas e operações, foram levadas em conta principalmente as consultas realizadas por tais funções. Segue abaixo a lista de campos com índices e suas justificativas:

* email (ma_usuario): a busca por email é realizada constantemente nos procedimentos de cadastro de novo usuário e login de usuário existente. O impacto maior seria no tempo de cadastro de usuário, mas este processo é mais raro que o login, logo deve haver ganho de performance geral;

* cod_usuario (ma_participante, ma_usuario): é o campo de junção entre as tabelas ma_usuário e ma_participante. Ambas são acessadas à cada login (para validação do email e senha), e o join entre alguns campos dessas tabelas forma a view dados_participante, que é utilizada no procedimento de obter os matchs de um participante (que ocorre também ocorre toda vez que um usuário loga no sistema). Esse campo também é utilizado na consulta da trigger que verifica se há algum email associado a um nac e a um participante simultaneamente. Novamente, o impacto é no tempo de cadastro, mas os ganhos nos casos de uso mais comuns (login e match) justificam o índice;

As comparação dos campos com índice lida apenas com comparação de igualdade, logo foi considerado o tipo de índice HASH para ambos os índices aplicados. Entretanto, conforme ensinado pelo professor, os índices HASH podem gerar falhas onde as transações ficariam comprometidas. Como nosso sistema é de alta disponibilidade e com uma alta taxa de transações, optamos então pelo tipo de índice BTREE. Não foram utilizados índices concorrentes.  

### Testes realizados  

* Teste 1 - Carga de 5 mil participantes: para testar o impacto negativo dos índices no procedimento de carga de dados;
* Teste 2 - Consulta de dados de 5 participantes por email: para testar o aumento de velocidade obtido com os índices no campo email e cod_usuario;
* Teste 3 - Consulta dos matchs em 3 itens diferentes: para testar o aumento de velocidade obtido com os índices nos campos cod_usario ao montar a View dados_participante para o procedimento de match.
As consultas foram feitas no PGAdmin3 e SQL Server Management Studio.    

Os resultados registrados são a média em 5 execuções (exceto a carga, que só foi executada 3 vezes).  
  
O teste 1 foi feito utilizando nosso gerador de dados. O código dos testes 2 e 3 encontram-se no nosso [GitHub forkado do Prof. Moisés](https://github.com/cayodonatti/Topicos-Trabalho-BD2).

### Tempos de execução  

![Tempos](http://i.imgur.com/iO9K3Qu.png)

## Conclusões dos testes  

### Teste 1  

Neste teste, o ganho foi massivo para o Postgres. Nós tínhamos feito a suposição de que haveria uma perda de performance, mas nos esquecemos de que o processo de carga de dados, no nosso caso, também faz diversas consultas para validação dos dados. E eram exatamente essas consultas o gargalo do processo de carga. Com a aplicação dos índices, tal gargalo desapareceu e o Postgres ultrapassou a performance do SQL Server.  
  
O SQL Server obteve ganhos na performance, mas se mostrou inferior ao Postgres. Nossa suposição é de que o SQL Server já aplica algum tipo de índice em background. Assim, quando acrescentamos índices extras, melhoramos algumas consultas mas outras se mantiveram pois já existia um índice sendo utilizado ocultamente. E por fim, como agora o SQL Server está criando mais índices em background (os ocultos e os que nós criamos), provavelmente é por isso que a performance da carga de dados é pior que a do Postgres.  
  
O motivo da lentidão no Postgres (sem índices) é principalmente a comparação entre campos do tipo VARCHAR ao avaliar se um email já existe. Com o índice criado, esse problema é removido e o ganho de performance é alto.  

### Teste 2  

Novamente, o Postgres obteve um ganho de performance muito bom graças aos índices. O SQL Server também obteve um ganho excelente e se manteve melhor que o Postgres. Os resultados deste teste foram dentro do esperado: ganho considerável de performance devido à aplicação dos índices nas tabelas.  

### Teste 3  

Esse teste teve um resultado um pouco diferente do esperado. Não houve ganho de performance no Postgres e o ganho no SQL Server foi bem pequeno. Isso deve-se ao fato de que o grande gargalo do procedimento de match não se deve à formação da View dados_participante (onde são utilizados os índices), e sim no join feito com as tabelas ma_participante_X e comparação entre os códigos dos itens. Assim, o maior gargalo continua existindo. Foi considerado criar um índice para este gargalo, mas foi descartado (vide seção "Erros").

## Análise de dados com Orange

Inicialmente pensamos em vários formatos de análise, porém as coisas não saíram como esperamos(problemas envolvendo a ferramenta orange e algumas vezes o próprio banco de dados). Por fim conseguimos realizar duas análises, uma envolvendo os itens (nas relações aprender, ensinar e hobbies) mais frequentes em determinado campus, e em outra os itens mais frequentes pra quem possui o item futebol, serão exibidas algumas imagens abaixo e tentar explicar melhor a nossa ideia.


![tabela_itemxcampus](http://i.imgur.com/CDubWb7.jpg)

Essa tabela exemplifica nosso select nome item x local campus


![distribuition_itemxcampus](http://i.imgur.com/V15spMw.jpg)

Neste gráfico, conseguimos comparar a quantidade de participantes x campus, ou seja, conseguimos relacionar qual campus possui mais usuários do sistema, porém nossa base de dados foi gerada utilizando um algoritmo de random na hora de inserir, pelo fato de ser um algoritmo o random não é tão aleatório assim, então é de se visualizar que após determinada quantidade de inserções a base de dados vai se normalizando, tendo variações bem pequenas em torno de 5000 a 1000 participantes, por isso as barras parecem ser praticamente iguais.


![mosaic_display_itemxcampus](http://i.imgur.com/Fbx3oc7.jpg)

Neste mosaic display (nome da ferramenta no aplicativo orange), a ideia era exibir a incidência de items x campus, porém novamente percebemos que possuímos pouco desvio do padrão, tendo só 3 incidências mais notáveis, novamente devido ao nosso random ir se equilibrando durante a execução. Estes 3 pontos em vermelho/rosa (não conseguimos distinguir a cor), mostra que para os campus do eixo x, os itens marcados no eixo y possuem maior incidência.


![tabela_futebol](http://i.imgur.com/6Fnjobd.jpg)

Nesta outra tabela, é para mostrarmos nossa análise em relação ao futebol.


![distribuition_futebol](http://i.imgur.com/9GPGI6T.jpg)

Novamente, neste gráfico mostra a quantidade de participantes para cada item, futebol esta drasticamente na frente, pois são as pessoas que possuem ele como item em alguma relação que queremos analisar( visando entendes o que as pessoas que gostam de futebol gostam além de futebol, buscando traçar um perfil das mesmas), e abaixo possuímos os outros itens de quem possui futebol numa relação, novamente é complicado apontar um segundo colocado, pois o random se normalizou, mantendo o equilíbrio tendo uma variação baixa em torno de 500 a 1000.


![distribuition_cod](http://i.imgur.com/ebza7Bc.jpg)

Após pensar um pouco, consideramos o gráfico acima bem interessante, pois como nossa base de dados é serial, ou seja vai auto incrementando a medida que possuímos novos cadastros, podemos partir do principio que ele é como se fosse nosso histograma da linha do tempo. Sendo que a medida que o tempo passa os códigos (do eixo x) foram incrementados, podemos dizer que em determinado tempo (entre o código 200000 e 300000), possuímos a maior quantidade de pessoas com o item futebol inserido. Claro essa analise é meio confusa e meio que um palpite da equipe, mas foi a conclusão a qual chegamos, e achamos deveras interessante.


![distribuition nome](http://i.imgur.com/BVgfNQL.jpg)

Este outro achamos bem interessante também e mais visual, nele futebol está de verde, cobrindo praticamente todo o gráfico, tendo também seu pico entre o código 200000 e 300000, ele está muito acima dos outros, pois é a chave da nossa analise. Mais abaixo possuímos os outros itens, cada um de uma cor. Da pra ter pouca noção do que cada um significa, mas a ideia é semelhante da analise acima, neste gráfico podemos visualizar, em qual faixa as pessoas tinham em sua maioria o item futebol registrado e qual o outro item mais registrado, inclusive a visualização é melhor, pois podemos perceber que entre o código 0 e o código 100000 bem no inicio que deve ser em torno do 30000~40000, para as pessoas que cadastraram o item futebol, também cadastraram o item NFL. Podemos concluir então que naquele momento as pessoas que possuíam alguma relação com futebol também tinham relação com NFL, nos dando uma visão melhor do perfil de nossos participantes.


# Dificuldades encontradas
* A ideia inicial não era criar um gerador de dados do zero. Entretanto, todas as tecnologias encontradas não iriam gerar mais trabalho para serem implementadas nas tecnologias da Microsoft do que criar o gerador do zero, então escolhemos esse caminho

* As análises foram complexas, devido a problemas de software na instalação do banco de dados, a bugs de memory error na ferramenta orange, e problema na hora de planejar melhor as análises.

# Erros  

## Determinação dos índices  

Haviam sido considerados os seguintes índices e sua justificativa:
* cod_item (ma_participante_hobbie, ma_participante_aprender, ma_participante_ensinar): esses campos são responsáveis por definir os matchs entre usuários. Como foi dito anteriormente, o procedimento de match é feito à cada login de um usuário no sistema, logo esse também é um índice interessante.  

Entretanto, existiam os seguintes problemas:

* cod_item não é único na tabela. Muito pelo contrário, se repete diversas vezes;
* Foi considerado criar um índice composto, usando os campos cod_item e cod_participante. ENTRETANTO, esse índice ajudaria muito pouco, visto que para a comparação na função de match apenas interessa o campo cod_item.

Por causa desses fatores, esses índices não foram implementados.

Caso tenha problemas para acessar as informações do [GitHub forkado do Prof. Moisés](https://github.com/cayodonatti/Topicos-Trabalho-BD2) tente acessar este link  [Dropbox SQL](https://www.dropbox.com/sh/j35dtkoon4cd7hf/AABRREhDmUVmPSkhAt1mPP06a?dl=0).