#Metodologia (AP 2.1, RAP 2, 3, 4)
Escolhemos adotar a política de Branchs de funcionalidade, visto que cada membro trabalha em uma funcionalidade diferente de forma independente durante o desenvolvimento do sistema.  
Cada membro do projeto terá sua própria branch de trabalho, que será integrada ao branch principal ao fim do seu desenvolvimento (mais detalhes adiante).  
Também vamos utilizar Pull Requests para controlar a revisão de cada funcionalidade antes de integrá-la ao branch master. Em vez de dividir o versionamento em Sprints, vamos dividir em releases, sendo que cada release corresponde a uma entrega do trabalho:  
* Entrega 1 -> v1.1
* Entrega 2 -> v1.2

E assim sucessivamente.

O processo de gerência inicia-se utilizando o GitHub para controle de versionamento. Os usuários desenvolvem as funcionalidades em suas branchs, que são atualizadas constantemente.  
À cada commit realizado em qualquer branch, o sistema  de CI (integração contínua) AppVeyor executa o processo de build e envia uma notificação via Slack para todos os membros do projeto, informando o status da build (completed, failed).  
Ao finalizar a linha de trabalho de uma branch, é feito um Pull Request no GitHub, solicitando o merge da branch de funcionalidade com a branch master. Tal merge deve ser autorizado pelo admnistrador do sistema, e só é possível se a branch de funcionalidade estiver com um estado de build completed no AppVeyor.

![Diagrama exemplificando o sistema de gerência](http://i.imgur.com/2xi5kDG.png)

#Arquitetura (AP 2.1, RAP 8, 10)

Como ferramentas utilizamos um repositório no GitHub, para que todos os membros da equipe tenham acesso ao código, e também para mantermos um controle de versionamento.  
Integrado ao GitHub usamos a ferramenta de integração continua voltada para sistemas Microsoft conhecida como AppVeyor. A escolha deste sistema se deu devido a problemas com o travis, pois para a build do projeto havia a necessidade de componentes específicos de um sistema microsoft, logo para evitar problemas utilizamos uma ferramenta voltada a este sistema.  
Para comunicação da equipe utilizamos o Slack um sistema de mensagens que está integrado ao AppVeyor da solução, sendo assim, atualizações no repositório que gerem build, como commit, merge e pull request, geram uma mensagem de notificação que é enviada a todos os componentes da equipe, informando o status (completed ou failed) e também qual alteração foi feita.