**KB – 1004: Instalação em Lote de Programas Pós Formatação (WINGET)**

**Última Atualização:** 07/12/2026

**Categoria:** Instalação / Provisionamento / Pós Formatação / Automação CLI / Suporte N1 e N2 / Field Service

**Público-Alvo:** Analista de Suporte N1, N2 / Field Service

**Tempo Estimado:** 5 a 15 minutos (varia conforme a velocidade da internet, configuração do equipamento e quantidade de programas)

1. **Resumo:**

Procedimento técnico para instalar de forma automatizada e silenciosa os aplicativos corporativos essenciais em estações Windows 10 e Windows 11 recém-formatadas utilizando o **Winget** (Gerenciador de Pacotes do Windows) via terminal.

2. **Objetivo e Escopo:**

Padronizar o provisionamento pós formatação em ambientes corporativos sem custo de licenciamento adicional, reduzindo o tempo de bancada (staging), evitando falhas humanas e garantindo pacotes oficiais validados pela Microsoft.

3. **Pré-Requisitos:**

- Sistema operacional instalado e atualizado (Windows 10 ou Windows 11).
- Conexão ativa e estável com a internet.
- Terminal (PowerShell ou Prompt de Comando) executado com privilégios de **Administrador**.

**Pacote Padrão Recomendado (IDs Oficiais Winget):**

- **Navegadores:** Google.Chrome , Mozilla.Firefox
- **Compactadores:** 7Zip.7Zip
- **Leitores de PDF:** Adobe.Acrobat.Reader.64-bit ou SumatraPDF.SumatraPDF
- **Comunicação/Reuniões:** Zoom.Zoom , Microsoft.Teams
- **Runtimes/Utilidades:** VideoLAN/VLC , Microsoft.DotNet.DesktipRuntime.8

4. **Passo a Passo da Instalação:**

**Fase A: Validar o ambiente e buscar pacotes (Opcional)**

- Clicar com o botão direito no menu **Iniciar** e selecionar **Terminal (Administrador)** ou menu Iniciar, pesquisar Windows PowerShell, clicar com o botão direito sobre ele e executar como Administrador.
- Validar se o Winget está ativo e verificar a versão instalada usando o comando: **winget –version** ( O terminal deve retornar a versão sem mensagem de erro).
- Caso precise consultar o ID exato de algum software adicional, executar a busca usando o comando: winget Search "nome_do_programa" (Válido também para atualizações com o Winget)

**Fase B: Executar a instalação silenciosa**

- No terminal, executar o comando encadeado com os parâmetros de aceite automático de licença e modo silencioso. Exemplo:

winget install --id Google.Chrome -e --silent --accept-package-agreements --accept-source-agreements; winget install --id 7zip.7zip -e --silent --accept-package-agreements --accept-source-agreements; winget install --id Adobe.Acrobat.Reader.64-bit -e --silent --accept-package-agreements --accept-source-agreements; winget install --id VideoLAN.VLC -e --silent --accept-package-agreements --accept-source-agreements

**Nota:** A flag **\-e** garante a correspondência exata do ID do pacote, evitando instalar versões incorretas.

- Aguardar a conclusão de cada download e instalação na tela do terminal até o retorno do cursor de comando.

5. **Pós Instalação e Checklist:**

- \[ \] **Validar pacotes instalados:** Executar o comando **winget list** no terminal para confirmar que todos os programas do pacote constam na lista do sistema.
- \[ \] **Atualizar softwares pré-instalados:** Executar o comando winget upgrade --all --silent --accept-package-agreements --accept-source-agreements para garantir que aplicativos nativos estejam na última versão.
- \[ \] **Testar inicialização:** Abrir os aplicativos principais pelo Menu Iniciar para confirmar que não há pendências de configuração inicial ou bloqueios de firewall.

6. **Boas Práticas e Automação Avançada:**

- **Exportação e Importação via JSON (Escalabilidade):** Configurar uma máquina modelo e exportar toda a lista de programas com o comando:

winget export -o C:\\pacote_padrao.json

Nas máquinas seguintes, basta rodar:

winget install -m C:\\pacote_padrao.json --accept-package-agreements --accept-source-agreements

- **Segurança e Governança:** Utilizar sempre a origem padrão (winget) e evitar repositórios não homologados para manter a conformidade de segurança da empresa.