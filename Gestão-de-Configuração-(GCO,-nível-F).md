#Metodologia (AP 2.1, RAP 2, 3, 4)

##Introdução

Como vemos na disciplina de Engenharia de Software, é necessário criar uma gerência de configuração, já que estamos preocupados em entregar o software correto e com as modificações corretas. E a Gerência de configuração está preocupada com as políticas, os procedimentos e as ferramentas utilizadas para gerenciar as mudanças de um software.  Essa possui as seguintes atividades, que estão melhores detalhadas em [Material de Aula - Professor Paulo](https://sway.com/uWNbW7DXaAfVcCyf) e [Ian Sommerville - SOFTWARE ENGINEERING - 9ª ed.](https://www.dropbox.com/s/1oas0qzl8gl3hgg/Ian%20Sommerville-Software%20engineering-Pearson%20%20%282011%29.pdf?dl=0)

_Controle de mudanças (Change Management)_:monitorar as  mudanças no software por consumidores ou desenvolvedores e avaliar se serão implementadas, levando em consideração custo e impacto.

_Controle de versão (Version Management)_: monitorar as mudanças dos componentes do software e assegurar que essas não interfiram no funcionamento de outros componentes;

_Construção do Sistema (System Building)_ : processo de criação do executável do sistema;

_Gestão de Releases (Release management)_: processo preparar o software para entrega ao usuário final.

![config_management](https://eus-www.sway-cdn.com/s/uWNbW7DXaAfVcCyf/images/lCcjkpTyPPyrq2?quality=691&allowAnimation=true)

Atualmente para versionar o código e armazenar a codificação dos projetos estamos utilizando o GitHub. E uma política para o gerenciamento dos repositórios é necessária. E é isto que este documento define, uma política para versionamento e administração dos repositórios utilizando o github. Logo, nesse documento serão tratados assuntos como: que branches criar, quando criar, como interagir entre as branches, qual mesclar e quando, dentre outras coisas.

Caso não entenda algum dos termos utilizados nesse documento, só procurar os conceitos na sessão glossário, no final do documento.

##Sobre o git

Se você é novo usando o git, ou precisa de mais informações sobre a forma como o git funciona, você pode ir ao site oficial para buscar informação, bem como buscar por downloads, e ver a documentação.

Um ótimo meio de aprender sobre o git é ler os três primeiros capítulos do livro Pro Git. Você pode encontra-lo no próprio site do git na versão em inglês, ou em português (recomendo que leia em inglês). A leitura desse livro é bem natural, e o autor não perde tempo falando de coisas que você provavelmente nunca irá usar. Apesar de que o livro não representa todo o conhecimento sobre o git, é claro.

Uma outra fonte muito boa são os tutoriais de git da Atlassian (empresa que desenvolve o Bitbucket). Além de informações sobre o funciomento do git, ele recomenda uma série de dinâmicas de trabalho (workflows) que podem ser utilizadas no desenvolvimento de software.

##Dinâmicas de trabalho

Para definir uma política de versionamento, precisamos conhecer quais são as formas usuais de se trabalhar com o git. Como já foi citado na seção anterior, a Atlassian recomenda uma série de dinâmicas de trabalho para o uso do git. E são em algumas dessas dinâmicas que iremos basear a nossa politica de trabalho. Para ter ideia, a seguir está um pequeno resumo de algumas das dinâmicas.

###Centralizado

Aqui, a equipe centraliza todo o seu trabalho em um único repositório e um único branch desse repositório (master). É bom para equipes que estão iniciando com o uso do git ou nunca usaram um versionador antes. Porém é muito simples e limitada.

###Branch de funcionalidade

Aperfeiçoa um pouco a dinâmica centralizada acrescentando flexibilidade. Nessa dinâmica, há o branch principal (master) que detém a estória oficial do projeto. Quando uma nova funcionalidade for iniciada, uma nova branch deve ser criada na ponta de master.

Assim, as pessoas que vão trabalhar nessa funcionalidade, poderão trabalhar independentemente dos outros, e sem se preocupar em atrapalhar o funcionamento do projeto principal.
Essa dinâmica pode ser utilizada junto com a dinâmica de Pull Request para que haja maior controle do repositório.

###Gitflow

O Gitflow define um modelo voltado para as releases do projeto. Ele se baseia no trabalho de Vincent Driessen originalmente postado no seu blog, porém com algumas modificações por parte da Atlassian. Enquanto ele é um pouco mais complicado que a dinâmica de Branches de Funcionalidade, ele é bom para gerenciar grandes projetos.

Nessa dinâmica, há categorias especias para cada branch. Essas categorias de branch tem significados especiais e, apenas para enumerar aqui, elas são: branch principal (master), branch de desenvolvimento, branches de releases, de funcionalidades e de reparos. Como é possível notar, essas novas branches adicionam uma certa complexidade. E por isso é normalmente usada com equipes mais experientes e projetos mais robustos.

###Forking

Nessa dinâmica, ao invés de todo o código do projeto estar centralizado em um único repositório, cada contribuidor tem o seu repositório. Sendo que existe um repositório oficial que está em posse dos mantenedores oficiais do projeto.
Essa dinâmica combina muito com projetos open source, pois enquanto mantém o controle da versão oficial é possível aceitar contribuições de várias partes.

###Pull Request

Esse workflow existe para ser combinado com alguns dos outros já citados. Ele apenas especifíca que novas contribuições podem (ou talvez devam) ser integradas ao projeto usando pull requests. Por exemplo, João criou uma branch, no repositório de seu projeto, para desenvolver uma nova funcionalidade. Ao terminar a funcionalidade, ele criará uma pull request solicitando que as suas mudanças sejam revistas e então integradas ao projeto oficial quando forem aceitas.

As pull request também são um ótimo meio de discutir sobre o código, já que referenciam mudanças específicas no projeto. A equipe pode então discutir a contribuição de João e, se necessário, fazer mudanças ao código. E somente quando tudo estiver correto, a pull request será aceita, sendo feito, então, um merge da branch de João à branch master.

##Política de trabalho

Escolhemos adotar a política de Branchs de funcionalidade, visto que cada membro trabalha em uma funcionalidade diferente de forma independente durante o desenvolvimento do sistema.  
Cada membro do projeto terá sua própria branch de trabalho, que será integrada ao branch principal ao fim do seu desenvolvimento (mais detalhes adiante).  
Também vamos utilizar Pull Requests para controlar a revisão de cada funcionalidade antes de integrá-la ao branch master. Em vez de dividir o versionamento em Sprints, vamos dividir em releases, sendo que cada release corresponde a uma entrega do trabalho:  
* Entrega 1 -> v1.1
* Entrega 2 -> v1.2

E assim sucessivamente.

Os usuários desenvolvem as funcionalidades em suas branchs, que são atualizadas constantemente.  
À cada commit realizado em qualquer branch, o sistema  de CI (integração contínua) AppVeyor executa o processo de build e envia uma notificação via Slack para todos os membros do projeto, informando o status da build (completed, failed).  
Ao finalizar a linha de trabalho de uma branch, é feito um Pull Request no GitHub, solicitando o merge da branch de funcionalidade com a branch master. Tal merge deve ser autorizado pelo admnistrador do sistema, e só é possível se a branch de funcionalidade estiver com um estado de build completed no AppVeyor.

![Diagrama exemplificando o sistema de gerência](http://i.imgur.com/2xi5kDG.png)


##Glossário

![glossario](https://eus-www.sway-cdn.com/s/uWNbW7DXaAfVcCyf/images/Ar94vjEpUysOxQ?quality=693&allowAnimation=true)

#Arquitetura (AP 2.1, RAP 8, 10)

Como ferramentas utilizamos um repositório no GitHub, para que todos os membros da equipe tenham acesso ao código, e também para mantermos um controle de versionamento.  
Integrado ao GitHub usamos a ferramenta de integração continua voltada para sistemas Microsoft conhecida como AppVeyor. A escolha deste sistema se deu devido a problemas com o travis, pois para a build do projeto havia a necessidade de componentes específicos de um sistema microsoft, logo para evitar problemas utilizamos uma ferramenta voltada a este sistema.  
Para comunicação da equipe utilizamos o Slack um sistema de mensagens que está integrado ao AppVeyor da solução, sendo assim, atualizações no repositório que gerem build, como commit, merge e pull request, geram uma mensagem de notificação que é enviada a todos os componentes da equipe, informando o status (completed ou failed) e também qual alteração foi feita.

