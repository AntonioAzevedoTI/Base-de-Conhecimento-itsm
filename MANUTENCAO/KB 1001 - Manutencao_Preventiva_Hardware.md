**KB – 1001: MANUTENÇÃO PREVENTIVA ANUAL E LIMPEZA DE HARDWARE – PROCEDIMENTO**

**ID Procedimento:** MNT-PC-2026-01

**Categoria:** Manutenção Preventiva / Hardware Desktop

**Público-Alvo:** Técnico Responsável

**Data:** 26/11/2026

**Resumo:** Procedimento completo de desmontagem, limpeza física, inspeção de componentes, gerenciamento de fluxo de ar e validação pós-montagem para estação de trabalho principal.

1. **Objetivo e Escopo:**

Garantir a longevidade dos componentes, prevenir superaquecimento (thermal throttling) e evitar falhas por acúmulo de poeira ou oxidação nos seguintes itens:

- **Gabinete:** Goldentec GT Gamer P1T1C GT801 (vidro lateral temperado + painel frontal ABS).
- **Placa-Mãe:** ASUS TUF GAMING A520M-PLUS II.
- **Processador e Refrigeração:** AMD Ryzen 5 5500 + Cooler Box original (AMD Wraith Stealth).
- **Memória RAM:** 32 GB DDR4 (2x 16 GB em Dual Channel).
- **Placa de Vídeo:** AMD Radeon RX 6600.
- **Armazenamento:** 1x SSD NVMe 500 GB (Sistema/Windows 11), 1x SSD SATA 240 GB, 1x HDD 500 GB.
- **Fonte:** Husky Sledger 650W (80 Plus Bronze).
- **Refrigeração do Gabinete:** 6 fans totais (3 frontais, 2 superiores, 1 traseiro).

2. **Passos para o Diagnóstico e Execução:**

**Fase 1: Preparação e Segurança**

**\[ \]** Desligar o computador completamente, chavear a fonte Husky Sledger 650W para O (Off) e remover o cabo de energia da tomada.

**\[ \]** Pressionar o botão Power do painel superior por 5 segundos para descarregar capacitores residuais.

**\[ \]** Remover o vidro lateral temperado com cuidado e apoiá-lo sobre superfície macia (nunca em piso frio/cerâmica diretamente).

**\[ \]** Desconectar cabos do painel frontal (USB 3.0 azul, USB 2.0, áudio/mic, Power/Reset) e cabos de energia/dados (SATA do SSD 240 GB e HDD 500 GB).

**Fase 2: Inspeção e Limpeza por Componente**

**\[ \]** **Gabinete e Fluxo de Ar (6 Fans):** Limpar as pás das 3 fans frontais, 2 superiores e 1 traseira. Verificar o sentido do fluxo (Frontais: puxando ar frio para dentro / Superiores e Traseira: exaustão do ar quente para fora). Limpar o painel frontal em plástico ABS sem usar solventes agressivos.

**\[ \]** **Processador (Ryzen 5 5500) e Cooler Box:** Remover o cooler com cuidado (girando levemente antes de puxar para não arrancar o processador travado no soquete AM4). Limpar a pasta térmica antiga do dissipador e do processador com álcool isopropílico e aplicar nova pasta de boa condutividade.

**\[ \]** **Placa-Mãe (TUF A520M-PLUS II) e RAM (2x 16 GB):** Remover poeira da placa com pincel antiestático e ar comprimido. Limpar os contatos dourados dos pentes DDR4 com borracha branca macia ou álcool isopropílico e reinstalar nos slots corretos para manter o Dual Channel.

**\[ \]** **Placa de Vídeo (AMD RX 6600):** Limpar poeira do dissipador e das ventoinhas (segurando as pás para não girarem em falso e gerarem corrente reversa). Verificar se o conector PCIe está limpo e sem empenamento.

**\[ \]** **Armazenamento e Fonte:** Conferir o aperto do parafuso do SSD NVMe 500 GB na placa-mãe. Limpar a grade de entrada de ar da fonte Husky 650W (sem abrir a carcaça da fonte).

**Fase 3: Remontagem e Esquema de Reconexão do Painel Frontal (Pós-Limpeza)**

**\[ \]** Reconectar cabos da fonte (24 pinos ATX, 8 pinos CPU, 8 pinos PCIe da RX 6600 e cabos SATA).

**\[ \]** Reconectar os cabos do F_PANEL e SPEAKER conforme o diagrama abaixo.

| **Conector do Gabinete**               | **Posição na Placa**                        | **Polaridade (+ / -)**                                      | **Observação**                                      |
| -------------------------------------- | ------------------------------------------- | ----------------------------------------------------------- | --------------------------------------------------- |
| POWER LED **+**<br><br>POWER LED **-** | Fileira Superior — Esquerda (1º e 2º pinos) | **Obrigatória:**<br><br>\+ na esquerda<br><br>\- na direita | Se inverter, o LED do botão Power não acende.       |
| POWER SW (Power On/Off)                | Fileira Superior — Direita (3º e 4º pinos)  | Indiferente                                                 | Encaixar com a escrita voltada para cima.           |
| HDD LED **+** / HDD LED **-**          | Fileira Inferior — Esquerda (1º e 2º pinos) | **Obrigatória:**<br><br>\+ na esquerda<br><br>\- na direita | Se inverter, a luz de atividade do disco não pisca. |
| RESET SW                               | Fileira Inferior — Meio (3º e 4º pinos)     | Indiferente                                                 | Deixa o 5º pino da direita (NC) livre.              |
| SPEAKER                                | Bloco SPEAKER (4 pinos acima do F_PANEL)    | **Obrigatória:** Fio vermelho (+) à esquerda                | Conector dedicado separado do bloco                 |

**Fase 4:Validação Pós-Montagem**

**\[ \]** Ligar a chave da fonte Husky 650W e pressionar o botão Power: confirmar acionamento imediato, LED Power aceso, LED HDD piscando e 1 bip curto do Speaker.

**\[ \]** Acessar a BIOS da TUF A520M-PLUS II e validar: 32 GB de RAM reconhecidos (perfil DOCP/XMP ativo), 3 unidades de armazenamento detectadas (NVMe 500 GB, SSD 240 GB, HDD 500 GB) e rotação das 6 fans.

**\[ \]** No Windows 11, testar portas superiores (USB 3.0 azul, USB 2.0, áudio/mic) e monitorar temperaturas em parada e carga por 15 minutos (HWiNFO64).

3. **Pontos de Atenção Identificados (Observações desta Manutenção):**

- (Espaço reservado para você registrar o que notou nesta semana — ex.: ressecamento de pasta térmica, ruído em alguma das 6 fans, folga no painel frontal ABS ou temperaturas acima do esperado).

4. **Ações / Soluções Aplicadas:**

- Desmontagem completa, limpeza física geral, revisão do cabeamento interno e validação de funcionamento do sistema operacional e periféricos.

5. **Prevenção e Periodicidade:**

- **A cada 3 meses:** Limpeza externa rápida dos filtros de poeira, grade da fonte e painel frontal/superior sem desmontar peças.
- **A cada 12 meses:** Repetir este checklist completo, incluindo substituição preventiva da pasta térmica do Ryzen 5 5500 e verificação de saúde dos discos (CrystalDiskInfo) para o SSD SATA e HDD.