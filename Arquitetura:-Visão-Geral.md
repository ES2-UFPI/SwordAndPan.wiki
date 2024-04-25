# Visão Geral
![Módulos drawio](https://github.com/ES2-UFPI/SwordAndPan/assets/108641644/0d605a80-525d-46a0-b04a-d202e032347d)

Camada gráfica:
Esta camada abrange todos os elementos visuais e efeitos que apresentam ao usuário o que está ocorrendo no jogo. Inclui-se aqui qualquer ação que resulte em uma mudança perceptível no estado do jogo, excluindo ações que apenas alteram variáveis no código (por exemplo, ao adquirir um item, não ocorre uma comunicação direta com esta camada).

Camada lógica:
Nesta camada, ocorrem as interações entre os objetos do jogo. Por exemplo, a classe Jogador estaria localizada nesta camada, e seus métodos interagiriam com outros objetos dentro dessa mesma camada.

Camada de dados:
Nesta camada, são armazenadas as informações que não estão diretamente associadas aos objetos, como o número de horas jogadas, ou que são carregadas a partir de um arquivo de salvamento. Essas informações são então transmitidas para a camada lógica conforme necessário.