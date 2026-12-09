# BioDump

**Disciplina:** Elementos de Robótica

**Grupo:** Alysson Fernandes, Ian Teixeira, Jean Felipe, Laís Oliveira, Márcio Medeiros, Weslley Mattheus

Projeto de robótica desenvolvido com um **protótipo físico** do robô móvel e uma **simulação no CoppeliaSim** para coleta e descarte de resíduos em uma clínica. O projeto também inclui ferramentas de leitura do LiDAR 2D.


O BioDump percorre três pontos de coletas, a Sala 101, o Laboratório e a Sala 102, leva cargas fictícias até uma estação de expurgo e retorna à base. O descarte é representado na simulação pelo alçapão frontal da cuba.

![Modelo completo do BioDump](BioDump_v3/documentacao/BioDump_completo.png)

## Conteúdo

- [Visão geral](#visão-geral)
- [Materiais](#materiais)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Modelo 3D e simulação](#modelo-3d-e-simulação)
- [Firmware ESP32](#firmware-esp32)
- [Testes](#testes)
- [Visualizador LiDAR](#visualizador-lidar)
- [Documentação e resultados](#documentação-e-resultados)
- [Referências](#referencias)

## Visão geral

O BioDump foi concebido e desenvolvido em duas plataformas complementares:

| Plataforma | Implementação | Objetivo |
|---|---|---|
| **Protótipo físico** | Chassi em acrílico, quatro motores DC, rodas, ESP32, ponte H L298N, bateria e LiDAR 2D | Montagem, controle dos motores, comunicação pelo navegador, leitura do LiDAR e navegação em ambiente real |
| **Simulação no CoppeliaSim** | Cena tridimensional da clínica, controlador em Lua e cargas fictícias | Testar o percurso completo, desvio de obstáculos e a lógica da missão sem riscos ao protótipo |

Os testes do protótipo físico e da simulação são complementares: o comportamento real ainda exige calibração da montagem e dos sensores, enquanto os resultados da simulação não substituem ensaios físicos.

O projeto possui três partes principais:

1. **Simulação no CoppeliaSim:** navegação A*, detecção de obstáculos, coleta fictícia, descarte e retorno à base.
2. **Firmware para ESP32:** controle dos motores por Wi-Fi, leitura de LiDAR LD19/D500, localização por ICP e navegação até um ponto.
3. **Visualizador LiDAR em Python:** comunicação serial independente para mostrar os pontos em tempo real.

![Vista dos componentes eletrônicos](BioDump_v3/documentacao/BioDump_eletronica.png)

## Materiais

| Categoria | Material | Quantidade | Especificação ou uso | Situação |
|---|---|---:|---|---|
| Controle | ESP32 | 1 | Controle do robô, comunicação Wi-Fi e servidor web | Utilizado no firmware |
| Controle de potência | Ponte H L298N | 1 módulo | Agrupa e controla os quatro motores em dois lados | Utilizado no firmware |
| Mobilidade | Motores DC | 4 | Tração diferencial, dois por lado | Utilizado |
| Mobilidade | Rodas de borracha | 4 | Acionamento e contato com o chão | Utilizado |
| Alimentação | Bateria | 1 | 6800 mAh, 7,4 V | Utilizado na montagem física |
| Percepção | LiDAR 2D LD19/D500 | 1 | Comunicação UART a 230400 baud para varredura e navegação | Utilizado no firmware e nos testes |
| Estrutura | Placas de acrílico | 2 | Estrutura do chassi e das plataformas | Utilizado |
| Fixação | Parafusos | Conforme montagem | Fixação dos componentes e das placas | Verificar tamanho final |
| Fixação | Porcas | Conforme montagem | Fixação dos componentes e das placas | Verificar tamanho final |
| Protótipo | Protoboard | 1 | Montagem temporária dos circuitos | Utilizado |
| Protótipo | Jumpers | Conforme necessário | Ligações da protoboard e dos módulos | Utilizado |

A [lista detalhada de materiais](BioDump_v3/documentacao/Lista_Materiais.md) também está disponível na documentação.

## Estrutura do projeto

```text
BioDump/
├── README.md
├── BioDump_v3/
│   ├── firmware/BioDumpESP32/       # Programa embarcado e interface web
│   │   ├── BioDumpESP32.ino
│   │   ├── lidar.h
│   │   └── navegacao.h
│   ├── simulacao/                   # Cena, controlador Lua e ferramentas Python
│   │   ├── BioDump_clinica.ttt
│   │   ├── controlador.lua
│   │   ├── criar_cena.py
│   │   ├── validar_simulacao.py
│   │   ├── ambiente.json
│   │   ├── gravar_descarte.py
│   │   └── gravar_pessoa.py
│   ├── tests/                      # Testes C++ do LiDAR e da navegação
│   │   ├── test_lidar.cpp
│   │   └── test_navegacao.cpp
│   ├── documentacao/               # Imagens, apresentação e resultados
│   ├── ABRIR_SIMULACAO.cmd         # Atalho para CoppeliaSim no Windows
│   ├── VISUALIZAR_MODELO.html      # Modelo 3D para abrir no navegador
│   └── requirements.txt            # Dependências das ferramentas da simulação
└── Visualize-data-from-Lidar-LD19_Matplotlib-Python/
    ├── main.py   # Leitura serial e gráfico polar ao vivo
    ├── CalcLidarData.py            # Conversão dos dados recebidos
    ├── README.md
    └── requirements.txt            # Dependências do visualizador LiDAR
```

## Modelo 3D e simulação

### Explorar o modelo no navegador

Abra [VISUALIZAR_MODELO.html](BioDump_v3/VISUALIZAR_MODELO.html) em um navegador. O visualizador 3D permite girar e aproximar o modelo, inspecionar os componentes e alternar a visibilidade de partes da montagem.

### Executar a missão no CoppeliaSim

É necessário o CoppeliaSim Edu 4.10.0 ou uma versão compatível.

1. Abra [ABRIR_SIMULACAO.cmd](BioDump_v3/ABRIR_SIMULACAO.cmd) no Windows.
2. Caso o simulador não esteja no caminho configurado, abra o CoppeliaSim e selecione **File → Open scene**.
3. Escolha [BioDump_clinica.ttt](BioDump_v3/simulacao/BioDump_clinica.ttt).
4. Pressione **Play** para iniciar a missão e **Stop** para encerrá-la.

### Etapas da missão

1. O robô planeja uma rota A* até a Sala 101.
2. Aguarda três segundos na coleta e cria uma carga fictícia na cuba.
3. Vai até a estação de descarte, com detecção de uma pessoa na trajetória.
4. Confere o acoplamento e abre o alçapão até 35° na cena.
5. Aguarda o descarte, fecha o alçapão e repete o ciclo nas três salas.
6. Retorna à base.

| Coleta e espera pela carga | Descarte na estação |
|---|---|
| ![Robô na etapa de coleta](BioDump_v3/documentacao/Coppelia_etapa_1.png) | ![Robô durante o descarte](BioDump_v3/documentacao/Coppelia_etapa_2.png) |
| ![Outra etapa da missão](BioDump_v3/documentacao/Coppelia_etapa_3.png) | ![Missão em andamento](BioDump_v3/documentacao/Coppelia_etapa_4.png) |

Na validação registrada, a missão concluiu os três descartes e retornou à base em aproximadamente **343 s** de tempo simulado, percorrendo **38,05 m**. O teste registrou uma parada diante da pessoa e zero violações de parede no percurso humano.

Consulte [validacao_simulacao.json](BioDump_v3/documentacao/validacao_simulacao.json) e [trajetoria.csv](BioDump_v3/documentacao/trajetoria.csv).

A cena .ttt já inclui o controlador e pode ser executada sem Python. Para regenerar a cena ou repetir a validação automatizada, instale Python e as dependências:

### Regenerar a cena

Crie um ambiente virtual dentro de `BioDump_v3`:

```powershell
cd BioDump_v3
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Inicie uma instância dedicada do CoppeliaSim com a API ZeroMQ na porta `23020`, então execute:

```powershell
python simulacao/criar_cena.py --instancia-dedicada
python simulacao/validar_simulacao.py
```

O gerador substitui a cena aberta nessa instância. Para substituir um BioDump já existente, use a opção `--rebuild`. Não utilize essa opção em uma instância com trabalho não salvo.

### Sem CoppeliaSim

É possível abrir `BioDump_v3/VISUALIZAR_MODELO.html` em um navegador para explorar o modelo 3D sem instalar ou iniciar o CoppeliaSim. Use o mouse para girar e aproximar; o visualizador também permite inspecionar os componentes eletrônicos e alternar a visibilidade de partes do robô.

Sem o CoppeliaSim, **não é possível executar a missão dinâmica**: o controlador Lua, o movimento, os sensores e o descarte dependem do simulador. Ainda é possível consultar as imagens, a trajetória e os resultados pré-gerados em `BioDump_v3/documentacao/`.

# Protótipo Físico

## Firmware ESP32

O firmware controla quatro motores agrupados por lado em uma ponte H L298N e lê um LiDAR LD19/D500. A interface web permite visualizar a varredura, mover o robô manualmente e escolher um ponto de destino.

| Arquivo | Responsabilidade |
|---|---|
| [BioDumpESP32.ino](BioDump_v3/firmware/BioDumpESP32/BioDumpESP32.ino) | Motores, comunicação Wi-Fi, interface web e integração do LiDAR |
| [lidar.h](BioDump_v3/firmware/BioDumpESP32/lidar.h) | Leitura e validação CRC dos pacotes LD19 |
| [navegacao.h](BioDump_v3/firmware/BioDumpESP32/navegacao.h) | Localização relativa por ICP e controle até um ponto |

### Pinagem configurada

| Função | GPIO do ESP32 |
|---|---|
| L298N — IN1 / IN2, lado esquerdo | 27 / 26 |
| L298N — IN3 / IN4, lado direito | 25 / 33 |
| RX do LiDAR, conectado ao TX do sensor | 13 |

O LiDAR utiliza UART a **230400 baud**. O monitor serial utiliza **115200 baud**.

### Compilar e gravar

Abra `BioDumpESP32.ino` na Arduino IDE, selecione a placa ESP32 e instale a biblioteca necessária para o controle PWM da plataforma utilizada. A compilação existente foi verificada com o core **esp32 2.0.17**.

Com Arduino CLI:

```bash
arduino-cli compile --fqbn esp32:esp32:esp32 BioDump_v3/firmware/BioDumpESP32
```

Selecione a porta da placa e use **Upload** na Arduino IDE.

### Conectar pelo celular

1. Ligue o ESP32.
2. Conecte o celular à rede **BioDump**.
3. Use a senha **`biodump123`**.
4. Abra o endereço exibido no monitor serial, normalmente **http://192.168.4.1**.

Os botões permitem mover o robô e tocar no mapa para selecionar um destino. A rede e a senha são públicas no repositório.

O firmware estima a posição pelo LiDAR sem encoders. A navegação usa uma varredura de referência local e não implementa o mapa global A* da simulação.

## Testes

Os testes C++ não dependem do Arduino ou do CoppeliaSim e exigem C++17.

```bash
g++ -std=c++17 -I BioDump_v3/firmware/BioDumpESP32 BioDump_v3/tests/test_lidar.cpp -o biodump_test_lidar
./biodump_test_lidar

g++ -std=c++17 -O2 -I BioDump_v3/firmware/BioDumpESP32 BioDump_v3/tests/test_navegacao.cpp -o biodump_test_nav
./biodump_test_nav
```

- **LiDAR:** pacotes, CRC, ângulos, distâncias e detecção de obstáculos.
- **Navegação:** varreduras simuladas, localização, desvio e chegada ao destino.

## Visualizador LiDAR

A pasta [Visualize-data-from-Lidar-LD19_Matplotlib-Python](Visualize-data-from-Lidar-LD19_Matplotlib-Python/) contém uma ferramenta independente para conectar um LD19 ao computador por serial e visualizar os pontos em um gráfico polar.

```powershell
cd Visualize-data-from-Lidar-LD19_Matplotlib-Python
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python main.py
```

Antes de iniciar, ajuste `com_port` em [main.py](Visualize-data-from-Lidar-LD19_Matplotlib-Python/main.py). No Windows, use uma porta como `COM5`; no Linux, o padrão é `/dev/ttyUSB0`. Pressione **E** no gráfico para sair.

## Documentação e resultados

A pasta [documentacao](BioDump_v3/documentacao/) reúne:

- modelo, eletrônica e etapas da simulação;
- apresentação `BioDump_5_slides.pptx`;
- [Lista_Materiais.md](BioDump_v3/documentacao/Lista_Materiais.md);
- `validacao_simulacao.json` e `validacao_eletronica.json`;
- `trajetoria.csv` e `trajetoria_residuo.json`.

Os resultados registrados descrevem a simulação. Eles não certificam segurança física nem substituem ensaios com o robô montado.

## Referências
- [Informações do LD19](https://www.waveshare.com/wiki/DTOF_LIDAR_LD19).
