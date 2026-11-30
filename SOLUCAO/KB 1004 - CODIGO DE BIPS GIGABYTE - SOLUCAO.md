**KB – 1004: CÓDIGO DE BIPS GIGABYTE (BIOS/UEFI) – SOLUÇÃO**

**ID Incidente:** INC-HW-0004

**Categoria:** _Hardware_ / Inicialização / Placa-mãe Gigabyte / Suporte N1 e N2

**Público-Alvo:** Analista de Suporte N1, N2 e _Field Service_

**Data:** 28/11/2026

**Resumo:**

Guia de referência rápida para identificar códigos sonoros (bips) emitidos pelo _speaker_ de placas-mãe Gigabyte (padrão AMI/Award UEFI) durante o POST e aplicar diretamente a causa provável e a solução correspondente.

1. **Objetivo e Escopo:**

Padronizar e agilizar o diagnóstico de falhas de inicialização em estações de trabalho com placas-mãe Gigabyte, associando cada padrão oficial de bip à sua causa técnica e à ação corretiva recomendada.

2. **Passos para o diagnóstico:**

**\[ \] Confirmar conexão do _speaker_:** verificar se o mini alto-falante está conectado corretamente os pinos SPEAKER no conector F_PANEL da placa-mãe Gigabyte.

**\[ \] Registrar o padrão sonoro:** anotar a quantidade de bips, se são curtos ou longos e se há repetição contínua.

**\[ \] Aplicar a matriz Gigabyte abaixo:** localizar o padrão correspondente e executar a solução indicada.

**\[ \] Observar LEDs de diagnóstico (se disponível):** em modelos Gigabyte com _Status_ LEDs (CPU, DRAM, VGA, BOOT), verificar qual LED permanece aceso caso não haja _speaker_ instalado.

Matriz de Bips Gigabyte: Causa e Solução.

| **Padrão de Bip**                      | **Causa**                                                                                                   | **Solução**                                                                                                                                                                                                       |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 bip curto                            | Inicialização normal (POST concluído com sucesso).                                                          | Caso não apareça imagem mesmo com 1 bip curto, verificar se o monitor está ligado, testar o cabo HDMI/DisplayPort/VGA e confirmar se está conectado na placa de vídeo dedicada (quando houver).                   |
| 2 bips curtos                          | Erro de configuração CMOS / BIOS ou falha na bateria da placa-mãe.                                          | Entrar na BIOS (Del), selecionar _Load Optimized Defaults_, ajustar data/hora e salvar (F10); se o erro voltar ao desligar da tomada, substituir a bateria CR2032.                                                |
| 1 bip longo e<br><br>1 bip curto       | Erro de memória RAM ou falha na placa-mãe.                                                                  | Desligar da tomada, remover e limpar os contatos dos módulos de RAM com borracha macia/limpa-contato e testar um pente por vez em slots diferentes.                                                               |
| 1 bip longo e<br><br>2 bips curtos     | Falha na placa de vídeo (GPU) ou mal contato no slot PCIe.                                                  | Desligar da tomada, remover e reencaixar a placa de vídeo no _slot_ PCIe x16, limpar contatos e conferir os cabos de alimentação PCIe; se o processador tiver vídeo integrado, testar sem a GPU dedicada.         |
| 1 bip longo e<br><br>3 bips curtos     | Falha na placa de vídeo / memória de vídeo (VRAM) ou teclado não detectado (em modelos Award mais antigos). | Verificar conexão do teclado; em seguida, reencaixar/testar a placa de vídeo e os cabos de energia auxiliares da GPU ou testar no vídeo integrado.                                                                |
| 1 bip longo e<br><br>9 bips curtos     | Falha na memória ROM da BIOS (BIOS corrompida).                                                             | Se a placa possuir _Gigabyte DualBIOS_, aguardar a recuperação automática pela BIOS secundária; caso contrário, realizar o Clear CMOS (CLR_CMOS) ou utilizar o recurso _Q-Flash Plus_ (se suportado pelo modelo). |
| Bips curtos contínuos                  | Falha na alimentação elétrica (fonte) ou curto/falha na placa-mãe.                                          | Desconectar periféricos e cabos internos não essenciais, conferir os conectores ATX 24 pinos e ATX 12V (CPU), testar outra fonte de alimentação e verificar se há curto no gabinete.                              |
| Bips longos contínuos                  | Memória RAM mal encaixada ou não detectada.                                                                 | Desligar da tomada, pressionar firmemente os pentes de RAM até ouvir o clique das travas e consultar o manual Gigabyte para os slots prioritários (geralmente DDR4_A2 / DDR5_A2 e B2).                            |
| 5 bips curtos<br><br>(padrão AMI UEFI) | Falha no processador (CPU) ou incompatibilidade de versão da BIOS com o processador.                        | Verificar instalação física da CPU e do cooler (CPU_FAN), conferir o cabo EPS 12V de energia do processador e validar se a versão da BIOS instalada suporta a geração da CPU.                                     |

3. **Prevenção:**

- Manter _speakers_ instalados nos gabinetes para facilitar o diagnóstico rápido em bancada ou atendimento presencial.
- Consultar a tabela de compatibilidade de CPU/RAM (QVL) no site da Gigabyte antes de realizar _upgrades_ de processador ou memória.
- Evitar interrupções de energia durante atualizações de BIOS, utilizando _nobreak_ e o utilitário oficial _Q-Flash_ ou _GCC_ (_Gigabyte Control Center_).
- Registrar no chamado o modelo exato da placa-mãe Gigabyte (ex.: B550M AORUS ELITE ou H610M H), a revisão (Rev. 1.0, 1.1, etc.) e o padrão de bip ouvido antes de escalar o atendimento.