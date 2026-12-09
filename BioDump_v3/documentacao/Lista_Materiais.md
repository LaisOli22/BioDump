# Lista detalhada de materiais — BioDump

| Categoria | Item | Quantidade | Especificação | Função | Estado no projeto |
|---|---|---:|---|---|---|
| Eletrônica | ESP32 | 1 unidade | Controle e comunicação Wi-Fi | Processamento local, servidor web e controle dos motores | Utilizado no firmware |
| Eletrônica | Ponte H L298N | 1 módulo | Entradas IN1 a IN4 | Acionamento dos quatro motores em dois lados | Utilizado no firmware |
| Eletrônica | Protoboard | 1 unidade | Montagem temporária | Ligações e testes dos componentes | Utilizado |
| Eletrônica | Jumpers | Conforme necessário | Macho/macho ou conforme as ligações | Interliga módulos e protoboard | Utilizado |
| Alimentação | Bateria | 1 unidade | 6800 mAh, 7,4 V | Alimentação da tração | Utilizada na montagem física |
| Percepção | LiDAR 2D LD19/D500 | 1 unidade | UART a 230400 baud | Mapeamento local, ICP e detecção de obstáculos | Utilizado no firmware |
| Mobilidade | Motores DC | 4 unidades | Tração diferencial | Dois motores por lado | Utilizados |
| Mobilidade | Rodas de borracha | 4 unidades | Compatíveis com os motores | Movimento do chassi | Utilizadas |
| Estrutura | Placas de acrílico | 2 unidades | Espessura e cortes finais a confirmar | Chassi e plataformas | Utilizadas |
| Fixação | Parafusos | Conforme montagem | Tamanho conforme furos e componentes | Montagem estrutural | Ajustar na montagem final |
| Fixação | Porcas | Conforme montagem | Compatíveis com os parafusos | Trava das fixações | Ajustar na montagem final |

## Observações

- O módulo L298N controla os quatro motores DC em conjunto com a bateria.
- O LiDAR integra a percepção do ambiente, a localização relativa e a navegação por pontos.
- Os valores finais de montagem devem ser ajustados ao dimensionamento real do chassi.