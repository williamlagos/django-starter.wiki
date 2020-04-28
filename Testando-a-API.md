A documentação fica visível na API em http://127.0.0.1:8000/swagger ou https://nomedoapp.herokuapp.com/swagger. Lá é possível verificar cada endpoint do sistema, a listar:

* **/operations/** - Endpoint responsável pela criação e recuperação de operações da calculadora; uso do método GET para conseguir o histórico das operações, e POST para a criação de uma nova operação (com o corpo **{"operation_type": "sum", "values": [8.0, 8.0]}**, por exemplo).
* **/health/** - Endpoint responsável por verificação de funcionamento do sistema; uso do método GET para conseguir o resultado da API.
* **/users/** - Endpoint de manipulação de usuários para uso da API

É possível também utilizar o sistema através da própria interface do Django REST Framework, acessando os endpoints diretamente pelo navegador web.