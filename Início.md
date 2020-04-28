Exemplo de software em nuvem escrito em Python e Django, com integração contínua do GitHub para a plataforma Heroku com PostgreSQL e Redis. Um exemplo de calculadora foi desenvolvido para testar a infraestrutura. Para rodar uma cópia no Docker:

``
$ docker build . -t boilerplate
``

``
$ docker run -p 8000:8000 -d boilerplate
``

Ou para rodar em modo de produção do Heroku localmente (com a conta do Heroku registrada e o software entregue):

``
$ ./manage.py migrate
``

``
$ ./manage.py collectstatic --noinput
``

``
$ heroku local
``

Documentação do boilerplate e operações da API: além da disponibilidade do Swagger, o código possui comentários explicando todo o funcionamento do sistema de ponta a ponta.
