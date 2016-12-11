#Definição da arquitetura de software  
##Diagramas para exemplificar a solução  
### Diagrama de Projeto de Domínio a partir do EDMX do Entity Framework no modelo Database First.
![Diagrama de projeto](http://i21.photobucket.com/albums/b295/pombo666/sistemas/diagrama_entity_framework_zpspevoyltl.png)

À nível de projeto, surgem mais algumas classes no nosso sistema:

* Usuário: é uma classe abstrata que define que um objeto possui a capacidade de fazer login no sistema;
* Imagem: tomamos a decisão de projeto de separar a imagem de cada usuário em uma tabela separada, por motivos de clareza e facilidade de uso.

Apesar da exclusividade de acesso de cada sistema (participantes só acessam mobile, NAC's só acessam web), o diagrama de projeto não se altera:

* No sistema web, os NAC's buscam informações sobre os participantes, logo estes estão presentes;
* No sistema mobile, os participantes se associam à campus. Na implementação, como temos uma relação de 1:1 entre NAC e Campus, estas duas entidades são reunidas numa única tabela. Logo, as informações do NAC acabam sendo levadas conjuntamente para o sistema mobile. 

#Descrição das tecnologias utilizadas
* [_Ext.Net_](http://ext.net/) - é uma biblioteca utilizada para desenvolvimento de formulários, gráficos, grid master details e comunicação com servidor AspNet Webforms.  
* [_Subgurim_](http://en.googlemaps.subgurim.net/) - é uma biblioteca C# para visualização de dados espaciais em mapas do Google em ambiente web.  

#Projetos do Sistema Web
###MimAcher.Infra - Camada de Infraestrutura ou DAO
Projeto que contém a chamada camada DAO (Data Access Object). Nela estão contidos as classes do sistema, scripts de criação, atualização e limpeza de tabelas, o diagrama do banco de dados e classes de de acesso aos repositórios de dados.

Este projeto segue o padrão chamado de modelo de Domínio e trabalha com o modo de mapeamento de classes do pacote DotNet chamado Database First. Modalidade em que a criação das classes do Domínio são criadas a partir do modelo utilizado no banco de dados.

###MimAcher.Aplicação - Camada de Aplicação
Projeto baseado no chamado Controle de Gerência de Tarefa (CGT no modelo MVC), na qual se encontra a regra de negócio do sistema. Este projeto também é baseado no modelo de Domínio. Sua função principal é intermediar as requisições feitas por outros projetos para que não tenham acesso direto a camada de repositório de dados.

Basicamente é o local onde a Regra de Negócio do sistema é aplicada.

###MimAcher.Apresentação - Camada de Apresentação ou View
Projeto responsável pela interface com o usuário. A camada de Apresentação também faz parte do modelo de Domínio e tem função baseada na camada View do modelo MVC e também pode ter denominação de Camada de Interface Humana (CIH). E por conta de projeto se apresentar como do tipo AspNet Web Foms, a parte do código chamada por "Code Behind" faz o papel da Camada de Controle de Interface (CIH), que controla as requisições feitas a entre a Camada View e a Camada de Gerência de Tarefa (CGT).

###MimAcher.WebService - Camada de Webservice

O Projeto de Webservice é do tipo Asp Net MVC 5 e contém URLs para a troca de informações entre cliente e servidor utilizando o protocolo JSON. É nesta camada que serviços são consumidos por um app cliente, tanto por envio ou busca de informações ao servidor.

####URLs e formatos utilizados neste projeto para Entidade/Controller
#####Login
###### /login/login [POST]
Parâmetros:
{
    "listausuario": [
        {
                "e_mail": "xulas@gmail.com",
                "senha": "xpto132"
        }
    ]
}

Resultado (código do participante):
{
    "codigo":4
}

#####Usuário 
###### /usuario/list [GET]
Resultado:
{
	"data": [{
		"cod_usuario": 1,
		"e_mail": "fulano@gmail.com",
		"senha": "123"
	}]
}
###### /usuario/add [POST]
Parâmetros (e_mail, senha):
{
	"listausuario": [{
		"cod_usuario": 0,
		"e_mail": "fulano@gmail.com",
		"senha": "123"
	}]
}

Resultado (código do usuário):
{
    "codigo":3
}
###### /usuario/update [POST]
Parâmetros (cod_usuario, e_mail, senha):
{
	"listausuario": [{
		"cod_usuario": 1,
		"e_mail": "fulano@gmail.com",
		"senha": "123"
	}]
}

Resultado (código do usuário):
{
    "codigo":3
}
###### /usuario/delete [POST]
Parâmetros (cod_usuario, e_mail, senha):
{
	"listausuario": [{
		"cod_usuario": 3,
		"e_mail": "",
		"senha": ""
	}]
}

Resultado (código do usuário):
{
    "codigo":3
}

#####Item 
###### /item/list [GET]
Resultado:
{
	"data": [{
		"cod_item": 1,
		"nome": "estrutura de dados"
	}]
}
###### /item/add [POST]
Parâmetros (nome):
{
	"listaitem": [{
		"cod_item": 0,
		"nome": "estrutura de dados"
	}]
}

Resultado (código do item):
{
    "codigo":3
}
###### /item/update [POST]
Parâmetros (cod_item, nome):
{
	"listaitem": [{
		"cod_item": 1,
		"nome": "estrutura de dados"
	}]
}

Resultado (código do item):
{
    "codigo":3
}
#####Campus 
###### /campus/list [GET]
Resultado:
{
	"data": [{
		"cod_campus": 1,
		"local": "Serra"
	}]
}
###### /campus/add [POST]
Parâmetros (local):
{
	"listacampus": [{
		"cod_campus": 0,
		"local": "Serra"
	}]
}

Resultado (código do campus):
{
    "codigo":3
}
###### /campus/update [POST]
Parâmetros (cod_campus, local):
{
	"listacampus": [{
		"cod_campus": 1,
		"local": "Serra"
	}]
}

Resultado (código do campus):
{
    "codigo":3
}
#####Área de Atuação 
###### /areaatuacao/list [GET]
Resultado:
{
	"data": [{
		"cod_area_atuacao": 1,
		"nome": "Engenharia de Software"
	}]
}
###### /areaatuacao/add [POST]
Parâmetros (nome):
{
	"listaareaatuacao": [{
		"cod_area_atuacao": 0,
		"nome": "Engenharia de Software"
	}]
}

Resultado (código de área de atuação):
{
    "codigo":3
}
###### /areaatuacao/update [POST]
Parâmetros (cod_area_atuacao, nome):
{
	"listaareaatuacao": [{
		"cod_area_atuacao": 1,
		"nome": "Engenharia de Software"
	}]
}

Resultado (código de área de atuação):
{
    "codigo":3
}
#####NAC 
###### /nac/list [GET]
Resultado:
{
	"data": [{
		"cod_nac": 1,
		"cod_usuario": 1,
		"cod_campus": 1,
		"nome_representante": "Fulano de Tal",
		"telefone": "32323232"
	}]
}
###### /nac/add [POST]
Parâmetros (cod_usuario, cod_campus, nome_representante, telefone):
{
	"listnac": [{
		"cod_nac": 0,
		"cod_usuario": 1,
		"cod_campus": 1,
		"nome_representante": "Fulano de Tal",
		"telefone": "32323232"	
         }]
}

Resultado (código de nac):
{
    "codigo":3
}
###### /nac/update [POST]
Parâmetros (cod_nac, cod_usuario, cod_campus, nome_representante, telefone):
{
	"listnac": [{
		"cod_nac": 1,
		"cod_usuario": 1,
		"cod_campus": 1,
		"nome_representante": "Fulano de Tal",
		"telefone": "32323232"	
         }]
}

Resultado (código de nac):
{
    "codigo":3
}
#####Participante 
###### /participante/list [GET]
Resultado:
{
	"data": [{
		"cod_participante": 1,
		"cod_usuario": 1,
		"cod_campus": 1,
		"nome": "Cricano de Tal",
		"dt_nascimento": "02-08-1999 21:08:930",
		"latitude": -40.25980143584391,
		"longitude": -20.26780147584391
	}]
}
###### /participante/add [POST]
Parâmetros (cod_usuario, cod_campus, nome, telefone, dt_nascimento, latitude, longitude):
{
    "listaparticipante": [
        {
		"cod_participante": 0,
		"cod_usuario": 1,
		"cod_campus": 1,
		"nome": "Cicrano de Tal",
		"telefone": 32323232,
		"dt_nascimento": "05/08/2015 06:08:39",
		"latitude": -23.2424242,
		"longitude": -40.434343
        }
    ]
}

Resultado (código do participante):
{
    "codigo":3
}
##### /participante/update [POST]
Parâmetros (cod_participante, cod_usuario, cod_campus, nome, telefone, dt_nascimento, latitude, longitude):
{
    "listaparticipante": [
        {
		"cod_participante": 1,
		"cod_usuario": 1,
		"cod_campus": 1,
		"nome": "Cicrano de Tal",
		"telefone": 32323232,
		"dt_nascimento": "05/08/2015 06:08:39",
		"latitude": -23.2424242,
		"longitude": -40.434343
        }
    ]
}

Resultado (código do participante):
{
    "codigo":3
}
##### /participante/get [POST]
Parâmetros (cod_participante):
{
    "listaparticipante": [
        {
		"cod_participante": 1,
		"cod_usuario": 0,
		"cod_campus": 0,
		"nome": "",
		"telefone": 00000000,
		"dt_nascimento": "00/00/0000 00:00:00",
		"latitude": 00.00,
		"longitude": 00.00
        }
    ]
}

Resultado (dados completos de participante):
{
	"participante": [{
		"cod_participante": 1,
		"nome_participante": "Fulano de Tal",
		"cod_campus": 1,
		"nome_campus": "Serra",
		"cod_usuario": 1,
		"e_mail": "fulano@gmail.com",
		"telefone": "32323232",
		"dt_nascimento": "23/10/2016 00:00:00",
		"latitude": "-23,2424242",
		"longitude": "-40,434343"
	}]
}
#####Usuário Participante 
###### /usuarioparticipante/add [POST]
Parâmetros (e_mail, senha, cod_campus, nome, telefone, dt_nascimento, latitude, longitude):
{
    "listausuarioparticipante": [
        {
                "e_mail": "xulas@gmail.com",
                "senha": "xpto132",
		"cod_participante": 0,
		"cod_usuario": 0,
		"cod_campus": 1,
		"nome": "Cicrano de Tal",
		"telefone": "32323232",
		"dt_nascimento": "05/08/2015 06:08:39",
		"latitude": -23.2424242,
  		"longitude": -40.434343
        }
    ]
}

Resultado (código do participante):
{
    "codigo":3
}
###### /usuarioparticipante/update [POST]
Parâmetros (e_mail, senha, cod_participante, cod_usuario, cod_campus, nome, telefone, dt_nascimento, latitude, longitude):
{
    "listausuarioparticipante": [
        {
                "e_mail": "xulas@gmail.com",
                "senha": "xpto132",
		"cod_participante": 1,
		"cod_usuario": 1,
		"cod_campus": 1,
		"nome": "Cicrano de Tal",
		"telefone": "32323232",
		"dt_nascimento": "05/08/2015 06:08:39",
		"latitude": -23.2424242,
		"longitude": -40.434343
        }
    ]
}

Resultado (código do participante):
{
    "codigo":3
}
#####Participante Hobbie 
###### /participantehobbie/list [GET]
Resultado:
{
	"data": [{
		"cod_p_hobbie": 1,
		"cod_participante": 1,
		"cod_item": 1,
		"cod_status": 1
	}
}
###### /participantehobbie/add [POST]
Parâmetros (cod_participante, cod_item):
{
	"listaparticipantehobbie": [{
		"cod_p_hobbie": 0,
		"cod_participante": 1,
		"cod_item": 1,
		"cod_status": 0
        }]
}

Resultado (código do hobbie de participante):
{
    "codigo":3
}
###### /participantehobbie/delete [POST]
Parâmetros (cod_participante, cod_item):
{
	"listaparticipantehobbie": [{
		"cod_p_hobbie": 0,
		"cod_participante": 1,
		"cod_item": 1,
		"cod_status": 0
        }]
}

Resultado (código do hobbie de participante):
{
    "codigo":3
}
###### /participantehobbie/match [POST]
Parâmetros (cod_item):
{
	"listaparticipantehobbie": [{
		"cod_p_hobbie": 0,
		"cod_participante": 0,
		"cod_item": 2, 
		"cod_status": 0  
        }]
}

Resultado:
{
	"listaparticipantehobbie": [{
		"cod_p_hobbie": 1,
		"cod_participante": 25,
		"cod_item": 2,
		"cod_status": 0
	}]
}
#####Participante Ensinar 
###### /participanteensinar/list [GET]
Resultado:
{
	"data": [{
		"cod_p_ensinar": 1,
		"cod_participante": 1,
		"cod_item": 1,
		"cod_status": 1
	}]
}
###### /participanteensinar/add [POST]
Parâmetros (cod_participante, cod_item):
{
	"listparticipanteensinar": [{
		"cod_p_ensinar": 0,
		"cod_participante": 1,
		"cod_item": 1,
		"cod_status": 0
        }]
}

Resultado (código da relação participante/ensinar):
{
    "codigo":3
}
###### /participanteensinar/delete [POST]
Parâmetros (cod_participante, cod_item):
{
	"listaparticipanteensinar": [{
		"cod_p_ensinar": 0,
		"cod_participante": 1,
		"cod_item": 1,
		"cod_status": 0
        }]
}

Resultado (código da relação participante/ensinar):
{
    "codigo":3
}
###### /participanteensinar/match [POST]
Parâmetros (cod_item):
{
	"listaparticipanteensinar": [{
		"cod_p_ensinar": 0,
		"cod_participante": 0,
		"cod_item": 2, 
		"cod_status": 0  
        }]
}

Resultado:
{
	"listaparticipanteensinar": [{
		"cod_p_ensinar": 1,
		 "cod_participante": 25,
		"cod_item": 2,
		"cod_status": 0
	}]
}
#####Participante Aprender
###### /participanteaprender/list [GET]
Resultado:
{
	"data": [{
		"cod_p_aprender": 1,
		"cod_participante": 1,
		"cod_item": 1,
		"cod_status": 1
	}]
}
###### /participanteaprender/add [POST]
Parâmetros (cod_participante, cod_item):
{
	"listaparticipanteaprender": [{
		"cod_p_aprender": 0,
		"cod_participante": 1,
		"cod_item": 1,
		"cod_status": 0
        }]
}

Resultado (código da relação participante/aprender):
{
    "codigo":3
}
###### /participanteaprender/delete [POST]
Parâmetros (cod_participante, cod_item):
{
	"listparticipanteaprender": [{
		"cod_p_aprender": 0,
		"cod_participante": 1,
		"cod_item": 1,
		"cod_status": 0
        }]
}

Resultado (código da relação participante/aprender):
{
    "codigo":3
}
###### /participantehobbie/match [POST]
Parâmetros (cod_item):
{
	"listaparticipanteaprender": [{
		"cod_p_aprender": 0,
		"cod_participante": 0,
		"cod_item": 2, 
		"cod_status": 0  
        }]
}

Resultado:
{
	"listaparticipanteaprender": [{
		"cod_p_aprender": 1,
		"cod_participante": 25,
		"cod_item": 2,
		"cod_status": 1
	}]
}
#####Erro 
###### /erro/list [GET]
Resultado:
{
	"data": [{
		"cod_erro": 1,
 		"tipo": "Aquele erro básico",
		"aconteceu": "Enquanto você dormia",
  		"incidencia": 1
	}]
}
###### /erro/add [POST]
Parâmetros (tipo, aconteceu, incidencia):
{
	"listerro": [{
		"cod_erro": 0,
		"tipo": "Aquele erro",
		"aconteceu": "Naquela hora",
		"incidencia": 3
         }]
}

Resultado (código do erro):
{
    "codigo":3
}

Para teste de identação de formato JSON utilize http://jsonlint.com.

#Telas do sistema Web
###Tela Login
![Tela Login](http://i.imgur.com/4Rafuva.png)  
Ao acessar o sistema, o usuário é levado a esta tela e deverá digitar seu login (email) e senha para entrar no sistema.

###Tela de Gerenciamento de Usuário
![Tela de Grid de Usuário](http://i.imgur.com/vWtYgBJ.png)  
![Tela de Cadastro/Edição de Usuário](http://i.imgur.com/K6mRdK1.png)  
Nestas telas são exibidos na grid os usuários já cadastros e uma tela de cadastro/edição de Usuário contendo os campos de email e senha.

###Tela de Gerenciamento de Participante
![Tela de Grid de Participante](http://i.imgur.com/WyE9sEc.png)  
![Tela de Cadastro/Edição de Participante](http://i.imgur.com/NKqfOxw.png)  
Nestas telas são exibidos na grid os participantes já cadastros e uma tela de cadastro/edição de Participante contendo os campos de nome, data de nascimento, telefone, latitude, longitude, email e campus.

###Tela de Gerenciamento de NAC
![Tela de Grid de NAC](http://i.imgur.com/Z6KVGVw.png)  
![Tela de Cadastro/Edição de NAC](http://i.imgur.com/OTGICMD.png)  
Nestas telas são exibidos na grid os NACs já cadastros e uma tela de cadastro/edição de NAC contendo os campos de nome do representante, telefone, email e campus.

###Tela de Gerenciamento de Área de Atuação
![Tela de Grid de Área de Atuação](http://i.imgur.com/EY3GooY.png)  
![Tela de Cadastro/Edição de Área de Atuação](http://i.imgur.com/8xNLLAc.png)  
Nestas telas são exibidos na grid das Áreas de Atuação já cadastros e uma tela de cadastro/edição de Área de Atuação contendo os campos de nome da Área de Atuação.

###Tela de Gerenciamento de NAC e Área de Atuação
![Tela de Grid de NAC e Área de Atuação](http://i.imgur.com/hfSsnb6.png)  
![Tela de Cadastro/Edição de NAC e Área de Atuação](http://i.imgur.com/oVQw424.png)  
Nestas telas são exibidos na grid de NACs e Áreas de Atuação já cadastros e uma tela de cadastro/edição de NAC e Área de Atuação contendo os campos de nome do representante e da Área de Atuação.

###Tela de Gerenciamento de Campus
![Tela de Grid de Campus](http://i.imgur.com/cyMnCkz.png)  
![Tela de Cadastro/Edição de Campus](http://i.imgur.com/XLUAyUR.png)  
Nestas telas são exibidos na grid de Campus já cadastros e uma tela de cadastro/edição de Campus contendo o campo de nome do Campus.

###Tela de Gerenciamento de Item
![Tela de Grid de Item](http://i.imgur.com/realS9N.png)  
![Tela de Cadastro/Edição de Item](http://i.imgur.com/R7FyhOw.png)  
Nestas telas são exibidos na grid de Item já cadastros e uma tela de cadastro/edição de Item contendo o campo de nome do Item.

###Tela de Gerenciamento de Participante/Aprender
![Tela de Grid de Participante/Aprender](http://i.imgur.com/DXOXqom.png)  
![Tela de Cadastro/Edição de Participante/Aprender](http://i.imgur.com/nESoCQJ.png)  
Nestas telas são exibidos na grid de Participante/Aprender contendo uma associação de o nome do participante com o item que deseja para aprender.

###Tela de Gerenciamento de Participante/Ensinar
![Tela de Grid de Participante/Ensinar](http://i.imgur.com/I0yRgS7.png)  
![Tela de Cadastro/Edição de Participante/Ensinar](http://i.imgur.com/xyBnPDA.png)  
Nestas telas são exibidos na grid de Participante/Ensinar os registros já cadastros e uma tela de cadastro/edição de Participante/Ensinar contendo uma associação de o nome do participante com o item que deseja para ensinar.

###Tela de Gerenciamento de Participante/Hobbie
![Tela de Grid de Participante/Hobbie](http://i.imgur.com/nXYL9IE.png)  
![Tela de Cadastro/Edição de Participante/Hobbie](http://i.imgur.com/ZZ8sw4p.png)  
Nestas telas são exibidos na grid de Participante/Hobbie os registros já cadastros e uma tela de cadastro/edição de Participante/Hobbie contendo uma associação de o nome do participante com o item que deseja para hobbie.

#Modelo do banco de dados
[[http://i21.photobucket.com/albums/b295/pombo666/sistemas/diagrama_bd_sql_developer_zpselnmy8ka.png]]

#Dicionário de dados
##Tabela Campus 
- Descrição: Guardar a identificação do campus
- Observação: A tabela permite identificar o campus por sua descrição

####Coluna: cod_campus
- Descrição: Código do campus
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): PK, auto increment de passo 1

####Coluna: local
- Descrição: Descrição do nome do campus
- Tipo: Varchar
- Tamanho: 100
- Observações NOT NULL

##Tabela Item 
- Descrição: Guardar a identificação do Item
- Observação: A tabela permite identificar o item por sua descrição

####Coluna: cod_item
- Descrição: Código do item
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): PK, auto increment de passo 1

####Coluna: nome
- Descrição: Descrição do nome do item
- Tipo: Varchar
- Tamanho: 50
- Observações NOT NULL

##Tabela Status_Relacao 
- Descrição: Guardar a identificação do status da relação
- Observação: A tabela permite identificar o status da relação por sua descrição

####Coluna: cod_s_relacao
- Descrição: Código do status da relação
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): PK, auto increment de passo 1

####Coluna: nome
- Descrição: Descrição do nome do status da relação
- Tipo: Varchar
- Tamanho: 50
- Observações NOT NULL

##Tabela Area_Atuacao 
- Descrição: Guardar a identificação da área de atuação
- Observação: A tabela permite identificar a área de atuação por sua descrição

####Coluna: cod_area_atuacao
- Descrição: Código da área de atuação
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): PK, auto increment de passo 1

####Coluna: nome
- Descrição: Descrição do nome da área de atuação
- Tipo: Varchar
- Tamanho: 50
- Observações NOT NULL

##Tabela NAC_Area_Atuacao 
- Descrição: Guardar a relação entre um NAC e uma de área de atuação
- Observação: A tabela permite identificar a relação entre NAC e área de atuação por relação entre chaves estrangeiras.

####Coluna: cod_nac_area_atuacao
- Descrição: Código que identifica uma relação de NAC e área de atuação
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): PK, auto increment de passo 1

####Coluna: cod_nac
- Descrição: Código que identifica um NAC
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): FK NOT NULL

####Coluna: cod_area_atuacao
- Descrição: Código que identifica uma área de atuação
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): FK NOT NULL

##Tabela Participante_Ensinar 
- Descrição: Guardar a relação entre o que um participante deseja ensinar para alguém
- Observação: A tabela permite identificar a relação entre Participante e item por relação entre chaves estrangeiras

####Coluna: cod_p_ensinar
- Descrição: Código que identifica uma relação de Participante e item
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): PK, auto increment de passo 1

####Coluna: cod_participante
- Descrição: Código que identifica um Participante
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): FK NOT NULL

####Coluna: cod_item
- Descrição: Código que identifica um item
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): FK NOT NULL

####Coluna: cod_s_relacao
- Descrição: Código que identifica o status da relação que a entidade representa
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): FK NOT NULL

##Tabela Participante_Aprender 
- Descrição: Guardar a relação entre o que um participante deseja aprender
- Observação: A tabela permite identificar a relação entre Participante e item por relação entre chaves estrangeiras

####Coluna: cod_p_aprender
- Descrição: Código que identifica uma relação de Participante e item
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): PK, auto increment de passo 1

####Coluna: cod_participante
- Descrição: Código que identifica um Participante
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): FK NOT NULL

####Coluna: cod_item
- Descrição: Código que identifica um item
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): FK NOT NULL

####Coluna: cod_s_relacao
- Descrição: Código que identifica o status da relação que a entidade representa
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): FK NOT NULL

##Tabela Participante_hobbie
- Descrição: Guardar a relação entre o que um participante deseja ter como hobbie
- Observação: A tabela permite identificar a relação entre Participante e item por relação entre chaves estrangeiras

####Coluna: cod_p_hobbie
- Descrição: Código que identifica uma relação de Participante e item
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): PK, auto increment de passo 1

####Coluna: cod_participante
- Descrição: Código que identifica um Participante
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): FK NOT NULL

####Coluna: cod_item
- Descrição: Código que identifica um item
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): FK NOT NULL

####Coluna: cod_s_relacao
- Descrição: Código que identifica o status da relação que a entidade representa
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): FK NOT NULL

##Tabela Usuario
- Descrição: Guardar informação pertinente a um usuário que pode logar no sistema
- Observação: A tabela permite identificar quais são os usuário que podem logar no sistema

####Coluna: cod_usuario
- Descrição: Código que identifica um usuário
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): PK, auto increment de passo 1

####Coluna: e_mail
- Descrição: Descrição do email do usuário
- Tipo: Varchar
- Tamanho: 100
- Observações NOT NULL

####Coluna: senha
- Descrição: Descrição da senha do usuário
- Tipo: Varchar
- Tamanho: 50
- Observações NOT NULL

##Tabela Participante
- Descrição: Guardar a informação pertinente um participante
- Observação: A tabela permite identificar quais serão os participantes envolvidos no sistema

####Coluna: cod_participante
- Descrição: Código que identifica um participante
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): PK, auto increment de passo 1

####Coluna: cod_usuario
- Descrição: Código que identifica um usuário a que o participante está associado
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): FK NOT NULL

####Coluna: cod_campus
- Descrição: Código que identifica um campus a que o participante está associado
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações (PK/FK): FK NOT NULL

####Coluna: nome
- Descrição: Campo que armazena o nome do participante
- Tipo: Varchar
- Tamanho: 100
- Observações NOT NULL

####Coluna: telefone
- Descrição: Campo que armazena o número de telefone do participante
- Tipo: Integer
- Tamanho: Padrão Integer
- Observações NOT NULL

####Coluna: dt_nascimento
- Descrição: Campo que armazena a data de nascimento do participante
- Tipo: Datetime
- Tamanho: Padrão Datetime
- Observações NOT NULL

####Coluna: geolocalizacao
- Descrição: Campo que armazena a coordenada de onde o participante está localizado
- Tipo: GEOMETRY
- Tamanho: Padrão Geometry
- Observações NOT NULL