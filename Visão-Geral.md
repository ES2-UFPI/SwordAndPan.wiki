![Módulos2 drawio](https://github.com/ES2-UFPI/SwordAndPan/assets/108641644/4f4701a9-2288-4461-a4c7-c4c1c0205147)

Camada gráfica:
Nessa camada ficam todos os efeitos responsáveis por mostrar para o usuário o que está acontecendo no jogo. Inclui-se qualquer ação que deva decorrer uma mudança de estado mas não ações que por exemplo mudem apenas uma variável no código (ex: ao obter um item, não será mandado um sinal para esta camada).

Camada lógica: 
Nessa camada é que ocorrem as interações entre os objetos do jogo. Por exemplo, uma classe Jogador ficaria nessa camada, e seus métodos interagiriam com outros objetos dessa camada.

Camada de dados:
Nessa camada ficam salvas as informações que não estão armazenadas nos objetos, como por exemplo, número de horas jogadas, ou que são carregadas através de um arquivo de salvamento. Elas serão passadas para a camada lógica conforme forem necessárias.