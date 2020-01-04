# DOCKER

Docker é uma plataforma aberta que facilita o desenvolvimento de aplicações, seja web ou mobile. Usando Docker, o desenvolvedor pode gerenciar a infraestrutura do projeto, melhorando o processo de criação e manutenção, disponibilizando na nuvem ambientes prontos que aumentam a produtividade (2017, Gomes).

 Com ambientes isolados (como verdadeiros containers) de desenvolvimento não é preciso mais a criação de máquinas virtuais, assim a execução pode ser realizada em  qualquer sistema operacional que possua Docker sem a necessidade de configuração manual do ambiente para expor  aplicação para uso propriamente dito. Aplicações Dockers aceitam parâmetros para que rodem de maneira diferente em determinados ambientes, por exemplo: o container pode conectar a um banco de dados de testes, mas em outro momento é conectado ao banco de produção graças a alteração de parâmetros.

Nesse contexto o Docker foi utilizado para separar serviços, como o MySQL, NGINX e Laravel, cada um separado para melhor manipular os containers individualmente, como subir e derrubar ou acessar os ambientes. Foi utilizado um repositório de código aberto do Daniel Nogueira que agilizou o processo de desenvolvimento (consultar referências).
