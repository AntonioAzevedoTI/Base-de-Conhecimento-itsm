**KB – 1001: BIPS DE INICIALIZAÇÃO – SOLUÇÃO**

**ID Incidente:** INC-HW-0001

**Categoria:** _Hardware_ / Inicialização / Suporte N1 e N2

**Público-Alvo:** Analista de Suporte N1, N2 e _Field Service_

**Data:** 28/11/2026

**Resumo:**

Guia rápido de referência para identificar padrões sonoros de bips durante o POST e aplicar diretamente a causa provável e a solução correspondente.

1. **Objetivo e Escopo:**

Padronizar e agilizar o diagnóstico de bips de inicialização em _desktops_ e _notebooks_, reduzindo o tempo médio de atendimento (MTTR) e evitando trocas desnecessárias de peças. Associando cada padrão de bip à sua causa mais comum e à ação corretiva recomendada.

2. **Passos para o diagnóstico:**

**\[ \]** **Registrar o padrão sonoro:** anotar quantidade de bips, duração (curtos ou longos), intervalos e se há repetição contínua.

**\[ \] Aplicar a matriz de bips abaixo:** localizar o padrão mais próximo e executar a solução indicada.

Matriz de Bips: Causa e Solução.

| **Padrão de Bip**                           | **Causa**                                                                           | **Solução**                                                                                                                                                     |
| ------------------------------------------- | ----------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Bips contínuos                              | Falha na memória RAM, problema de alimentação/fonte ou curto/falha na placa-mãe.    | Desligar da tomada, remover/limpar os contatos da RAM e testar um pente por vez; se persistir, testar fonte/alimentação ou acionar garantia/troca de placa-mãe  |
| 1 bip longo e 3 bips curtos                 | Falha na placa de vídeo (GPU) ou mal contato no slot/módulo de vídeo.               | Desligar da tomada, remover e reencaixar a placa de vídeo (ou limpar contatos); se houver vídeo _onboard_, testar sem a GPU dedicada                            |
| 3 bips curtos (ou sequência curta repetida) | Erro de leitura/contato na memória RAM ou falha no módulo de RAM.                   | Retirar os pentes de RAM, limpar os contatos com borracha macia/limpa-contato e testar cada pente isoladamente em diferentes slots                              |
| 1 bip longo contínuo                        | Falha de memória RAM não detectada ou mal encaixada.                                | Reencaixar os pentes de RAM firmemente nos slots; caso o equipamento tenha mais de um pente, testar um por vez                                                  |
| 2 bips curtos                               | Erro de paridade na memória RAM ou falha na configuração da BIOS/CMOS.              | Testar/limpar os módulos de RAM e executar o reset de BIOS/CMOS (via _jumper_, botão ou remoção da bateria CR2032 com o cabo desconectado)                      |
| Sem bips, mas ventoinhas giram / sem vídeo  | Falha crítica na placa-mãe, CPU, alimentação auxiliar ou bloqueio de inicialização. | Verificar cabos de energia internos (CPU/placa-mãe), resetar BIOS/CMOS e testar componentes essenciais isolados; se continuar, escalar para troca de _hardware_ |

**Observação:** Os códigos sonoros podem variar conforme o fabricante da BIOS/UEFI (AMI, Award, Phoenix) ou do _notebook_ (Dell, HP, Lenovo), servindo esta tabela como guia inicial de triagem.

3. **Causa Identificada:**

Mal contato nos módulos de memória RAM, oxidação nos conectores, falha em módulo de RAM ou placa de vídeo, instabilidade de alimentação ou configuração corrompida na BIOS/UEFI que impede a conclusão do POST.

4. **Solução Aplicada:**
  1) Remoção de periféricos e limpeza/reencaixe dos módulos de memória RAM em slots testados.
  2) Reencaixe da placa de vídeo (ou teste sem ela, quando aplicável) e conferência dos cabos de energia internos.
  3) Execução do _clear_ CMOS/reset de BIOS quando necessário e reconfiguração de data/hora e modo de _boot_.
  4) Substituição do componente defeituoso (módulo de RAM, placa de vídeo, fonte ou placa-mãe) caso o erro persista no isolamento.

5. **Prevenção:**

- Realizar manutenção preventiva periódica nos equipamentos (limpeza interna e verificação de conexões).
- Manter proteção elétrica adequada, uso de réguas de proteção/_nobreaks_ reduz os picos e quedas de energia.
- Registrar no chamado o código exato do bip e o teste realizado antes de escalar para troca de _hardware_.
