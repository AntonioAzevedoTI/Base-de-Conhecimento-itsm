**KB – 1002: CÓDIGO DE BIPS ASUS (BIOS/UEFI) – SOLUÇÃO**

**ID Incidente:** INC-HW-0002

**Categoria:** _Hardware_ / Inicialização / Placa-mãe Asus / Suporte N1 e N2

**Público-Alvo:** Analista de Suporte N1, N2 e _Field Service_

**Data:** 28/11/2026

**Resumo:**

Guia de referência rápida para identificar códigos sonoros (bips) emitidos pelo _speaker_ de placas-mãe Asus durante o POST e aplicar diretamente a causa provável e a solução correspondente.

1. **Objetivo e Escopo:**

Agilizar o diagnóstico de falhas de inicialização em equipamentos com placas-mãe Asus, associando cada padrão oficial de bip da fabricante à sua causa técnica e à ação corretiva recomendada.

2. **Passos para o diagnóstico:**

**\[ \]** **Confirmar presença do _speaker_:** verificar se o _speaker_ (alto-falante) está conectado ao conector SPEAKER do painel frontal da placa-mãe Asus.

**\[ \] Registrar o padrão sonoro:** anotar a quantidade de bips, a duração (curtos ou longos) e se o padrão se repete.

**\[ \] Aplicar a matriz Asus abaixo:** localizar o código correspondente e executar a solução indicada.

**\[ \] Verificar recursos auxiliares da placa (se aplicável):** em modelos Asus intermediários/avançados, observar também os LEDs de diagnóstico (Q-LED: CPU, DRAM, VGA, BOOT) ou visor Q-CODE caso não haja _speaker_ instalado.

Matriz de Bips Asus: Causa e Solução.

| **Padrão de Bip**                   | **Causa**                                                                                                                                     | **Solução**                                                                                                                                                                                                                                      |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1 bip curto                         | POST concluído normalmente (VGA detectada e inicialização OK pode indicar apenas ausência de teclado ou falha no monitor/cabo de vídeo).      | Verificar se o monitor está ligado e com o cabo HDMI/DisplayPort/VGA bem conectado na saída correta (placa de vídeo dedicada vs. placa-mãe) e conferir conexão do teclado.                                                                       |
| 2 bips curtos                       | Reconhecimento de novo arquivo de BIOS durante recuperação via Asus _CrashFree_ BIOS (ou falha de configuração CMOS/POST em modelos legados). | Aguardar a conclusão da recuperação da BIOS caso esteja usando pendrive/mídia de recuperação; se ocorrer em boot comum, entrar na BIOS (F2 / Del), carregar padrões otimizados (F5) e salvar (F10).                                              |
| 1 bip longo e 2 bips curtos         | Anomalia na memória RAM (memória não detectada ou mal encaixada).                                                                             | Desligar o PC da tomada, remover os pentes de RAM, limpar os contatos dourados com borracha branca/limpa-contato, consultar o manual Asus para os slots recomendados (ex.: A2/B2) e testar um pente por vez.                                     |
| 1 bip longo e 3 bips curtos         | Anomalia na placa de vídeo / GPU (placa gráfica não detectada ou falha na alimentação da GPU).                                                | Desligar da tomada, remover e reencaixar a placa de vídeo no _slot_ PCIe, limpar os contatos e verificar se os cabos de energia auxiliares (6/8 pinos) da fonte estão firmes; se o processador tiver vídeo integrado, testar sem a GPU dedicada. |
| 1 bip longo e 4 bips curtos         | Falha crítica de componente de hardware (geralmente CPU, superaquecimento/CPU Fan ou falha na placa-mãe).                                     | Verificar se o cooler do processador está conectado ao conector CPU_FAN e bem fixado, conferir instalação da CPU, limpar o CMOS (remover bateria CR2032 ou usar jumper CLRTC fora da tomada) e testar componentes essenciais isolados.           |
| Sem bips (com LED de energia aceso) | Falha grave de alimentação, processador, memória ou placa-mãe sem resposta no POST (ou _speaker_ ausente/desconectado).                       | Confirmar se o _speaker_ está conectado corretamente; desconectar periféricos, verificar cabos ATX 24 pinos e EPS 12V (CPU), limpar contatos de CPU/RAM e realizar o _Clear_ CMOS.                                                               |

3. **Prevenção:**

- Manter _speakers_ instalados nos gabinetes corporativos para facilitar a triagem sonora rápida.
- Seguir a ordem de população de slots de memória recomendada no manual da placa-mãe Asus (geralmente A2 e B2 primeiro).
- Realizar limpeza preventiva periódica para evitar oxidação nos contatos de RAM e PCIe e acúmulo de poeira no _cooler_ da CPU.
- Registrar no chamado o modelo exato da placa-mãe Asus e o padrão de bip identificado antes de escalar para N2 ou solicitar troca de peça.