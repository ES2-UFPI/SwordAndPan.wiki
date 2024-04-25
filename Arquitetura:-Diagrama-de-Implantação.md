# Diagrama de Implantação
![Untitled Diagram drawio](https://github.com/ES2-UFPI/SwordAndPan/assets/80289809/903ef2c4-b870-4248-a9d0-a3f112918555)
* **Sword and Pan:** É construído na engine Unity, receberá a entrada do usuário e por meio de funções, calcula a lógica do jogo. Para mostrar o jogo ao usuário, interage com os drivers do Sistema Operacional, que envia para o dispositivo do usuário. Funções de salvar progresso do jogo, salvar horas jogadas, entre outras, também interagem com o Sistema Operacional.
* **Sistema Operacional:** Salva os dados do jogo, assim como serve de intermediário entre o usuário e a engine.
* **Dispositivos do Usuário:** Como o usuário irá interagir com o jogo, assim como recebe feedback. Exemplos: Monitor, mouse, teclado, controle, headphones.