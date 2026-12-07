**KB – 1003: Instalação em Lote de Programas Pós Formatação (NINITE)**

**Última Atualização:** 07/12/2026

**Categoria:** Instalação / Provisionamento / Pós Formatação / Suporte N1 / Field Service

**Público-Alvo:** Analista de Suporte N1, N2 / Field Service

**Tempo Estimado:** 5 a 15 minutos (varia conforme a velocidade da internet, configuração do equipamento e quantidade de programas)

1. **Resumo:**

Procedimento padronizado para instalar simultaneamente e de forma silenciosa os aplicativos essenciais em desktops e notebooks recém-formatados utilizando o instalador unificado Ninite.

2. **Objetivo e Escopo:**

Reduzir o tempo de preparação de estações de trabalho (staging), garantir a instalação das versões oficiais mais recentes e evitar a instalação acidental de toolbars ou softwares indesejados (bloatwares).

3. **Pré-Requisitos**

- Sistema operacional instalado e atualizado (Windows 10 ou Windows 11).
- Conexão ativa e estável com a internet.
- Conta de usuário com privilégios de Administrador local.

**Pacote Padrão Recomendado (Perfil Corporativo Básico):**

- **Navegadores:** Google Chrome, Mozilla Firefox.
- **Compactadores:** 7-Zip.
- **Leitores de PDF:** Foxit Reader ou SumatraPDF.
- **Comunicação/Reuniões:** Zoom, Microsoft Teams (conforme padrão da empresa).
- **Runtimes/Utilidades:** .NET Desktop Runtime, VLC Media Player.

4. **Passo a Passo da Instalação**

**Fase A: Gerar o instalador personalizado**

- Acessar o site oficial (<https://ninite.com/>).
- Marcar apenas os softwares homologados na lista de Pacote Padrão Recomendado.
- Clicar no botão **Get Your Ninite** para baixar o executável personalizado.

**Fase B: Executar a instalação silenciosa**

- Localizar o arquivo baixado na pasta **Downloads** (ou no pendrive de suporte técnico).
- Clicar com o botão direito sobre o executável e selecionar **Executar como administrador**.
- Aguardar o progresso automático, o Ninite fará o download dos instaladores oficiais em segundo plano, aplicará a configuração padrão (conforme idioma do Windows) e recusará automaticamente ofertas adicionais.

5. **Pós Instalação e Checklist**

- \[ \] Clicar em **Show details** na janela do Ninite ao final do processo para confirmar que todos os itens constam com status OK.
- \[ \] Fechar o instalador e verificar se os atalhos e aplicativos abrem normalmente no Menu Iniciar.
- \[ \] Armazenar o executável gerado no repositório/pendrive de suporte (o mesmo arquivo sempre baixa as versões mais atualizadas quando executado novamente).

6. **Boas Práticas e Licenciamento**

- **Uso Corporativo:** A versão web gratuita do Ninite destina-se ao uso pessoal e testes unitários; para implantação em parques corporativos em produção, utilizar o **Ninite Pro** ou ferramentas nativas como o **Winget**.
- **Padronização:** Manter sempre a seleção de aplicativos por perfil de cargo para garantir uniformidade entre as máquinas entregues aos usuários.