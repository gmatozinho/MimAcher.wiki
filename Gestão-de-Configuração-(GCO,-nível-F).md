#Metodologia (AP 2.1, RAP 2, 3, 4)

##Introdução

Como vemos na disciplina de Engenharia de Software, é necessário criar uma gerência de configuração, já que estamos preocupados em entregar o software correto e com as modificações corretas.  

Como vamos seguir as normas da [MPS.BR](http://www.softex.br/wp-content/uploads/2013/07/MPS.BR_Guia_Geral_Software_2012-c-ISBN-1.pdf), a gerência de configuração (GCO) corresponde aos resultados de atributos de processo (RAP) 2 (Existe uma política organizacional estabelecida e mantida para o processo), 3 (A execução do processo é planejada) e 4 ( A execução do processo é monitorada e ajustes são realizados). 
 
A Gerência de configuração está preocupada com as políticas, os procedimentos e as ferramentas utilizadas para gerenciar as mudanças de um software.  Essa possui as seguintes atividades, que estão melhores detalhadas em [Material de Aula - Professor Paulo](https://sway.com/uWNbW7DXaAfVcCyf) e [Ian Sommerville - SOFTWARE ENGINEERING - 9ª ed.](https://www.dropbox.com/s/1oas0qzl8gl3hgg/Ian%20Sommerville-Software%20engineering-Pearson%20%20%282011%29.pdf?dl=0)

_Controle de mudanças (Change Management)_: monitorar as  mudanças no software por consumidores ou desenvolvedores e avaliar se serão implementadas, levando em consideração custo e impacto;

_Controle de versão (Version Management)_: monitorar as mudanças dos componentes do software e assegurar que essas não interfiram no funcionamento de outros componentes;

_Construção do Sistema (System Building)_ : processo de criação do executável do sistema;

_Gestão de Releases (Release management)_: processo preparar o software para entrega ao usuário final.

![config_management](https://eus-www.sway-cdn.com/s/uWNbW7DXaAfVcCyf/images/lCcjkpTyPPyrq2?quality=691&allowAnimation=true)

Atualmente para versionar o código e armazenar a codificação dos projetos estamos utilizando o GitHub. E uma política para o gerenciamento dos repositórios é necessária. E é isto que este documento define, uma política de trabalho para desenvolvimento, versionamento e administração dos repositórios utilizando o github. Logo, nesse documento serão tratados assuntos como: que branches criar, quando criar, como interagir entre as branches, qual mesclar e quando, dentre outras coisas.

Optamos por utilizar o Git pois ele é um sistema relativamente simples e pouco custoso de usar e para códigos open source ele é gratuito. Consideramos o git também uma das melhores ferramentas do modelo, pois ele mudou a forma dos desenvolvedores mesclarem e ramificarem seu código. Que são consideradas uma das peças fundamentais do seu diário de fluxo de trabalho.

Como consequência da sua simplicidade e natureza repetitiva, ramificação e mesclagem já não são algo a temer, e essas ferramentas de controle de versão servem justamente para ajudar na ramificação/mesclagem mais do que qualquer outra coisa, e não para atrapalhar este processo.

Caso não entenda algum dos termos utilizados neste documento, é só procurar os conceitos na sessão glossário, no final do documento. Para entender melhor os conceitos utilizamos como base o material contido em: [Política de Versionamento com o Git - LEDS](https://docs.google.com/document/d/1pK-mHVPaQ5UowujS13bHBMRMVQ0ydXvl1aH7N_c5hm8/pub#h.vuatyddmwmq1).

##Sobre o git

> Se você é novo usando o git, ou precisa de mais informações sobre a forma como o git funciona, você pode ir ao [site do git](https://git-scm.com/) para buscar informação, bem como buscar por downloads, e ver a documentação.

> Um ótimo meio de aprender sobre o git é ler os três primeiros capítulos do livro [Pro Git](https://www.google.com/url?q=http://git-scm.com/book&sa=D&ust=1475017625757000&usg=AFQjCNFpMeN8pn6xuYr3NZj9VjZlJgyPvA). Você pode encontra-lo no próprio site do git na versão em inglês, ou em português (recomendo que leia em inglês). A leitura desse livro é bem natural, e o autor não perde tempo falando de coisas que você provavelmente nunca irá usar. Apesar de que o livro não representa todo o conhecimento sobre o git, é claro.

> Uma outra fonte muito boa são os [tutoriais de git da Atlassian](https://www.google.com/url?q=https://www.atlassian.com/git/&sa=D&ust=1475029330822000&usg=AFQjCNHuhHuo-onFDacwHw3xrOLvYc9kDQ) (empresa que desenvolve o Bitbucket). Além de informações sobre o funciomento do git, ele recomenda uma série de dinâmicas de trabalho (workflows) que podem ser utilizadas no desenvolvimento de software.

##Dinâmicas de trabalho

> Para definir uma política de versionamento, precisamos conhecer quais são as formas usuais de se trabalhar com o git. Como já foi citado na seção anterior, a Atlassian recomenda uma série de dinâmicas de trabalho para o uso do git. E são em algumas dessas dinâmicas que iremos basear a nossa politica de trabalho. Para ter ideia, a seguir está um pequeno resumo de algumas das dinâmicas.

###Centralizado

> Aqui, a equipe centraliza todo o seu trabalho em um único repositório e em um único branch desse repositório (master). É bom para equipes que estão iniciando com o uso do git ou nunca usaram um versionador antes. Porém é muito simples e limitada.

###Branch de funcionalidade

> Aperfeiçoa um pouco a dinâmica centralizada acrescentando flexibilidade. Nessa dinâmica, há o branch principal (master) que detém a estória oficial do projeto. Quando uma nova funcionalidade for iniciada, uma nova branch deve ser criada na ponta de master.

> Assim, as pessoas que vão trabalhar nessa funcionalidade, poderão trabalhar independentemente dos outros, e sem se preocupar em atrapalhar o funcionamento do projeto principal.
> Essa dinâmica pode ser utilizada junto com a dinâmica de Pull Request para que haja maior controle do repositório.

###Gitflow

> O Gitflow define um modelo voltado para as releases do projeto. Ele se baseia no trabalho de Vincent Driessen originalmente postado no seu blog, porém com algumas modificações por parte da Atlassian. Enquanto ele é um pouco mais complicado que a dinâmica de Branches de Funcionalidade, ele é bom para gerenciar grandes projetos.

> Nessa dinâmica, há categorias especias para cada branch. Essas categorias de branch tem significados especiais e, apenas para enumerar aqui, elas são: branch principal (master), branch de desenvolvimento, branches de releases, de funcionalidades e de reparos. Como é possível notar, essas novas branches adicionam uma certa complexidade. E por isso é normalmente usada com equipes mais experientes e projetos mais robustos.

###Forking

> Nessa dinâmica, ao invés de todo o código do projeto estar centralizado em um único repositório, cada contribuidor tem o seu repositório. Sendo que existe um repositório oficial que está em posse dos mantenedores oficiais do projeto.
> Essa dinâmica combina muito com projetos open source, pois enquanto mantém o controle da versão oficial é possível aceitar contribuições de várias partes.

###Pull Request

> Esse workflow existe para ser combinado com alguns dos outros já citados. Ele apenas especifíca que novas contribuições podem (ou talvez devam) ser integradas ao projeto usando pull requests. Por exemplo, João criou uma branch, no repositório de seu projeto, para desenvolver uma nova funcionalidade. Ao terminar a funcionalidade, ele criará uma pull request solicitando que as suas mudanças sejam revistas e então integradas ao projeto oficial quando forem aceitas.

> As pull request também são um ótimo meio de discutir sobre o código, já que referenciam mudanças específicas no projeto. A equipe pode então discutir a contribuição de João e, se necessário, fazer mudanças ao código. E somente quando tudo estiver correto, a pull request será aceita, sendo feito, então, um merge da branch de João à branch master.

##Política de trabalho

Após uma introdução apresentando alguns conceitos e motivos, vamos de cabeça para o modelo de desenvolvimento. O modelo que eu vou apresentar aqui nada mais é do que um conjunto de procedimentos que cada membro da equipe tem que seguir a fim de chegar a um processo de desenvolvimento de software gerenciado. Ele é completamente baseado no [Successful git branching model](http://nvie.com/posts/a-successful-git-branching-model/) e usa do conceito de GitFlow citado acma, nós gostamos bastante da separação e simplicidade como ele é explicado/funciona, por tanto tentaremos segui-lo da melhor forma.

###Descentralizado, mas centralizado

Na configuração de repositório que usamos e que funciona bem com este modelo de ramificação, existe apenas um repositório _"verdadeiramente"_ central. Note que este repositório é considerado o único central (desde Git é um DVCS, não existe tal coisa como um repositório central, a nível técnico). Vamos nos referir a este repositório como origin, uma vez que este nome é familiar a todos os utilizadores do Git. 

![descentralizado](http://nvie.com/img/centr-decentr@2x.png)

Cada desenvolvedor puxa e empurra na origem. Mas, além das relações push-pull centralizados, cada desenvolvedor pode também puxar alterações de outros colegas para formar sub equipes. Por exemplo, isto pode ser útil para trabalhar em conjunto com dois ou mais desenvolvedores em um novo recurso grande, antes de enviar o trabalho em andamento para origin prematuramente. Na figura acima, existem subequipes de Alice e Bob, Alice e David, e Clair e David.

Tecnicamente, isso não significa nada mais do que isso Alice definiu um controle remoto Git, com o nome bob, apontando para o repositório de Bob, e vice-versa.

###Os principais ramos 

No núcleo, o modelo de desenvolvimento é muito inspirado por modelos existentes lá fora. O repositório central detém dois ramos principais, com uma vida útil infinita:

* _master_
* _development_

O _branch_ master na origin deve ser familiar para cada usuário Git. Paralelo ao _branch_ master, existe chamado outro ramo _development_.

![development_master](http://nvie.com/img/main-branches@2x.png)

Consideramos o _origin/master_  o principal ramo onde o código fonte de HEAD sempre reflete um estado pronto de produção.

Consideramos _origin/development_ a ser o principal ramo onde o código fonte de HEAD sempre reflete um estado com as mudanças de desenvolvimento mais recente entregues para o próximo lançamento. Alguns chamariam isso de "ramificação de integração". 

Quando o código-fonte no _development_ chega a um ponto estável e está pronto para ser lançado, todas as alterações devem ser mescladas de volta para o _master_ e de alguma forma, em seguida, marcado com um número de versão. Como isto é feito em detalhe será discutido mais adiante.

Portanto, cada vez que as alterações são mescladas de volta para o _master_, esta é uma nova versão de produção por definição. Nós tendemos a ser muito rigorosos com isso, de modo que, travamos o branch _master_ para qualquer commit, sendo necessário pull request, seguido da aprovação de grande maioria dos membros da equipe e também de sucesso nos aplicativos de integração continua. Optamos por isso para buscar evitar rollback no _master_.

###Ramos de apoio 

Ao lado dos principais branchs _master_ e _development_, o nosso modelo de desenvolvimento utiliza uma variedade de ramos de apoio para auxiliar o desenvolvimento paralelo entre os membros da equipe, facilitar o rastreamento de recursos, preparar-se para versões de produção e para auxiliar na resolução rápida de problemas de produção. Ao contrário dos principais ramos, estes ramos sempre tem um tempo de vida limitado, uma vez que eles serão removidos eventualmente.

Os diferentes tipos de ramos que podem ser utilizados são:

ramos de funcionalidade
ramos de lançamento
ramos de correção

Cada um desses ramos têm um propósito específico e estão vinculados a regras estritas sobre de quais branchs eles podem se originar e quais branchs devem ser os seus destinos de mesclagem. De nenhuma maneira estes ramos são "especiais" do ponto de vista técnico. Os tipos de branchs são classificados pela forma como usa-los. Eles normalmente seguem o plano de curso do branchs mais velhos do Git. 

####Ramos de Funcionalidade

Podem se ramificar a partir de:  
_development_  
Devem mesclar de volta para:  
_development_  
Branch - convenção de nomenclatura:  
qualquer coisa, exceto  master, development, release-*, ou hotfix-*  

Ramos de funcionalidade (ou às vezes chamados de ramos tópico) são usados para desenvolver novas funcionalidades para o próximo lançamento ou para um lançamento num futuro distante. Ao iniciar o desenvolvimento de um recurso, a versão alvo em que esse recurso será incorporado pode muito bem ser desconhecida nesse ponto. A essência de um ramo de recurso é que ele existe enquanto o recurso está em desenvolvimento, mas acabará por ser mesclada de volta para _development_(para adicionar definitivamente o novo recurso para o lançamento) ou descartado (no caso de uma experiência decepcionante).

![features_branchs](http://nvie.com/img/fb@2x.png)

####Ramos de Lançamento

Podem se ramificar a partir de:  
_development_  
Devem mesclar de volta para:  
_development_ e _master_  
Branch - convenção de nomenclatura:  
release-*  

Ramos de lançamento apoiam a preparação de uma nova versão de produção. Eles permitem pequenas correções de bugs e preparação de meta-dados para um release (número da versão, construir datas, etc.). Ao fazer todo esse trabalho em um ramo de lançamento, o ramo _development_ é liberado para receber recursos para o próximo lançamento.

O momento chave para ramificar um novo ramo de lançamento a partir de _development_ é quando o desenvolvimento quase reflete o estado desejado do para um novo lançamento. Pelo menos todos os recursos que são direcionados para o próximo lançamento devem ser mesclados ao _development_ neste momento. Todos os recursos destinados aos futuros lançamentos devem esperar até depois do lançamento do momento para ser ramificado.

É exatamente no início de um ramo de lançamento que é atribuído um número de versão, não mais cedo. Até aquele momento, o ramo _development_ reflete mudanças para a "próxima versão", mas não está claro se essa "próxima versão" acabará por se tornar 0,3 ou 1,0, até que o ramo de lançamento é iniciado. Essa decisão é feita no início do ramo de lançamento e é realizado pelas regras do projeto no número da versão de colisão.

####Ramos de Correção  
Podem se ramificam a partir de:  
_master_  
Devem mesclar de volta para:  
_development_ e _master_  
Filial convenção de nomenclatura:  
hotfix-*  

![correção](http://nvie.com/img/hotfix-branches@2x.png)

Ramos de correção são muito parecidos com ramos de lançamento, já que eles também são destinados a preparar-se para uma nova versão de produção, embora não planejada. Eles surgem da necessidade de agir imediatamente após um estado indesejável de uma versão de produção. Quando um erro crítico em uma versão de produção deve ser resolvido imediatamente, um ramo correção poderá ser ramificado a partir da tag correspondente no branch _master_ que marca a versão de produção.

A essência é que o trabalho dos membros da equipe (no ramo _development_) pode continuar, enquanto outra pessoa está preparando uma solução rápida para produção.

### Utilidade
 
Um [modelo de branching](http://nvie.com/files/Git-branching-model.pdf) elegante que é fácil de compreender, permite que os membros da equipe desenvolvam um entendimento comum dos processos de ramificação e lançamento.

##Resumo

Escolhemos adotar esta politica, visto que cada membro trabalha em uma funcionalidade diferente de forma independente durante o desenvolvimento do sistema. Cada membro do projeto estará atuando em alguma branch, que será incorporada ao branch _development_ ao fim do seu desenvolvimento, para ser lançado e incorporado ao master como versão de produção.
 
Também vamos utilizar Pull Requests para controlar a revisão de cada funcionalidade antes de fazer qualquer integração entre ramos. Em vez de dividir o versionamento em Sprints, vamos dividir em releases, sendo que cada release corresponde a uma entrega do trabalho: 
 
* Entrega 1 -> v1.0
* Entrega 2 -> v2.0

E assim sucessivamente.

Os usuários desenvolvem as funcionalidades em suas branchs, que são atualizadas constantemente. À cada commit realizado em qualquer branch, o sistema  de CI (integração contínua) AppVeyor executa o processo de build e envia uma notificação via Slack para todos os membros do projeto, informando o status da build (completed, failed) e informações da respeito da compilação(no AppVeyor).  

Ao finalizar a linha de trabalho de uma branch, é feito um Pull Request no GitHub, solicitando o merge da branch usada com o seu respectivo destino. Tal merge deve ser autorizado pelo admnistrador do sistema, e só é possível se a branch de funcionalidade estiver com um estado de build **completed** no AppVeyor.

![Diagrama exemplificando o sistema de gerência](http://i.imgur.com/2xi5kDG.png)

#Arquitetura (AP 2.1, RAP 8, 10)

Como ferramentas utilizamos um repositório no GitHub, para que todos os membros da equipe tenham acesso ao código, e também para mantermos um controle de versionamento.  

Integrado ao GitHub usamos a ferramenta de integração continua voltada para sistemas Microsoft conhecida como AppVeyor. A escolha deste sistema se deu devido a problemas com o travis, pois para a build do projeto havia a necessidade de componentes específicos de um sistema microsoft, logo para evitar problemas utilizamos uma ferramenta voltada a este sistema. Esta ferramenta implementa ao nosso projeto a RAP 10 (O processo planejado para o projeto é executado).  

A RAP 8 estabelece que "A comunicação entre as partes interessadas no processo é planejada e executada de forma a garantir o seu envolvimento". Logo, para comunicação da equipe utilizamos o Slack um sistema de mensagens que está integrado ao AppVeyor da solução, sendo assim, atualizações no repositório que gerem build, como commit, merge e pull request, geram uma mensagem de notificação que é enviada a todos os componentes da equipe, informando o status (completed ou failed) e também qual alteração foi feita.

Utilizamos também o WhatsApp para comunicação e uma pasta compartilhada no dropbox para informações complementares.  

Com o lançamento da aba _Projects_ no GitHub, passamos a usar esta como um canvas para registrar e facilitar a identificação de tarefas pendentes, projetos futuros e possíveis melhorias no sistema, utilizando o sistema de Cards para ainda gerar informações sobre o andamento total dos projetos abertos.

Aliado a esta ferramenta de _Projects _, usamos os issues (problemas), já que de certa forma nossos cards são problemas que devemos resolver, aliados a este issues usamos as _labels_ (etiquetas), para registrar a qual domínio ele pertence e também utilizamos as _milestones_ (marcos), que seriam as nossas etapas. O legal destes milestones, é que podemos vincular issues neles e a medida que vamos setando o issue como closed, que indica que o problema foi resolvido, a porcentagem de conclusão do milestone aumenta, o que indica que estamos mais próximos de completar nossa etapa.

