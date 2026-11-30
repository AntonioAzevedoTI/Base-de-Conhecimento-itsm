**KB – 1008: CÓDIGO DE BIPS E LEDS SAMSUNG (POST) – SOLUÇÃO**

**ID Incidente:** INC-HW-0008

**Categoria:** _Hardware_ / Inicialização / Equipamentos Samsung / Suporte N1 e N2

**Público-Alvo:** Analista de Suporte N1, N2 e _Field Service_

**Data:** 28/11/2026

**Resumo:**

Guia de referência rápida para identificar códigos sonoros (bips) e sinais de LED emitidos por _notebooks_ e _desktops_ Samsung (linhas Galaxy Book, Samsung Book, Expert, Essentials e All-in-One) durante o POST e aplicar diretamente a solução correspondente.

1. **Objetivo e Escopo:**

Padronizar e agilizar o diagnóstico de falhas de inicialização em equipamentos Samsung, associando cada padrão de bip (padrão Phoenix/AMI) e comportamento dos LEDs de energia/carga à sua causa provável e à ação corretiva recomendada.

2. **Passos para o diagnóstico:**

**\[ \] Registrar o padrão de bips ou comportamento dos LEDs:** observar se há sequência de bips (ex.: 1-3-1-1 no padrão Phoenix) ou, nos notebooks Galaxy Book/Book sem speaker de POST, observar a cor/piscada do LED de energia e carga (azul, verde, vermelho ou piscando).

**\[ \] Executar drenagem de energia (_Hard Reset_):** desconectar carregador USB-C/pino, _dock station_ e dispositivos USB; pressionar e segurar o botão _Power_ por 15–30 segundos e conectar apenas o carregador original.

**\[ \] Aplicar a matriz Samsung abaixo:** localizar o sintoma/padrão identificado e executar a solução indicada.

**\[ \] Acessar a BIOS / Samsung _Recovery_ (se houver vídeo):** pressionar F2 repetidamente ao ligar para validar detecção de SSD e memória na BIOS UEFI, ou F4 para ambiente de recuperação.

Matriz de Bips e LEDs Samsung: Causa e Solução.

| **Padrão de Bip**                                  | **Causa**                                                                                            | **Solução**                                                                                                                                                                                                     |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 bip curto                                        | POST concluído normalmente (inicialização OK; se tela preta, falha de _backlight_ ou saída externa). | Aumentar o brilho da tela (Fn + F3), alternar modo de exibição (Win + P) e testar em monitor externo via HDMI/USB-C para validar imagem.                                                                        |
| 1-1-3 / 1-1-4 bips<br><br>(padrão Phoenix)         | Falha de leitura/gravação CMOS ou erro de _checksum_ na BIOS.                                        | Acessar a BIOS (F2), carregar os padrões de fábrica (_Load Optimized Defaults_ / F9), ajustar data/hora e salvar (F10); se o erro persistir, realizar reset de CMOS/bateria interna.                            |
| 1-3-1-1 / 1-3-4-1 bips (padrão Phoenix)            | Falha na memória RAM (módulo SO-DIMM mal encaixado ou defeituoso).                                   | Desligar o _notebook_, remover o carregador, abrir o compartimento de memória (em modelos com _slot_ acessível), limpar contatos e testar um pente por vez; em modelos com RAM soldada, escalar para placa-mãe. |
| 3 bips curtos<br><br>(padrão AMI)                  | Falha de leitura nos primeiros 64 KB da memória RAM.                                                 | Remover e reencaixar o módulo de memória RAM ou testar com um pente SO-DIMM conhecido em bom estado.                                                                                                            |
| 1-2-2-3 bips<br><br>(padrão Phoenix)               | Falha de integridade / ROM da BIOS corrompida.                                                       | Realizar drenagem de energia (30s no botão _Power_ sem carregador) e tentar recuperação de BIOS; persistindo, acionar assistência autorizada/troca da placa-mãe.                                                |
| 1 bip longo e<br><br>2 ou 3 bips curtos            | Falha na inicialização de vídeo (GPU integrada/dedicada ou comunicação com o painel LCD).            | Testar o _notebook_ em um monitor externo via HDMI/USB-C; se der vídeo externo, verificar cabo flat/tela LCD; se não der vídeo em nenhum monitor, escalar para placa-mãe.                                       |
| LED de energia aceso/piscando sem bips e sem vídeo | Bloqueio de inicialização por energia residual, falha de memória ou hibernação travada.              | Desconectar tudo, segurar o botão _Power_ por 30 segundos completos (_Hard Reset_), aguardar 10 segundos, conectar o carregador original e ligar novamente.                                                     |
| LED de carga piscando vermelho/âmbar sem ligar     | Falha de alimentação, carregador incompatível ou bateria em estado crítico.                          | Conferir se o carregador possui a potência original (ex.: 45W ou 65W USB-C PD), testar outra tomada/carregador Samsung e aguardar 15 minutos na carga antes de tentar ligar.                                    |

3. **Prevenção:**

- Manter BIOS e drivers atualizados através do aplicativo oficial _Samsung Update_.
- Utilizar exclusivamente carregadores USB-C _Power Delivery_ (PD) ou pino original com a potência especificada na etiqueta inferior do equipamento.
- Evitar fechar a tampa imediatamente durante atualizações de BIOS/_Windows Update_ para não interromper o processo de gravação de _firmware_.
- Registrar no chamado o número de série (S/N) e o código do modelo (ex.: NP550XDA-KF2BR) da etiqueta Samsung antes de abrir atendimento técnico ou garantia.