<div align="center">

<img src="logo_.png" alt="SYS TV PRO Logo" width="280" />

# SYS TV PRO

**Sinalização digital e rádio interna (In-Store Radio) para lojas, controlada por uma central desktop e exibida em qualquer TV da rede local.**

</div>

---

## 📖 Sobre

O **SYS TV PRO** transforma qualquer TV ou dispositivo com navegador em um ponto de sinalização digital e rádio ambiente. Você controla tudo de um único computador (a **Central de Transmissão**) e a TV (o **TV Player**) reage em tempo real, sem recarregar a página.

Ideal para lojas, recepções, salas de espera e qualquer ambiente que precise de vídeos, avisos em letreiro e música ambiente com anúncios programados.

- 🏠 **Local e portátil:** roda na sua rede, sem depender de serviços na nuvem.
- ⚡ **Tempo real:** comandos chegam à TV instantaneamente via SSE.
- 🪶 **Leve:** front-end em HTML, CSS e JavaScript puros, sem frameworks.

<!-- 📸 Adicione aqui capturas de tela do projeto:
<p align="center">
  <img src="docs/screenshots/admin.png" alt="Central de Transmissão" width="48%" />
  <img src="docs/screenshots/player.png" alt="TV Player" width="48%" />
</p>
-->

---

## ✨ Recursos

### 🎮 Central de Transmissão (Painel Admin)

| Recurso | Descrição |
|---|---|
| 📺 **Gestão de playlists** | Crie, ordene e agende playlists de vídeo com repetições e loop automático. |
| ⏰ **Agendamento inteligente** | Defina início e fim para vídeos individuais ou letreiros, que aparecem só quando necessário. |
| 🔊 **Controles em tempo real** | Volume, mudo, avançar e retroceder na playlist, sincronizados com a TV. |
| 🎵 **Hora da Música** | Agende playlists de áudio para usar a TV como rádio interna, com controles completos de reprodução. |
| 📻 **Vinhetas com ducking** | Anúncios de áudio curtos que reduzem automaticamente o volume do conteúdo principal enquanto tocam. |
| 📰 **Letreiro digital (marquee)** | Vários letreiros de texto corrido, personalizáveis (cor, duração, horários), sobrepostos ao vídeo. |
| 📸 **Monitoramento de tela** | Solicite screenshots da TV remotamente para conferir o que está sendo exibido. |
| 🖼️ **Customização** | Envie logotipos e fundos para a tela de descanso ou modo rádio, com fallback automático. |
| 🖥️ **App desktop nativo** | A central abre como aplicação de desktop usando `pywebview`. |

### 📺 TV Player (Cliente)

| Recurso | Descrição |
|---|---|
| 🔄 **Sincronização via SSE** | Reage instantaneamente aos comandos da central, sem recarregar a página. |
| 🎬 **Mídia mista** | Transições fluidas entre modo vídeo (playlists) e modo rádio (música). |
| 📰 **Sobreposições dinâmicas** | Letreiros e vinhetas de áudio alinhados ao conteúdo de fundo. |
| ⏰ **Hora certa visual** | Exibe a hora atual na tela em intervalos configuráveis. |
| 🏷️ **Logo de fallback** | Mostra um logotipo personalizável quando não há conteúdo para reproduzir. |

---
### 📱 NOVA IMPLEMENTAÇÃO  - Controle por Celular (QR Code)

| Recurso | Descrição |
|---|---|
| 📷 **Conexão instantânea** | Clique no botão **Celular** e escaneie o QR Code para abrir o painel móvel no navegador. |
| ✏️ **Edição em mobilidade** | Ajuste a programação e os controles essenciais sem precisar digitar endereços manualmente. |
| 🔐 **Acesso para avaliação** | Permite validar a operação remota com a chave de licença configurada na Release. |

---

## 🚀 Como Usar

### 1. Inicie a Central de Transmissão e Ative a Licença
1. Execute o **SYS TV PRO** no computador principal.
2. **Primeiro uso (ativação):** na tela inicial, informe a **chave de licença** disponibilizada na descrição da **Release** do GitHub para liberar o acesso ao sistema.

### 2. Abra o TV Player na TV
1. Conecte a Smart TV (ou TV Box) à mesma rede local do computador.
2. Descubra o IPv4 do computador na rede (ex.: `192.168.0.15`) e abra no navegador da TV:
   ```text
   http://SEU_IP_DO_PC:PORTA/
