#Introdução à Gerência de Qualidade
As MPS.BR GQA definem um conjunto de padrões para garantir a qualidade do software na seção de Gerência de Qualidade. Como em todas as MPS.BR, não há um exemplo direto a ser seguido, apenas diretrizes que devem ser atendidas:  
* RAP 4. Medidas são planejadas e coletadas para monitoração da execução do processo e ajustes são realizados; 
* RAP 10. (A partir do nível F) A aderência dos processos executados às descrições de processo, padrões e procedimentos é avaliada objetivamente e são tratadas as não conformidades. 
* RAP 13. Os produtos de trabalho são colocados em níveis apropriados de controle;
* RAP 14. Os produtos de trabalho são avaliados objetivamente com relação aos padrões, procedimentos e requisitos aplicáveis e são tratadas as não conformidades.  

Citando a própria MPS, "O propósito do processo Garantia da Qualidade é assegurar que os produtos de
trabalho e a execução dos processos estejam em conformidade com os planos,
procedimentos e padrões estabelecidos". Para tal, nos utilizamos de diversos testes sobre o nosso sistema.  

#Testes  
Antes de apresentar os testes em si, vamos definir alguns conceitos sobre testes.  

####O que é um teste unitário?
Um teste unitário é um teste focado apenas em um pedaço de código, geralmente uma função ou módulo. Fazendo o teste ser específico, conseguimos descobrir pequenos bugs individualmente. Estes testes devem ser pequenos e rápidos, e assim podemos utilizar vários deles para as diversas funções do sistema.  
Existem também os testes de integração (que avaliam como as partes menores funcionam em conjunto) e testes de aceitação (que avaliam a aplicação como um todo).

####O que é TDD?
TDD ou Test Driven Development é um processo de escrita e execução de testes, que visa aumentar o alcance destes sobre a aplicação e ainda obter a capacidade de descobrir bugs nos próprios testes. O processo é o seguinte:  

* Primeiro escreva o teste
* Execute todos os testes. O teste recém escrito deve falhar. Se este não falhar, ele não está testando a coisa certa
* Escreva um código mínimo que faça o teste passar
* Execute os testes novamento. O novo teste deve passar
* Escreva o teste na sua forma final
* Repita  

####O que é BDD?
BDD ou Behavior Driver Development é um conjunto de práticas para escrever testes bons. Deve ser utilizado em conjunto com TDD e métodos de teste unitário.  
Em BDD, ao invés de testarmos a implementação, nós focamos nossos testes no comportamento do código. Ou seja, ao invés de pensarmos na implementação, nós pensamos no cenário e contexto do sistema, e testamos se as funções atendem ao que é esperado desse cenário.  

##Ferramentas  
No nosso sistema, nós utilizamos as seguintes ferramentas para escrever os testes:  
* Specflow: adapta o Cucumber do java para o C#. Este framework permite que nós escrevamos cenários de acordo com a metodologia BDD, e auxilia na criação e implementação de funções que implementem os testes nessa paradigma
* NUnit: é um framework de testes unitários para a plataforma .NET. Os cenários do Specflow geram testes unitários que são implementados utilizando este framework
* Xamarin.UITest: é um framework automatizado de teste baseado no Calabash, que visa auxiliar na implementação de testes para aplicativos Android e iOS

##Principais cenários de teste
Vamos fazer aqui a descrição dos principais cenários de teste do nosso sistema. Os cenários serão apresentados de acordo com a linguagem Gherkin, utilizada pelo Cucumber e Specflow
###Testes de validação de entradas
Como nosso sistema lida com bancos de dados, nós precisamos validar qualquer dado que nos seja fornecido. Esse cenário testa se as funções que validam as entradas de dados funcionam da forma correta.  

![](http://i.imgur.com/V9IhdEs.png)

###Testes de conversão entre tipos para comunicação entre activities
Por termos um aplicativo Android, precisamos fazer comunicação entre as diversas activities constantemente. Para isso, é utilizado uma classe do Android chamada Bundle.  
No nosso caso, nós precisamos transmitir os dados de um participante entre as activities, então fizemos funções de conversão entre as classes Participante e Bundle. Esse cenário testa exatamente essas funções.  

![](http://i.imgur.com/WpSVmjP.png)

### Testes de comunicação com o Banco de Dados
Nosso aplicativo guarda os dados em um banco de dados, disponível via WebService. Logo, é preciso testar se as funções de comunicação estão gerando o resultado esperado no banco de dados, garantindo assim a integridade dos dados e execução do propósito correto do sistema, já que os matchs são feitos através de comandos SQL no banco.  

![](http://i.imgur.com/IKhNJ82.png)