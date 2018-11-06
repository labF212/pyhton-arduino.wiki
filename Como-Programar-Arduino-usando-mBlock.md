1. Abrir o IDE do makeblock online: [https://ide.makeblock.com/#/](https://ide.makeblock.com/#/).
2. Escolher o idioma no separador **Language**: **English**
3. Em <i>Devices</i> remover o **Codey** pressionado na cruz. Adicionar o **Arduino Uno** no separador _Devices_ . Também é possível programar o **Arduino Mega**.
4. Para programar "basta" arrastar os blocos para a zona de programação. Para visualizar o código produzido (traduzido) em Arduino pressionar **</>**. 
5. Para carregar ficheiros do computador para o **mBlock**, faça _Open From Your Computer_. Pode usar o exemplo: [abelha.mblock](https://github.com/labF212/pyhton-arduino/raw/master/abelha%20(3)%20(7)%20(1)%20(3)%20(1)%20(1)%20(3).mblock)
6. Copiar o programa feito, seleccionado o texto, transporte-o para o Arduino IDE criando um novo ficheiro **meuprograma.ino**. Enviar o ficheiro para o Arduino. Neste momento é a única solução para quem usa Linux, visto ainda não existir driver. Verificar se a porta de ligação é a correcta, se o hardware é o Arduino Uno. Depois verifique se o arduino está a enviar mensagens na porta série (Ferramentas --> Monitor Série). Configure a velocidade para 115200 baud.


![Exemplo de Programação](https://github.com/labF212/pyhton-arduino/raw/master/mBlock%20-%20Chromium_003.png)
