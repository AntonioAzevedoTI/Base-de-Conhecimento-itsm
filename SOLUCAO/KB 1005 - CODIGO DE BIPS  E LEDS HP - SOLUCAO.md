**KB – 1005: CÓDIGO DE BIPS E LEDS HP (POST) – SOLUÇÃO**

**ID Incidente:** INC-HW-0005

**Categoria:** _Hardware_ / Inicialização / Placa-mãe Gigabyte / Suporte N1 e N2

**Público-Alvo:** Analista de Suporte N1, N2 e _Field Service_

**Data:** 28/11/2026

**Resumo:**

Guia de referência rápida para identificar códigos sonoros (bips) e padrões de piscadas de LED emitidos por _desktops_ e _notebooks_ HP (ProDesk, EliteDesk, ProBook, EliteBook, ZBook) durante o POST e aplicar diretamente a solução correspondente.

1. **Objetivo e Escopo:**

Padronizar e agilizar o diagnóstico de falhas de inicialização em equipamentos HP, associando cada padrão oficial de bip (e seu equivalente em piscadas de LED vermelho/branco ou Caps Lock) à sua causa provável e à ação corretiva recomendada.

2. **Passos para o diagnóstico:**

**\[ \] Registrar o padrão exato de bips e LEDs:** observar a sequência dividida em bips/piscadas longas (geralmente LED vermelho ou bip grave) seguidas de bips/piscadas curtas (geralmente LED branco ou bip agudo) antes da pausa.

**\[ \] Realizar _Hard Reset_ (drenagem de energia):** desconectar o cabo de força/carregador, _dock station_ e periféricos USB; pressionar e segurar o botão _Power_ por 15 segundos e reconectar apenas a energia.

**\[ \] Aplicar a matriz HP abaixo:** localizar o padrão identificado e executar a solução indicada.

**\[ \] Executar o HP PC _Hardware Diagnostics_ UEFI:** caso o equipamento exiba imagem, pressionar Esc e depois F2 na inicialização para rodar os testes completos de memória, armazenamento e placa-mãe.

Matriz de Bips e LEDs HP: Causa e Solução.

| **Padrão de Bip**                                                | **Causa**                                                                                                 | **Solução**                                                                                                                                                                                                    |
| ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2 bips curtos ou<br><br>2 piscadas                               | Falha na recuperação da BIOS / BIOS corrompida (o sistema tentou recuperar, mas falhou ou aguarda mídia). | Executar a recuperação de BIOS HP pressionando Win + B (ou Win + V) junto com o botão _Power_ por 2–3 segundos com o carregador conectado; se persistir, usar _pendrive_ de recuperação _HP BIOS Recovery_.    |
| 2 bips longos e 2 curtos ou<br><br>2 vermelhos,<br><br>2 brancos | Falha de integridade / imagem corrompida na BIOS principal.                                               | Aguardar a conclusão da restauração automática da _HP Sure Start_ / BIOS _Recovery_ (não desligar o equipamento durante o processo); se não iniciar sozinha, forçar recuperação via Win + B + _Power_.         |
| 3 bips longos e 2 curtos ou<br><br>3 vermelhos, 2 brancos        | Falha de memória RAM (módulo não detectado, mal encaixado ou defeituoso).                                 | Desligar da energia, abrir a tampa de acesso, remover os pentes de RAM, limpar os contatos dourados e testar um módulo por vez em _slots_ diferentes.                                                          |
| 3 bips longos e 3 curtos ou<br><br>3 vermelhos, 3 brancos        | Falha na placa de vídeo / controlador gráfico (GPU) ou comunicação de vídeo.                              | Em _desktops_, desligar da tomada, remover e reencaixar a placa de vídeo dedicada (ou testar na saída _onboard_); em _notebooks_, testar em monitor externo (HDMI/USB-C/DisplayPort) para isolar GPU vs. tela. |
| 3 bips longos e 4 curtos ou<br><br>3 vermelhos, 4 brancos        | Falha de energia / alimentação na placa de sistema (_Power Rail_ / fonte / carregador).                   | Testar com outro carregador ou fonte HP original compatível, desconectar dispositivos internos não essenciais e realizar _Hard Reset_; se persistir, escalar para troca de fonte ou placa-mãe.                 |
| 4 bips longos e 2 curtos ou<br><br>4 vermelhos, 2 brancos        | Superaquecimento do processador (CPU) ou falha térmica antes da conclusão do POST.                        | Aguardar o equipamento esfriar, verificar se a ventoinha (cooler) gira livremente, limpar obstruções de poeira nas saídas de ar e, se necessário (_Field Service_), revisar pasta térmica e dissipador.        |
| 4 bips longos e 3 curtos ou<br><br>4 vermelhos, 3 brancos        | Falha no controlador embarcado (_Embedded Controller_ / EC) ou circuito de energia da placa-mãe.          | Desconectar carregador/cabo de força, realizar _Hard Reset_ segurando o botão _Power_ por 15–30 segundos e religar; caso o código retorne, acionar garantia/troca da placa-mãe.                                |
| 5 bips longos ou<br><br>5 piscadas vermelhas                     | Falha geral na placa-mãe (_System Board Failure_).                                                        | Desconectar todos os periféricos e componentes removíveis possíveis (RAM, SSD, placas PCIe) para isolar curto; persistindo o código, abrir chamado de troca da placa-mãe.                                      |
| Sem bips<br><br>(com aviso de erro 90B / 90F na tela)            | Falha detectada na ventoinha do sistema (_System Fan 90B_) antes do _boot_.                               | Verificar se o cooler está girando ao ligar, limpar poeira acumulada nas pás/dissipador e validar o encaixe do cabo do _fan_ na placa-mãe; se continuar parado ou ruidoso, substituir o _cooler_.              |

3. **Prevenção:**

- Manter BIOS, _firmware_ e _drivers_ atualizados através do _HP Support Assistant_ ou _HP Image Assistant (HPIA)_ no ambiente corporativo.
- Não interromper a energia durante atualizações de BIOS ou processos de recuperação do _HP Sure Start_.
- Realizar limpeza preventiva periódica nas entradas e saídas de ventilação para evitar superaquecimento (4 longos e 2 curtos / erro 90B).
- Registrar no chamado o número de série (_Serial Number / Product Number_) da etiqueta HP e a sequência exata de bips/LEDs (longos e curtos) antes de acionar o suporte/garantia do fabricante.