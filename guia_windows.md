## Guia de como usar no Windows

Primeiro, clone o repositório abrindo o powershell e digitando:

```git clone https://github.com/bruhugo/assembler16bit.git```

Antes de abrir o simulador, você precisa ter o "binário" do programa que você vai rodar no
microcontrolador. Existe um programa em assembly na pasta "examples" chamado "rotation" que você pode usar, porém você também pode escrever seus prórpios programas.

Para traduzir esse código assembly para linguagem de máquina, use o programa windows.exe deste repositório no powershell:

```./windows.exe -i examples/rotation -o output```

Isso irá gerar um arquivo chamado "output" no root do seu diretório a partir do programa "examples/rotation".

Depois, execute o arquivo lite/logisim-generic-2.7.1.jar. Para fazer isso, você precisa ter a JVM instalada no seu computador. Isso irá abrir o simulador Logisim onde o microcontrolador foi construido. Com o simulador aberto, vá até File -> Open e selecione o arquivo "lite/cpu.circ".

Para carregar o programa, entre no circuito do microcontrolador:

![selecione](./assets/logisim_cpu.png)

Então clique com o botão direito do mouse sobre o bloco instructions e selecione "Load Image":

![carregue](./assets/logisim_load.png)

Selecione o arquivo "output" gerado anteriormente.

Para iniciar a simulação, habilite o clock e ajuste a frequência para aumentar a velocidade do programa:

![carregue](./assets/logisim_enable.png)

Com isso, o programa deve começar a rodar.