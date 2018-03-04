Bem-Vindo a wiki do projeto MimAcher! Aqui você encontra informações sobre o projeto, documentação, políticas e entidades envolvidas. Qualquer duvida só seguir o sumário.

# Sumário:

1. [Home](https://github.com/gmatozinho/MimAcher/wiki)  
  
2. [Banco de dados para Testes](https://github.com/gmatozinho/MimAcher/wiki/Banco-de-Dados:-Postgres-e-SQL-Server)  
 2.1. [Introdução e motivação](https://github.com/gmatozinho/MimAcher/wiki/Banco-de-Dados:-Postgres-e-SQL-Server#introdu%C3%A7%C3%A3o-e-motiva%C3%A7%C3%A3o)  
 2.2. [Mini-Mundo](https://github.com/gmatozinho/MimAcher/wiki/Banco-de-Dados:-Postgres-e-SQL-Server#mini-mundo)  
 2.3. [Interface](https://github.com/gmatozinho/MimAcher/wiki/Banco-de-Dados:-Postgres-e-SQL-Server#interface)  
 2.4. [Modelo Conceitual](https://github.com/gmatozinho/MimAcher/wiki/Banco-de-Dados:-Postgres-e-SQL-Server#modelo-conceitual)  
 2.5. [Decisões de projeto](https://github.com/gmatozinho/MimAcher/wiki/Banco-de-Dados:-Postgres-e-SQL-Server#decis%C3%B5es-de-projeto)  
 2.6. [Descrição dos dados](https://github.com/gmatozinho/MimAcher/wiki/Banco-de-Dados:-Postgres-e-SQL-Server#descri%C3%A7%C3%A3o-dos-dados)    
 2.7. [Modelo Lógico](https://github.com/gmatozinho/MimAcher/wiki/Banco-de-Dados:-Postgres-e-SQL-Server#modelo-l%C3%B3gico)  
 2.8. [Modelo Físico](https://github.com/gmatozinho/MimAcher/wiki/Banco-de-Dados:-Postgres-e-SQL-Server#modelo-f%C3%ADsico)  
 2.9. [Insert Aplicado nas Tabelas do Banco de Dados](https://github.com/gmatozinho/MimAcher/wiki/Banco-de-Dados:-Postgres-e-SQL-Server#insert-aplicado-nas-tabelas-do-banco-de-dados)    
 2.10. [Tabelas e Principais consultas](https://github.com/gmatozinho/MimAcher/wiki/Banco-de-Dados:-Postgres-e-SQL-Server#tabelas-e-principais-consultas)  
 2.11. [Dificuldades encontradas](https://github.com/gmatozinho/MimAcher/wiki/Banco-de-Dados:-Postgres-e-SQL-Server#dificuldades-encontradas)  

3. [Gerência de Qualidade (GQA, Nível F)](https://github.com/gmatozinho/MimAcher/wiki/Ger%C3%AAncia-de-Qualidade-(GQA,-N%C3%ADvel-F))  
 3.1. [Introdução à Gerência de Qualidade](https://github.com/gmatozinho/MimAcher/wiki/Ger%C3%AAncia-de-Qualidade-(GQA,-N%C3%ADvel-F)#introdu%C3%A7%C3%A3o-%C3%A0-ger%C3%AAncia-de-qualidade)    
 3.2. [Testes](https://github.com/gmatozinho/MimAcher/wiki/Ger%C3%AAncia-de-Qualidade-(GQA,-N%C3%ADvel-F)#testes)  
 3.2. [Qualidade de código](https://github.com/gmatozinho/MimAcher/wiki/Ger%C3%AAncia-de-Qualidade-(GQA,-N%C3%ADvel-F)#qualidade-de-c%C3%B3digo)    

4. [Gerência de Riscos](https://github.com/gmatozinho/MimAcher/wiki/Ger%C3%AAncia-de-Riscos)  

5. [Gestão de Configuração (GCO, nível F)](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F))  
 5.1. [Metodologia](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#metodologia-ap-21-rap-2-3-4)  
 5.1. 1. [Introdução](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#introdu%C3%A7%C3%A3o)  
 5.1. 2. [Sobre o git](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#sobre-o-git)  
 5.1. 3. [Dinâmicas de trabalho](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#din%C3%A2micas-de-trabalho)  
 5.1. 3. 1. [Centralizado](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#centralizado)  
 5.1. 3. 2. [Branch de funcionalidade](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#branch-de-funcionalidade)  
 5.1. 3. 3. [Gitflow](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#gitflow)  
 5.1. 3. 4. [Forking](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#forking)  
 5.1. 3. 5. [Pull Request](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#pull-request)  
 5.1. 4. [Política de trabalho](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#pol%C3%ADtica-de-trabalho)    
 5.1. 4. 1. [Descentralizado, mas centralizado](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#descentralizado-mas-centralizado)  
 5.1. 4. 2. [Os principais ramos](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#os-principais-ramos)  
 5.1. 4. 3. [Ramos de apoio](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#ramos-de-apoio)   
 5.1. 4. 3. 1. [Ramos de Funcionalidade](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#ramos-de-funcionalidade)  
 5.1. 4. 3. 2. [Ramos de Lançamento](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#ramos-de-lan%C3%A7amento)  
 5.1. 4. 3. 3. [Ramos de Correção](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#ramos-de-corre%C3%A7%C3%A3o)  
 5.1. 4. 4. [Utilidade](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#utilidade)  
 5.1. 5. [Resumo](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#resumo)  
 5.2. [Arquitetura](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Configura%C3%A7%C3%A3o-(GCO,-n%C3%ADvel-F)#arquitetura)  
 
6. [Gestão de Processos](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Processos)   
 6.1. [Introdução](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Processos#introdu%C3%A7%C3%A3o)  
 6.2. [Modelos de processo de software](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Processos#modelos-de-processo-de-software)  
 6.3. [Nossas escolhas](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Processos#nossas-escolhas)    
  
7. [Gestão de Projetos](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Projetos)    
 7.1. [Introdução](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Projetos-(GPR,-N%C3%8DVEL-G)#introdu%C3%A7%C3%A3o)   
 7.2. [Metodologia](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Projetos-(GPR,-N%C3%8DVEL-G)#metodologia)  
 7.3. [Objetivos](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Projetos-(GPR,-N%C3%8DVEL-G)#objetivos)    
       
8. [Gestão de Requisitos (GRE, nível G)](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G))    
 8.1. [Apresentação das necessidades do projeto ](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#apresenta%C3%A7%C3%A3o-das-necessidades-do-projeto-ap-31-rap-15-16)  
 8.1. 1. [MPS.Br](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#mpsbr)  
 8.1. 2. [Introdução](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#introdu%C3%A7%C3%A3o)  
 8.1. 3. [Mini mundo](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#mini-mundo)  
 8.1. 4. [NAC](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#nac)  
 8.2. [Especificação dos requisitos](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#especifica%C3%A7%C3%A3o-dos-requisitos)  
 8.2. 1. [Requisitos Funcionais](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#requisitos-funcionais)  
 8.2. 2. [Regras de Negócio](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#regras-de-neg%C3%B3cio)  
 8.2. 3. [Requisitos Não Funcionais](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#requisitos-n%C3%A3o-funcionais)  
 8.3. [Diagramas para exemplificar o domínio](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#diagramas-para-exemplificar-o-dom%C3%ADnio)  
 8.3. 1. [Diagrama de Classe](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#diagrama-de-classe)  
 8.3. 2. [Diagramas de Casos de uso](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#diagramas-de-casos-de-uso)  
 8.4. [Rastreabilidade de requisitos](https://github.com/gmatozinho/MimAcher/wiki/Gest%C3%A3o-de-Requisitos-(GRE,-n%C3%ADvel-G)#rastreabilidade-de-requisitos)  
  
9. [Projeto Detalhado - Mobile](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado-(Mobile))   
 9.1. [Definição da arquitetura de software](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado-(Mobile)#defini%C3%A7%C3%A3o-da-arquitetura-de-software)    
 9.1. 1. [Diagramas para exemplificar a solução](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado-(Mobile)#diagramas-para-exemplificar-a-solu%C3%A7%C3%A3o)  
 9.1. 1. 1. [Diagrama de Projeto de Domínio](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado-(Mobile)#diagrama-de-projeto-de-dom%C3%ADnio)    
 9.1. 1. 2. [Diagrama de Projeto de Visão](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado-(Mobile)#diagrama-de-projeto-de-vis%C3%A3o)         
 9.1. 1. 3. [Diagrama 1 - Participante com Perfil cadastrado](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado-(Mobile)#diagrama-1---participante-com-perfil-cadastrado)  
 9.1. 1. 4. [Diagrama 2 - Participante sem Perfil cadastrado](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado-(Mobile)#diagrama-2---participante-sem-perfil-cadastrado)  
 9.1. 1. 5. [Diagrama 3 - NAC cadastrado](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado-(Mobile)#diagrama-3---nac-cadastrado)  
 9.1. 1. 6. [Diagrama 4 - Combinações de Alunos](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado-(Mobile)#diagrama-4---combina%C3%A7%C3%B5es-de-alunos)  
 9.1. 1. 7. [Diagrama 5 - Relação de NACs](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado-(Mobile)#diagrama-5---rela%C3%A7%C3%A3o-de-nacs)        
 9.2. [Descrição das tecnologias utilizadas](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado-(Mobile)#descri%C3%A7%C3%A3o-das-tecnologias-utilizadas)  
 9.3. [Telas do sistema](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado-(Mobile)#telas-do-sistema)    
 9.4. [Modelo do banco de dados](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado-(Mobile)#modelo-do-banco-de-dados)   

10. [Projeto Detalhado (Web)](https://github.com/gmatozinho/MimAcher/wiki/Projeto-Detalhado-(Web))    

11. [Telas Mobile](https://github.com/gmatozinho/MimAcher/wiki/Telas-Mobile)    
 11.1. [Telas v1.0](https://github.com/gmatozinho/MimAcher/wiki/Telas-Mobile#telas-v10)  
 11.2. [Telas v2.0](https://github.com/gmatozinho/MimAcher/wiki/Telas-Mobile#telas-v20)  
 11.3. [Telas v3.0 (Final)](https://github.com/gmatozinho/MimAcher/wiki/Telas-Mobile#telas-v30-final)  
     
11. [Value Proposition](https://github.com/gmatozinho/MimAcher/wiki/Value-Proposition)     

# Material de Apoio:
## Interface/Metódos de Activity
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

### Icones e Paleta de Cores
[Material Icons](https://design.google.com/icons/)    
[Material Colors](https://material.google.com/style/color.html#)  

## Teste
[Intro to Xamarin.UItest](https://developer.xamarin.com/guides/testcloud/uitest/intro-to-uitest/)  
[Getting Started - SpecFlow](http://www.specflow.org/getting-started/)  
[First Steps - SpecFlow](http://www.specflow.org/guidance/first-steps/)     

## Git
[Politica Versionamento - LEDS](https://docs.google.com/document/d/1pK-mHVPaQ5UowujS13bHBMRMVQ0ydXvl1aH7N_c5hm8/pub)  

# Diagramas

[Diagramas Diversos do Projeto](https://www.dropbox.com/sh/70fonh3mgom9fr0/AADwKmyEXigbYOdpaloAlv9aa?dl=0)

# Referências:

SANTOS, P. S. Gerência de Configuração. Disponível em:< https://sway.com/uWNbW7DXaAfVcCyf >. Acesso em: 20 de out. 2016.

SOMERVILLE, I. Software Enginnering. 9ª. Pearson, 2010. 792 p.  