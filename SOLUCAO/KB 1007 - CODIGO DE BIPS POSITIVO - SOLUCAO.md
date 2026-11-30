**KB – 1007: CÓDIGO DE BIPS E DIAGNÓSTICO LENOVO (POST) – SOLUÇÃO**

**ID Incidente:** INC-HW-0007

**Categoria:** _Hardware_ / Inicialização / Equipamentos Positivo / Suporte N1 e N2

**Público-Alvo:** Analista de Suporte N1, N2 e _Field Service_

**Data:** 28/11/2026

**Resumo:**

Guia de referência rápida para identificar códigos sonoros (bips) emitidos por _desktops_ corporativos e _notebooks_ Positivo (linhas Master, Positivo Pro, Motion, Vision e placas OEM com BIOS AMI/Phoenix) durante o POST e aplicar diretamente a solução correspondente.

1. **Objetivo e Escopo:**

Padronizar e agilizar o diagnóstico de falhas de inicialização em equipamentos Positivo, associando cada padrão de bip (e sinais de LED em notebooks sem _speaker_) à sua causa provável e à ação corretiva recomendada.

2. **Passos para o diagnóstico:**

**\[ \] Registrar o padrão sonoro ou de LED:** anotar a quantidade de bips curtos e longos ou, em _notebooks_ compactos sem _speaker_ de POST, observar se os LEDs de _Power/Caps Lock_ piscam e se o _cooler_ gira.

**\[ \] Desconectar periféricos externos e realizar drenagem elétrica:** remover cabos USB, monitores externos e mídias; desconectar o cabo de força/carregador, segurar o botão _Power_ por 15–20 segundos e religar apenas com a energia principal.

**\[ \] Aplicar a matriz Positivo abaixo:** localizar o padrão correspondente e executar a solução indicada.

**\[ \] Conferir modelo da placa-mãe OEM (se _desktop_):** verificar a serigrafia na placa-mãe (ex.: POS-EIH61CE, POS-PIQ77CL, POS-ECIG41BS) para confirmar se a BIOS segue o padrão AMI ou Award/Phoenix.

Matriz de Bips Positivo: Causa e Solução.

| **Padrão de Bip**                                                | **Causa**                                                                                 | **Solução**                                                                                                                                                                                      |
| ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1 bip curto                                                      | Inicialização normal (POST concluído com sucesso).                                        | Caso não apareça vídeo, conferir cabo VGA/HDMI/_DisplayPort_, testar outro monitor e verificar se o cabo está ligado na saída correta (_onboard_ vs. _offboard_).                                |
| 2 bips curtos                                                    | Erro de configuração CMOS / BIOS ou falha de paridade na inicialização.                   | Acessar a BIOS (Del ou F2), carregar os padrões otimizados (_Load Optimized Defaults_), ajustar data/hora e salvar (F10); se o erro retornar ao desligar da tomada, substituir a bateria CR2032. |
| 3 bips curtos<br><br>(padrão AMI)                                | Falha nos primeiros 64 KB da memória RAM ou módulo mal encaixado.                         | Desligar da tomada, remover os pentes de RAM, limpar os contatos dourados com borracha macia/limpa-contato e testar um módulo por vez em _slots_ diferentes.                                     |
| 1 bip longo e<br><br>2 bips curtos<br><br>(padrão Award/Phoenix) | Falha na placa de vídeo (GPU) ou controlador gráfico não inicializado                     | Em _desktops_, desligar da tomada, remover e reencaixar a placa de vídeo dedicada (ou testar no vídeo integrado); em _notebooks_, testar em monitor externo (HDMI/VGA).                          |
| 1 bip longo e<br><br>3 bips curtos<br><br>(padrão AMI)           | Falha na memória RAM (acima de 64 KB) ou falha no circuito de vídeo.                      | Limpar e testar os módulos de memória RAM isoladamente; caso a memória esteja íntegra e haja GPU dedicada, reencaixar ou testar sem a placa de vídeo.                                            |
| 4 bips curtos                                                    | Falha no temporizador da placa-mãe (_System Timer_) ou falha na memória/placa de sistema. | Realizar drenagem de energia residual e Clear CMOS (_jumper_ ou remoção da bateria CR2032 por alguns minutos); se persistir, escalar para troca da placa-mãe.                                    |
| 5 bips curtos                                                    | Falha no processador (CPU).                                                               | Desligar da tomada, verificar o encaixe do cooler (CPU_FAN), conferir o cabo de alimentação 12V do processador e reencaixar a CPU (_Field Service_); persistindo, acionar troca de peça.         |
| Bips contínuos ou longos repetidos                               | Memória RAM não detectada/mal encaixada ou falha de alimentação (fonte).                  | Reencaixar firmemente os pentes de RAM; caso o padrão continue, testar com outra fonte de alimentação ATX compatível e desconectar drives/periféricos internos.                                  |

3. **Prevenção:**

- Utilizar fontes e carregadores originais ou homologados pela Positivo com a tensão/amperagem correta.
- Realizar limpeza preventiva periódica nos gabinetes e saídas de ar para evitar oxidação nos slots de memória e superaquecimento.
- Anotar o número de série (NS) da etiqueta Positivo e o modelo exato da placa-mãe no chamado antes de acionar a garantia ou solicitar peças.