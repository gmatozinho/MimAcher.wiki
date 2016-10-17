Bem vindo ao wiki do projeto Mim Acher! Aqui você encontra informações sobre o projeto, documentação, políticas e entidades envolvidas. Qualquer duvida só seguir o sumário.

#Sumário:

1. [Home](https://github.com/gmatozinho/MimAcher/wiki)
1. [Gerência de Qualidade (GQA, Nível F)](https://github.com/gmatozinho/MimAcher/wiki/Ger%C3%AAncia-de-Qualidade-(GQA,-N%C3%ADvel-F))  
 2.1. [Introdução à Gerência de Qualidade](https://github.com/gmatozinho/MimAcher/wiki/Ger%C3%AAncia-de-Qualidade-(GQA,-N%C3%ADvel-F)#introdu%C3%A7%C3%A3o-%C3%A0-ger%C3%AAncia-de-qualidade)    
 2.2. [Testes](https://github.com/gmatozinho/MimAcher/wiki/Ger%C3%AAncia-de-Qualidade-(GQA,-N%C3%ADvel-F)#testes)  
 2.2. 1. [Ferramentas](https://github.com/gmatozinho/MimAcher/wiki/Ger%C3%AAncia-de-Qualidade-(GQA,-N%C3%ADvel-F)#ferramentas)  
 2.2. 2. [Principais cenários de teste](https://github.com/gmatozinho/MimAcher/wiki/Ger%C3%AAncia-de-Qualidade-(GQA,-N%C3%ADvel-F)#principais-cen%C3%A1rios-de-teste)  
 2.2. 2. 1. [Testes de validação de entradas](https://github.com/gmatozinho/MimAcher/wiki/Ger%C3%AAncia-de-Qualidade-(GQA,-N%C3%ADvel-F)#testes-de-valida%C3%A7%C3%A3o-de-entradas)    
 2.2. 2. 2. [Testes de comunicação com o Banco de Dados](https://github.com/gmatozinho/MimAcher/wiki/Ger%C3%AAncia-de-Qualidade-(GQA,-N%C3%ADvel-F)#testes-de-comunica%C3%A7%C3%A3o-com-o-banco-de-dados)   
1. [Gestão de Configuração (GCO, nível F)](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F))  
 3.1. [Metodologia](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#metodologia-ap-21-rap-2-3-4)  
 3.1. 1. [Introdução](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#introdu%C3%A7%C3%A3o)  
 3.1. 2. [Sobre o git](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#sobre-o-git)  
 3.1. 3. [Dinâmicas de trabalho](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#din%C3%A2micas-de-trabalho)  
 3.1. 3. 1. [Centralizado](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#centralizado)  
 3.1. 3. 2. [Branch de funcionalidade](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#branch-de-funcionalidade)  
 3.1. 3. 3. [Gitflow](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#gitflow)  
 3.1. 3. 4. [Forking](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#forking)  
 3.1. 3. 5. [Pull Request](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#pull-request)  
 3.1. 4. [Política de trabalho](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#pol%C3%ADtica-de-trabalho)    
 3.1. 4. 1. [Descentralizado, mas centralizado](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#descentralizado-mas-centralizado)  
 3.1. 4. 2. [Os principais ramos](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#os-principais-ramos)  
 3.1. 4. 3. [Ramos de apoio](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#ramos-de-apoio)   
 3.1. 4. 3. 1. [Ramos de Funcionalidade](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#ramos-de-funcionalidade)  
 3.1. 4. 3. 2. [Ramos de Lançamento](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#ramos-de-lan%C3%A7amento)  
 3.1. 4. 3. 3. [Ramos de Correção](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#ramos-de-corre%C3%A7%C3%A3o)  
 3.1. 4. 4. [Utilidade](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#utilidade)  
 3.1. 5. [Resumo](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#resumo)  
 3.2. [Arquitetura](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#arquitetura-ap-21-rap-8-10)  
4. [Gestão de Requisitos (GRE, nível G)](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G))  
 4.1. [Apresentação das necessidades do projeto ](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#apresenta%C3%A7%C3%A3o-das-necessidades-do-projeto-ap-31-rap-15-16)  
 4.1. 1. [MPS.Br](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#mpsbr)  
 4.1. 2. [Introdução](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#introdu%C3%A7%C3%A3o)  
 4.1. 3. [Mini mundo](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#mini-mundo)  
 4.1. 4. [NAC](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#nac)  
 4.2. [Especificação dos requisitos](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#especifica%C3%A7%C3%A3o-dos-requisitos-ap-22-rap-11-12)  
 4.2. 1. [Requisitos Funcionais](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#requisitos-funcionais)  
 4.2. 2. [Regras de Negócio](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#regras-de-neg%C3%B3cio)  
 4.2. 3. [Requisitos Não Funcionais](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#requisitos-n%C3%A3o-funcionais)  
 4.3. [Diagramas para exemplificar o domínio](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#diagramas-para-exemplificar-o-dom%C3%ADnio)  
 4.3. 1. [Diagrama de Classe](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#diagrama-de-classe)  
 4.3. 2. [Diagramas de Casos de uso](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#diagramas-de-casos-de-uso)  
 4.4. [Rastreabilidade de requisitos](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#rastreabilidade-de-requisitos)  
5. [Projeto Detalhado](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado)   
 5.1. [Definição da arquitetura de software](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado/_edit#defini%C3%A7%C3%A3o-da-arquitetura-de-software)    
 5.1. 1. [Diagramas para exemplificar a solução](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado#diagramas-para-exemplificar-a-solu%C3%A7%C3%A3o)  
 5.1. 1. 1. [Diagrama de Projeto de Domínio](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado#diagrama-de-projeto)  
 5.1. 1. 2. [Diagrama de Projeto de Visão](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado/_edit#diagrama-de-projeto-de-vis%C3%A3o)       
 5.1. 1. 3. [Diagrama 1 - Participante com Perfil cadastrado](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado#diagrama-1---aluno-com-perfil-cadastrado)  
 5.1. 1. 4. [Diagrama 2 - Participante sem Perfil cadastrado](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado#diagrama-2---aluno-sem-perfil-cadastrado)  
 5.1. 1. 5. [Diagrama 3 - NAC cadastrado](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado#diagrama-3---nac-cadastrado)  
 5.1. 1. 6. [Diagrama 4 - Combinações de Alunos](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado#diagrama-4---combina%C3%A7%C3%B5es-de-alunos)  
 5.1. 1. 7. [Diagrama 5 - Relação de NACs](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado#diagrama-5---rela%C3%A7%C3%A3o-de-nacs)        
 5.2. [Descrição das tecnologias utilizadas](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado#descri%C3%A7%C3%A3o-das-tecnologias-utilizadas)  
 5.3. [Telas do sistema](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado#telas-do-sistema)  
 5.4. [Modelo do banco de dados](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado#modelo-do-banco-de-dados) 
6. [Telas Mobile](https://github.com/gmatozinho/MimAcher/wiki/Telas---Mobile)  
 6.1. [Telas Segunda Entrega](https://github.com/gmatozinho/MimAcher/wiki/Telas---Mobile#telas-segunda-entrega)     
7. [Value Proposition](https://github.com/gmatozinho/MimAcher/wiki/Value-Proposition)   

#Material de Apoio:
##Interface
[Getting Started- Xamarin](https://developer.xamarin.com/guides/android/getting_started/)    
[Style a button](https://developer.xamarin.com/recipes/android/resources/general/style_a_button/)    
[Tela Login](http://stacktips.com/tutorials/xamarin/android-login-screen-using-xamarin)    
[Material Theme Xamarin](https://developer.xamarin.com/guides/android/user_interface/material_theme/)    
[Material Design - Android](https://developer.android.com/training/material/index.html)    
[Action Bar - Xamarin](https://developer.xamarin.com/guides/android/user_interface/toolbar/part-1-replacing-the-action-bar/)      
[Action Bar com Menus](http://www.nullskull.com/a/10478358/actionbar-with-menus-in-android-xamarin.aspx)  
[Implement Action Bar - Examples](https://www.learn2crack.com/2014/06/android-action-bar-example.html)    
[Material Design - Dicas](https://blog.xamarin.com/add-beautiful-material-design-with-the-android-support-design-library/)  
[Custom CheckBox](http://stackoverflow.com/questions/20015463/defining-custom-checkbox-in-android)  
[AppCompactStyles - CheckBox](https://forums.xamarin.com/discussion/48815/app-compact-styles-in-checkbox)  
[SetLogo - ActionBar](http://respostas.guj.com.br/25785-colocar-imagem-logo-na-actionbar-api-level-10-)  
[FloatingActionButton](https://components.xamarin.com/gettingstarted/fab/true)  

###Icones e Paleta de Cores
[Material Icons](https://design.google.com/icons/)    
[Material Colors](https://material.google.com/style/color.html#)  

##Teste
[Intro to Xamarin.UItest](https://developer.xamarin.com/guides/testcloud/uitest/intro-to-uitest/)  
[Getting Started - SpecFlow](http://www.specflow.org/getting-started/)  
[First Steps - SpecFlow](http://www.specflow.org/guidance/first-steps/)     

##Git
[Politica Versionamento - LEDS](https://docs.google.com/document/d/1pK-mHVPaQ5UowujS13bHBMRMVQ0ydXvl1aH7N_c5hm8/pub)  

#Referências:

Paulo - [Material de Aula - Professor Paulo](https://sway.com/uWNbW7DXaAfVcCyf)  
Somerville - [Ian Sommerville - SOFTWARE ENGINEERING - 9ª ed.](https://www.dropbox.com/s/1oas0qzl8gl3hgg/Ian%20Sommerville-Software%20engineering-Pearson%20%20%282011%29.pdf?dl=0)  

#Diagramação

[Diagramas Diversos do Projeto](https://www.dropbox.com/sh/70fonh3mgom9fr0/AADwKmyEXigbYOdpaloAlv9aa?dl=0)