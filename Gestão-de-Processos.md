##Introdução
Processo de software é um conjunto de atividades relacionadas que guiam a produção de um software (Sommerville). Essas atividades envolvem a produção de um software do zero em linguagens conhecidas, mas não necessariamente ocorrem sempre dessa forma. Novos softwares podem ser criados à partir de outros softwares já existentes.  
Segundo Sommerville, existem diversos tipos de processo de software, mas todos eles envolvem quatro atividades fundamentais:

* Especificação: as funcionalidades e limites do software devem ser definidos
* Design e implementação: O software que atende às especificações deve ser produzido
* Validação: O software deve ser validado para garantir que este faz o que o cliente solicitou
* Evolução: O software evolui para atender as necessidades do cliente.  

Processos de software são complexos e, como qualquer atividade intelectual, dependem de decisoes e julgamentos feitos por pessoas. Logo, não existe um processo ideal, e sim a necessidade de adaptar o processo para obter os melhores resultados de acordo com o contexto.  

##Modelos de processo de software

Os modelos de software são nada mais que abstrações do processo que são utilizadas para explicar diferentes caminhos para o desenvolvimento de software. São diretivas que devem ser adaptadas para o contexto do projeto.

###Modelo em cascata
O modelo em cascata foi o primeiro dos modelos de software, derivado de processos genéricos da engenharia. Neste modelo, a produção do software é dividida em várias etapas, que são executadas por completo e de forma consecutiva.  
As principais etapas do modelo em cascata sao:
* Análise de requisitos  
* Design do software
* Implementação e testes unitários
* Integração e testes de sistema
* Operação e manutenção

Em princípio, cada etapa deve ser iniciada apenas quando a etapa for concluída. O resultado de cada etapa são documentos que devem ser aprovados. Na prática, essas etapas acabam se sobrepondo, e cada fase fornece informações para a fase seguinte.  
Esse modelo é melhor utilizado quando se tem um bom conhecimento dos requisitos, e estes não mudam drasticamente ao longo processo, caso contrário os problemas de uma etapa podem causar problemas significativos para as etapas seguinte e gerar grande quantidade de retrabalho.

###Modelo Incremental

O modelo incremental consiste em apresentar um projeto inicial, seguido então de melhorias neste projeto que são entregues ao cliente pouco a pouco em várias versões do software. As fases de especificação, desenvolvimento e validação são intercaladas nessas pequenas entregas, gerando feedbacks rápidos ao longo das atividades.  
Esse modelo de software representa melhor a maneira como as pessoas resolvem problemas, e é uma parte fundamental do processo de desenvolvimento ágil.  
Cada fase do projeto inclui uma das funcionalidades solicitadas pelo cliente, e assim o cliente consegue avaliar o sistema desde o início de sua produção, dando feedback ao longo do processo. Assim, os custos para acomodar mudanças solicitadas pelo cliente são reduzidos, e ainda podem ser feitas pequenas entregas de funcionalidades que já servem de algo para o cliente mesmo com o software incompleto.  
Os maiores problemas do modelo incremental são:
* Geração de documentos: como são feitas várias pequenas entregas, perde-se mais tempo gerando documentos para cada uma delas, o que não é custo-efetivo
* A estrutura do software se degrada conforme novos incrementos vão sendo adicionados, e se não forem gastos tempo e recursos para refatorar o software, fica cada vez mais difícil acrescentar novas mudanças.  

###Modelo Orientado a reuso
