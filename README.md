# Dashboard Agência Shopee (SPX)

Sistema que desenvolvi para agilizar a operação diária de uma agência parceira da Shopee (SPX Service Point).

Na rotina de balcão, receber centenas de pacotes, separar devoluções, conferir a carga dos entregadores e gerar etiquetas térmicas direto no navegador costuma ser lento e sujeito a erro de bipagem. Criei este aplicativo justamente para deixar esse fluxo rápido com leitor de código de barras USB, validação na hora e impressão direta em ZPL.

**Testar agora no navegador (Web Demo, sem instalar nada):**  
https://torugoti.github.io/Shopee-Agency/

**Baixar versão Desktop para Windows:**  
Disponível na aba [Releases](https://github.com/TorugoTI/Shopee-Agency/releases) deste repositório.

---

## O que o sistema faz na prática

- **Bipagem contínua no balcão (Tela 1):** o campo de leitura mantém o foco automático para o leitor USB, normaliza códigos para caixa alta, bloqueia leituras duplicadas e separa automaticamente **Postagens** de **Devoluções** (prefixo `DEV`).
- **Central de etiquetas e impressão (Tela 2):** gera o código **ZPL II** do lote, exibe uma prévia visual da etiqueta térmica, envia direto para a impressora térmica pelo serviço local (`turtle`) e permite salvar um backup `.TXT` com os códigos e o ZPL caso a impressora fique fora do ar.
- **Conferência de entregadores (Tela 3):** fila separada para bipar os volumes de saída por rota e motorista, consolidando tudo em um manifesto de saída pronto para impressão.
- **Dois modos de exibição (`Design` ⇄ `Site Shopee SPX`):** botão de alternância no topo para usar tanto o painel próprio quanto o layout no estilo do portal SPX em modo restrito — liberando apenas as abas de Postagem/Devolução, Impressão Turtle e Conferência de Entregador, com todas as demais abas administrativas bloqueadas.
- **Atualização automática pelo GitHub Releases:** o aplicativo verifica automaticamente se há uma versão mais nova publicada em Releases, baixa o instalador com barra de progresso e aplica a atualização direto pelo app.
- **Modo Demonstração + Modo Oficial por Convite:**
  - Qualquer pessoa pode testar o fluxo completo pela **Web Demo** ou pelo **Modo Demonstração** dentro do aplicativo desktop.
  - O **Modo Oficial** (conexão autenticada no portal **Shopee Parceiro** `sp.spx.shopee.com.br`) é protegido por **Código de Convite assinado digitalmente (Ed25519)** vinculado à máquina.

---

## Como solicitar um Código de Convite (Modo Oficial)

1. Baixe e instale a versão Windows na aba [Releases](https://github.com/TorugoTI/Shopee-Agency/releases).
2. Abra o aplicativo — você já pode testar tudo no **Modo Demonstração** imediatamente.
3. Para liberar o **Modo Oficial (Shopee Parceiro)**, copie o **ID da Máquina** exibido na tela inicial do aplicativo e clique em **Solicitar Código de Convite** (ou envie diretamente para o e-mail abaixo).

---

## Arquitetura e tecnologias

O aplicativo desktop é distribuído de forma compilada (código-fonte completo mantido em repositório privado) e foi construído com:

- **Front-end:** React 19, Vite 7 e CSS puro responsivo.
- **Desktop / Back-end:** Rust com Tauri v2 (`WebviewWindow`, `cookies_for_url`, `reqwest`, `tokio`) e validação criptográfica local em **Ed25519** (`ed25519-dalek` + `sha2` + `winreg`).
- **Impressão térmica:** Bridge local em Node.js + Express comunicando com a API nativa `winspool.Drv` do Windows para enviar bytes RAW ZPL direto para impressoras térmicas, sem conversão lenta de PDF.

---

## Contato

Desenvolvido por **Victor Pereira**  
E-mail: victor.ti.pereira@gmail.com  
GitHub: https://github.com/TorugoTI/Shopee-Agency
