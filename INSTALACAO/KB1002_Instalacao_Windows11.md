**KB – 1002: Guia Passo a Passo – Instalação Limpa do Windows 11**

**Última Atualização:** 26/11/2026

**Categoria:** Sistemas Operacionais / Implantação

**Público-Alvo:** Suporte Técnico / TI Interna

**Tempo Estimado:** 30 a 45 minutos

1. **Objetivo e Escopo:**

Esse artigo orienta sobre como realizar a instalação limpa do Windows 11 em computadores e/ou notebooks novos e/ou formatados, garantindo a conformidade com as diretrizes de segurança da organização.

2. **Pré-Requisitos e Requisitos do Sistema**

Antes de iniciar, certifique-se de que o equipamento atende aos requisitos mínimos:

- **Processador:** 1 Ghz ou mais rápido com 2 ou mais núcleos (64 bits).
- **Memória RAM:** Mínimo de 8 GB (recomendado para desempenho corporativo).
- **Armazenamento:** SSD com pelo menos 64 GB livres.
- **Firmware:** UEFI, compatível com Inicialização Segura (Secure Boot).
- **Segurança:** TPM (Trusted Platform Module) versão 2.0 ativado na BIOS.
- **Materiais necessários:** Pen Drive bootável com a ISO Windows 11 (criado via Media Creation Tool ou Rufus) de no mínimo 8 GB.

**ATENÇÃO / AVISO DE BACKUP:** A instalação limpa apagará todos os dados da unidade selecionada. Garante que o backup dos arquivos do usuário tenha sido realizado antes de prosseguir.

3. **Passo a Passo da Instalação**

**Fase A: Configuração da BIOS/UEFI**

1. Insira o pen drive bootável no computador desligado.
2. Ligue o equipamento e pressione a tecla de atalho do Boot Menu (F12, F8, F11 ou DEL, dependendo do fabricante). Consultar KB-1001.
3. Na BIOS/UEFI:

- Certifique-se de que o **Secure Boot** está ativado.
- Verifique se o **TPM 2.0** (Intel PTT / AMD fTPM) está ativado.

4. Selecione o pen drive como prioridade de boot e salve as alterações.

**Fase B: Instalação do Sistema**

1. Na tela inicial do instalador, selecione o idioma, formato de hora e teclado (ex: Português – Brasil ADNT2). Clique em **Avançar > Instalar Agora.**
2. Digite a chave do produto (Product Key) ou clique em "Não tenho uma chave do produto" (se a licença for digital vinculada à BIOS).
3. Selecione a edição desejada (ex: Windows 11 Home).
4. Aceite os termos de licença.
5. Na tela "Que tipo de instalação você deseja?", escolha Personalizada: **Instalar apenas o Windows (avançado)**.

**Fase C: Particionamento do Disco**

1. Selecione as partições existentes no disco de destino e clique em **Excluir** até restarem apenas unidades com "Espaço Não Alocado".
2. Com o espaço não alocado selecionado, clique em **Avançar**. (O instalador criará automaticamente as partições de sistema necessárias).
3. Aguarde o processo de cópia e instalação dos arquivos (o computador reiniciará automaticamente algumas vezes).

**Fase D: Configuração Inicial Out-of-Box (OOBE)**

1. Selecione a região e a distribuição do teclado.
2. Conecte-se a uma rede Wi-Fi ou cabo de rede.
3. Faça login com a conta corporativa/Microsoft ou selecione "Opções de Entrada" para conta local (se aplicável ao ambiente).
4. Defina as opções de privacidade (desative rastreamento e diagnósticos não essenciais segundo a política interna).
5. **Pós Instalação e Checklist**

Após acessar a área de trabalho, execute a rotina de padronização:

- \[ \] Abrir o **Windows Update** e instalar todas as atualizações e drives pendentes.
- \[ \] Instalar os drives do fabricante (se houver componentes não reconhecidos no Gerenciador de Dispositivos ou Placa de Vídeo se for off board).
- \[ \] Instalar o Software Antivírus corporativo.
- \[ \] Ativar o BitLocker se exigido pela política de segurança da empresa.

5. **Solução de Problemas Comuns (Troubleshooting)**

- **Erro: "Este computador não pode executar o Windows 11"**
  - **Causa:** TPM 2.0ou Secure Boot desativados na BIOS.
  - **Solução:** Acesse a BIOS e certifique-se de ativar o TPM/Intel PPT e o Secure Boot.
- **Nenhum disco rígido é detectado na tela de particionamento:**
  - **Causa:** Falta de driver do computador de armazenamento (ex: Intel RST).
  - **Solução:** Baixe o drive Intel RST, extraia-o no pen drive e clique em "Carregar Driver" durante a etapa de particionamento.