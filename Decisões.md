## Padrão Arquitetural – Microserviços

Uma vez que a ideia é realizar a comercialização do sistema como SAAS (Software as a Service), fica clara a necessidade de criar um sistema que seja facilmente escalado. Um outro fator importante é que por tratar-se de um sistema crítico, pois podem haver emergências onde a falha do sistema pode atrasar o atendimento e colocar a vida de pessoas em risco, o sistema precisa ter alta disponibilidade.
	Por isto, o padrão arquitetural escolhido foi Microserviços, pois permite que o sistema possua uma facilidade para escalar e seja altamente disponível.

## Microserviços - Backend

Para a criação dos microserviços será utilizado .Net 5. A escolha é baseada no prévio conhecimento da equipe com a linguagem, assim visando uma melhor qualidade de entregas e produtividade.

## Single Page Application – Frontend

Para o desenvolvimento do frontend será utilizado a biblioteca REACT. A decisão por react é devido o prévio conhecimento do time com a tecnologia e com isto ganhar produtividade. Porém, é importante ressaltar que para facilitar a integração de novos desenvolvedores caso necessário, será utilizado o react em conjunto com o typescript, para assim facilitar a contratação de desenvolvedores frontend do mundo Angular.

## Aplicativo - Frontend
Para desenvolvimento do aplicativo, será utilizado o Flutter. A escolha é devida à baixa curva de aprendizagem da tecnologia, além disto, o fato de flutter ser um cross platform, permite que com apenas um código exista versões Android e IOS, principais sistemas operacionais de dispositivos móveis atualmente. No futuro também, com a evolução do flutter desktop e web, pode até mesmo ser avaliado a desativação do frontend em React, mantendo assim apenas uma base de código para todo o frontend.

## Estratégia de Integração – Event Bus

Em um sistema baseado em microserviços os serviços necessitam trocar informações o tempo todo. Para facilitar as tratativas de erros e o armazenamento das mensagens com problemas, será realizada a utilização de um Event Bus. Assim, cada serviço poderá prover informações em um tópico onde os interessados em receber estas mensagens farão a subscrição neste tópico, para receber a mensagem e seguir o seu processamento.
	Para a criação do Event Bus, foi elencado o RabbitMQ, devido ao fato de já existir um prévio conhecimento da equipe com a criação e manutenção das filas e tópicos necessários para o sistema.

## Estratégia de Logs – Elastic

Em um sistema baseado em microserviços é extremamente importante que a sustentação seja ágil, para identificar e resolver problemas. Por isto, será realizado o armazenamento do log no Elastic, para facilitar e organizar os logs.
	
## Service Discovery

Com a implantação dos microserviços, ao realizar o escalonamento, será necessário que um Service Discovery encontre-se este novo serviço e repasse o mesmo para a aplicação de rotas. Assim, sempre que um novo serviço for adicionado o Service Discovery permitirá a atualização do API Gateway, para que o API Gateway faça o balanceamento entre os serviços disponíveis.

## Rotas – API Gateway

Em um sistema baseado em microserviços, muitas rotas necessitarão ser acionadas, assim, para facilitar e centralizar o acesso aos microserviços será utilizado um API Gateway. Devido o prévio conhecimento da equipe e a facilidade para integrar com sistemas de autenticação, autorização e com outras ferramentas que facilitam a organização, o API Gateway escolhido foi o KrakenD
	Será também utilizado o Haproxy para fazer o balanceamento de carga do frontend, permitindo assim que o frontend também seja escalado.

## DEVOPS
Para facilitar a implantação dos sistemas, será utilizado práticas de DEVOPS para garantir entregas de qualidade. Sendo assim, fica definido que será necessária a implantação de CI/CD, Continuous Integration e Continuous Deployment. Por isto, serão utilizados:
•	Versionamento de Código – Github
•	Qualidade de Código – TDD (Test Driven Development)
•	Estratégia de Deploy – Build Once, Deploy Many
•	Estratégia de Entrega – Container Docker
•	Esteiras de Publicação – Azure DEVOPS e Azure APPCenter

## Autenticação e Autorização

Para autenticação e autorização será utilizado a tecnologia JWT, em um micro serviço desacoplado denominado AuthService os novos cadastros serão realizados, assim, será utilizado o KrakenD para gerenciar os tokens realizar as validações.


