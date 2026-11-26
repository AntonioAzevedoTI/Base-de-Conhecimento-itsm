**KB – 1001: Guia Rápido – Acesso ao Boot Menu e BIOS/UEFI**

**Última Atualização:** 17/10/2026

**Categoria:** Sistemas Operacionais

**Público-Alvo:** Suporte Técnico / TI Interna

**Tempo Estimado:** 1 a 2 minutos

1. **Objetivo e Escopo:**

Esse artigo orienta sobre como realizar o acesso a BIOS/UEFI dos principais fabricantes de computadores e notebooks do mercado, garantindo a conformidade com as diretrizes de segurança da organização.

2. **Requisitos dos Sistemas:**

| **Marca/Fabricante** | **Boot Menu**               | **BIOS/UEFI Setup**       |
| -------------------- | --------------------------- | ------------------------- |
| Acer                 | F12                         | F2                        |
| Asus                 | Esc                         | F2                        |
| Dell                 | F12                         | F2                        |
| Gigabyte             | F12                         | Delete (Del) ou F2        |
| HP                   | Esc > F9                    | Esc > F10                 |
| Lenovo               | F12                         | F1 ou F2                  |
| LG                   | F12                         | F2                        |
| MSI                  | F11                         | Delete (Del)              |
| Multilaser           | F12 (ou Fn + F12)           | F2 ou Delete (Del)        |
| Positivo             | F12 ou F11                  | F2 ou Delete (Del)        |
| Samsung              | Esc                         | F2                        |
| Vaio                 | F11 (ou Botão Assist + F11) | F2 ( ou Botão Assist +F2) |

3. **Dicas Técnicas:**

- **Tecla de Função (Fn):** Em alguns notebooks compactos (como linhas Slim ou Multilaser Legacy), pode ser necessário pressionar simultaneamente a tecla **Fn** + a tecla de atalho (F2, F12, etc) caso as teclas multimídia estejam ativadas por padrão na BIOS.
- **Inicialização Rápida:** Se o Windows estiver carregando rápido demais a ponto de não aceitar o comando da tecla, desative a Inicialização Rápida nas opções de energia do Windows ou utilize o comando de reinicialização avançada (shutdown / r /fw /t 0) direto pelo CMD ou Prompt de Comando.