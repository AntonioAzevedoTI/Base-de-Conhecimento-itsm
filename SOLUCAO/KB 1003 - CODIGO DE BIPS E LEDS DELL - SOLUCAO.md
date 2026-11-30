**KB – 1003: CÓDIGO DE BIPS E LEDs DELL (BIOS/UEFI) – SOLUÇÃO**

**ID Incidente:** INC-HW-0003

**Categoria:** _Hardware_ / Inicialização / Placa-mãe Dell / Suporte N1 e N2

**Público-Alvo:** Analista de Suporte N1, N2 e _Field Service_

**Data:** 28/11/2026

**Resumo:**

Guia de referência rápida para identificar códigos sonoros (bips) e padrões de LED de diagnóstico emitidos por desktops e _notebooks_ Dell (OptiPlex, Latitude, Vostro, Inspiron) durante o POST e aplicar diretamente a solução correspondente.

1. **Objetivo e Escopo:**

Padronizar e agilizar o diagnóstico de falhas de inicialização em equipamentos Dell, associando cada padrão oficial de bip (e seu equivalente em piscadas de LED âmbar/branco) à sua causa provável e à ação corretiva recomendada.

2. **Passos para o diagnóstico:**

**\[ \]** **Registrar o padrão de bips e/ou LEDs:** contar a quantidade de bips repetidos ou observar a sequência de piscadas do LED de energia/bateria (ex.: 2 piscadas âmbar seguidas de 3 piscadas brancas = código "2,3").

**\[ \] Desconectar periféricos e _dock station_:** remover cabos USB, monitores externos, adaptadores e _docking stations_; testar apenas com o carregador/cabo de força original.

**\[ \] Aplicar a matriz Dell abaixo:** localizar o padrão identificado e executar a solução indicada.

**\[ \] Executar o diagnóstico integrado Dell (_ePSA / SupportAssist_):** se o equipamento passar a exibir vídeo, pressionar F12 na inicialização e selecionar _Diagnostics_ para validar o _hardware_.

Matriz de Bips e LEDs Dell: Causa e Solução.

| **Padrão de Bip**                    | **Causa**                                                                            | **Solução**                                                                                                                                                                                    |
| ------------------------------------ | ------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 bip ou<br><br>LED 1,1 / 1,2        | Falha na placa-mãe (possível erro na ROM da BIOS ou falha de _checksum_).            | Executar recuperação de BIOS Dell (segurar Ctrl + Esc ao conectar a energia/ligar) ou resetar CMOS; se persistir, acionar garantia/troca da placa-mãe.                                         |
| 2 bips ou LED<br><br>2,3 / 2,4 / 2,5 | Nenhuma memória RAM detectada ou falha de leitura nos módulos de RAM.                | Desligar da tomada/remover bateria (se externa), retirar os pentes de RAM, limpar os contatos e testar um pente por vez em slots diferentes.                                                   |
| 3 bips ou<br><br>LED 2,1 / 2,2       | Falha na placa-mãe, _chipset_ ou falha de energia na placa de sistema                | Desconectar periféricos, drenar energia residual (segurar botão _Power_ por 15–20s fora da tomada) e realizar _Clear_ CMOS; persistindo, escalar para troca de placa-mãe.                      |
| 4 bips ou<br><br>LED 2,4             | Falha de leitura/gravação na memória RAM ou módulo incompatível/defeituoso.          | Substituir ou isolar os pentes de memória RAM testando um módulo conhecido em bom estado; verificar se a frequência/tipo (DDR4/DDR5) é compatível com o modelo Dell.                           |
| 5 bips ou<br><br>LED 3,1             | Falha na bateria CMOS (bateria moeda CR2032 fraca ou sem carga).                     | Desligar o equipamento da energia, substituir a bateria CR2032 da placa-mãe, ligar o equipamento e reconfigurar data, hora e ordem de _boot_ na BIOS (F2).                                     |
| 6 bips ou<br><br>LED 2,7             | Falha na placa de vídeo / controlador gráfico (GPU) ou cabo/tela LCD em _notebooks_. | Em _desktops_, reencaixar a placa de vídeo dedicada ou testar no vídeo integrado; em _notebooks_, testar em monitor externo (HDMI/DP) para isolar falha de cabo _flat_/tela LCD vs. placa-mãe. |
| 7 bips ou<br><br>LED 2,1             | Falha no processador (CPU).                                                          | Realizar drenagem de energia residual e reset de BIOS/CMOS; em _desktops_, verificar encaixe da CPU e do _cooler_; persistindo, escalar para troca de CPU/placa-mãe.                           |
| 8 bips (em _notebooks_ Dell)         | Falha no _display_ LCD (tela desconectada ou defeito no painel/cabo flat).           | Conectar um monitor externo para confirmar se há vídeo; verificar encaixe do cabo eDP/LCD na placa-mãe (_Field Service_) ou abrir chamado de troca de tela.                                    |

3. **Prevenção:**

- Manter os drivers e a BIOS dos equipamentos Dell atualizados via _Dell Command_ | _Update_ ou _SupportAssist_.
- Utilizar carregadores e fontes originais Dell com a potência correta para evitar falhas de alimentação e POST.
- Realizar drenagem de energia residual antes de manusear componentes internos (RAM, bateria CMOS ou placa de vídeo).
- Registrar no chamado tanto a quantidade de bips quanto o padrão de LEDs (âmbar/branco) e a _Service Tag_ do equipamento antes de acionar a garantia Dell.