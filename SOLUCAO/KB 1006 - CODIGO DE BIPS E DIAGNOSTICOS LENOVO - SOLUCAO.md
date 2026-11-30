**KB – 1006: CÓDIGO DE BIPS E DIAGNÓSTICO LENOVO (POST) – SOLUÇÃO**

**ID Incidente:** INC-HW-0006

**Categoria:** _Hardware_ / Inicialização / Equipamentos Lenovo / Suporte N1 e N2

**Público-Alvo:** Analista de Suporte N1, N2 e _Field Service_

**Data:** 28/11/2026

**Resumo:**

Guia de referência rápida para identificar códigos sonoros (bips) e sinais de diagnóstico emitidos por _notebooks_ e _desktops_ Lenovo (_ThinkPad, ThinkCentre, ThinkStation, IdeaPad_) durante o POST e aplicar diretamente a solução correspondente.

1. **Objetivo e Escopo:**

Padronizar e agilizar o diagnóstico de falhas de inicialização em equipamentos Lenovo, associando cada padrão oficial de bip (e recursos integrados como _Emergency Reset Hole_ e Lenovo PC _Diagnostics_) à sua causa provável e à ação corretiva recomendada.

2. **Passos para o diagnóstico:**

**\[ \] Registrar o padrão sonoro:** observar a quantidade de bips curtos e longos (ex.: 1-3-3-1) ou se o equipamento emite uma sequência musical/melodia de erro (modelos ThinkPad mais recentes).

**\[ \] Utilizar o app Lenovo PC _Diagnostics_ (se emitir melodia):** aproximar o _smartphone_ com o aplicativo oficial instalado ao ligar o ThinkPad para decodificar automaticamente o código hexadecimal de erro.

**\[ \] Executar drenagem de energia / _Emergency Reset Hole_:** desconectar carregador, _dock station_ e periféricos USB; em notebooks ThinkPad, inserir um clipe no orifício de _reset_ de emergência (parte inferior) por 5–10 segundos; em desktops, segurar o botão _Power_ por 15 segundos fora da tomada.

**\[ \] Aplicar a matriz Lenovo abaixo:** localizar o padrão identificado e executar a solução indicada.

**\[ \] Executar o Lenovo UEFI _Diagnostics_:** caso o equipamento exiba imagem, pressionar F10 (ou _Enter_ e depois F10) na inicialização para rodar os testes integrados de _hardware_.

Matriz de Bips e Lenovo: Causa e Solução.

| **Padrão de Bip**                                          | **Causa**                                                                                                            | **Solução**                                                                                                                                                                                     |
| ---------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 bip curto                                                | POST concluído normalmente (inicialização OK; se não houver imagem, falha externa de vídeo ou luz de fundo da tela). | Verificar cabo HDMI/_DisplayPort_/USB-C, testar em monitor externo e validar o brilho da tela do _notebook_ (F6/F7); em desktops, conferir se o cabo está na placa de vídeo dedicada.           |
| 2 bips curtos                                              | Erro de configuração POST / BIOS (mensagem de erro exibida na tela, como data/hora ou falha de dispositivo).         | Pressionar F1 (ou _Enter_) para acessar a BIOS, carregar os padrões (F9 – _Setup Defaults_), ajustar data/hora e salvar (F10); se persistir ao desligar da energia, substituir a bateria CMOS.  |
| 1-3-3-1 bips<br><br>(1 curto, 3 curtos, 3 curtos, 1 curto) | Memória RAM não detectada ou falha nos módulos DIMM/SO-DIMM.                                                         | Desligar da tomada, remover e limpar os contatos dos módulos de RAM (quando não soldados) e testar um pente por vez em slots diferentes.                                                        |
| 1-3-4-1 / 1-3-4-3 bips                                     | Erro de endereço ou leitura na memória RAM.                                                                          | Isolar os pentes de RAM testando um módulo conhecido em bom estado; verificar compatibilidade de frequência/geração (DDR4/DDR5) com o modelo Lenovo.                                            |
| 1 bip longo e<br><br>2 bips curtos                         | Falha na placa de vídeo / controlador gráfico (GPU) ou comunicação de _display_.                                     | Em _desktops_ _ThinkCentre/ThinkStation_, reencaixar a placa de vídeo PCIe ou testar no vídeo integrado; em _notebooks_, testar vídeo externo e, se persistir, escalar para troca de placa-mãe. |
| 1 bip longo e<br><br>3 bips curtos                         | Falha de memória de vídeo (VRAM) ou monitor/_display_ não inicializado.                                              | Conferir conexões do monitor/cabo de vídeo; em _notebooks_, realizar _reset_ pelo _Emergency Reset Hole_ e testar monitor externo para isolar falha de painel LCD vs. GPU integrada.            |
| 3 bips curtos e<br><br>1 bip longo                         | Falha na configuração de dispositivos PCI / barramento da placa-mãe.                                                 | Desligar da energia, remover placas de expansão/dispositivos conectados (placas PCIe, SSD secundário, adaptadores) e testar o _boot_ mínimo.                                                    |
| 4 ciclos de 4 bips curtos<br><br>(4-4-4-4)                 | Falha no _chip_ de segurança TPM (_Trusted Platform Module_) ou falha crítica na placa-mãe.                          | Desconectar a energia, realizar drenagem residual / _Emergency Reset Hole_ e reiniciar; se o padrão persistir, acionar garantia/troca da placa-mãe.                                             |
| Bips contínuos ou<br><br>5 bips curtos                     | Falha na placa-mãe (_System Board_) ou problema de alimentação/processador.                                          | Desconectar periféricos e cabos não essenciais, verificar fontes/carregadores originais Lenovo e realizar reset de CMOS; persistindo, abrir chamado de _hardware_.                              |
| Sem bips<br><br>(com aviso de Fan Error na tela)           | Falha na ventoinha (_cooler_) do processador antes do _boot_                                                         | Limpar obstruções de poeira na saída de ar, verificar se a ventoinha gira ao ligar e conferir o conector do _cooler_ na placa-mãe; se estiver travado, substituir o conjunto _cooler_/fan.      |

3. **Prevenção:**

- Manter BIOS, _firmware_ e _drivers_ atualizados via _Lenovo Vantage_ ou _Lenovo System Update_ no parque corporativo.
- Utilizar carregadores USB-C / _Slim Tip_ originais Lenovo com a potência recomendada para evitar falhas de carga e inicialização.
- Realizar limpeza preventiva periódica nas saídas de ventilação para evitar erros térmicos (_Fan Error_).
- Registrar no chamado o número de série (_Serial Number / Machine Type Model_), o padrão de bips ou o código capturado pelo _Lenovo PC Diagnostics_ antes de acionar a garantia.