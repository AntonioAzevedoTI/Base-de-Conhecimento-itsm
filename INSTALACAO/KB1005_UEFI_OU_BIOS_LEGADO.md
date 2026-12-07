**KB – 1005: Diagnóstico de Firmware (UEFI ou BIOS LEGADO) e Conversão para GPT**

**Última Atualização:** 07/12/2026

**Categoria:** Instalação / Manutenção / Firmware / Inicialização / Suporte N1 e N2 / Field Service

**Público-Alvo:** Analista de Suporte N1, N2 / Field Service

**Tempo Estimado:** 10 a 20 minutos (varia conforme o desempenho do disco e necessidade de backup)

1. **Resumo:**

Procedimento técnico para identificar o modo de inicialização atual do equipamento (UEFI ou BIOS Legado / CSM), validar o estilo de partição do disco (GPT ou MBR) e realizar a conversão segura de MBR para GPT antes de habilitar o modo UEFI ou migrar para o Windows 11.

2. **Objetivo e Escopo:**

Evitar falhas de boot ("No Bootable Device" ou "Operating System Not Found") causadas pela alteração incorreta entre Legacy e UEFI no setup da BIOS, além de padronizar a preparação de estações de trabalho para requisitos modernos de segurança (Secure Boot e TPM 2.0).

3. **Matriz de Decisão Técnica (Referência Rápida):**

| **Critério**               | **UEFI (Padrão Moderno)**                        | **BIOS Legado / CSM**<br><br>**(Modo de Compatibilidade)**                               |
| -------------------------- | ------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| Estilo de Partição de Boot | **GPT**<br><br>_(GUID Partition Table)_          | **MBR** _(Master Boot Record)_                                                           |
| Limite de Tamanho do Disco | Acima de 2 TB (até 9,4 ZB)                       | Até 2 TB para inicialização                                                              |
| Quantidade de Partições    | Até 128 partições primárias                      | Máximo de 4 partições primárias                                                          |
| Recursos de Segurança      | Suporta **Secure Boot** e TPM 2.0                | Sem suporte nativo a Secure Boot                                                         |
| Compatibilidade de SO      | Windows 10, Windows 11 (obrigatório)             | Windows 7, Windows 10 e sistemas legados                                                 |
| Quando Utilizar            | Equipamentos modernos ou elegíveis ao Windows 11 | Hardware legado (ex.: 3ª/4ª geração sem suporte estável a UEFI puro) ou sistemas antigos |

**Nota:** Em equipamentos de gerações intermediárias (ex.: 3ª a 5ª geração Intel), o firmware pode operar com UEFI + CSM (Compatibility Support Module) ativado. Placas-mãe recentes geralmente já removem o suporte a CSM, exigindo UEFI puro.

4. **Passo a Passo para Diagnóstico e Conversão:**

**Fase A: Identificar o Modo de BIOS e o Estilo de Partição Atual**

- Pressionar **Win + R**, digitar **msinfo32** e pressionar **Enter**.
- Localizar o campo **Modo da BIOS** na aba Resumo do Sistema:

Se exibir UEFI, o sistema já opera no padrão moderno.

Se exibir Herdado (Legacy), o sistema está iniciando via emulação/modo antigo.

- Para confirmar o estilo de partição do disco pelo terminal, abrir o Terminal (Administrador) e executar o comando:

Get-Disk | Select-Object Number, FriendlyName, PartitionStyle

A coluna PartitionStyle indicará MBR ou GPT.

**Fase B: Converter o Disco de MBR para GPT sem Perda de Dados (Quando Aplicável)**

**Atenção:** Nunca altere o modo de boot de _Legacy_ para _UEFI_ no setup da BIOS antes de converter o disco para GPT, pois o Windows deixará de iniciar. Realizar backup preventivo de arquivos críticos antes da execução.

- Abrir o terminal (Administrador)
- Validar se o disco atual atende aos requisitos de conversão (máximo de 3 partições primárias e espaço livre suficiente no final do disco) usando o comando:

mbr2gpt /validate /allowFullOS

O terminal deve retornar a mensagem: MBR2GPT: Validation completed successfully.

- Executar a conversão do disco do sistema para GPT usando o comando:

mbr2gpt /convert /allowFullOS

O terminal confirmará a criação da partição EFI (ESP) e exibirá Conversion completed successfully.

**Fase C: Alterar o Modo de Inicialização no Setup da BIOS**

- Reiniciar o computador e acessar o setup da BIOS/UEFI.
- Navegar até a aba **Boot.**
- Alterar a opção **Boot Mode** / **UEFI/Legacy Boot** de Legacy (ou CSM) para **UEFI Only** (desabilitar o _CSM Support_, se necessário).
- Habilitar o **Secure Boot** na aba _Security_ ou _Boot_ (caso o destino seja o Windows 11).
- Salvar as alterações e sair (F10 -> _Yes_).

Verificação: O Windows deve iniciar normalmente e o comando msinfo32 passará a exibir **Modo da BIOS: UEFI**.

5. **Pós Procedimento e Checklist:**

- \[ \] **Confirmar modo UEFI ativo:** Validar via msinfo32 se Modo da BIOS consta como UEFI e Estado da Inicialização Segura está Ativado (quando aplicável).
- \[ \] **Validar integridade de arquivos:** Verificar se os diretórios do usuário e aplicativos corporativos abrem sem erros após a conversão.
- \[ \] **Documentar no chamado:** Registrar o estado anterior (Legacy/MBR) e o estado final (UEFI/GPT) no histórico do atendimento.

6. **Boas Práticas e Prevenção:**

- **Avaliação de Hardware Legado:** Antes de forçar a migração para UEFI em máquinas antigas, verificar no site do fabricante se há suporte oficial de drivers e firmware estável.
- **Padronização de Novas Instalações:** Ao criar mídias de instalação USB (via Rufus ou Media Creation Tool), selecionar o esquema de partição **GPT** e sistema de destino **UEFI (não CSM)** para todas as estações compatíveis.