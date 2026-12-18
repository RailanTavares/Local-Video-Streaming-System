<div align="center">

<img src="logo_.png" alt="SYS TV PRO Logo" width="280" />

# SYS TV PRO

**Sinalização digital e rádio interna (In-Store Radio) para lojas, controlada por uma central desktop e exibida em qualquer TV da rede local.**

[![Python](https://img.shields.io/badge/python-3.8+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/flask-2.0+-000000?style=flat-square&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![pywebview](https://img.shields.io/badge/pywebview-3.0+-008080?style=flat-square)](https://pywebview.flowrl.com/)
[![gevent](https://img.shields.io/badge/gevent-SSE-green?style=flat-square)](http://www.gevent.org/)
[![License](https://img.shields.io/github/license/SEU_USUARIO/SEU_REPOSITORIO?style=flat-square&color=2ecc71)](LICENSE)
[![Repo size](https://img.shields.io/github/repo-size/SEU_USUARIO/SEU_REPOSITORIO?style=flat-square&logo=github)](https://github.com/SEU_USUARIO/SEU_REPOSITORIO)

[Recursos](#-recursos) •
[Como funciona](#-como-funciona) •
[Instalação](#-instalação) •
[Uso](#-uso) •
[Solução de problemas](#-solução-de-problemas) •
[Roadmap](#-roadmap)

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

## 🗺️ Roadmap

- [ ] Autenticação na Central de Transmissão
- [ ] Suporte a mais formatos de imagem (`.jpg`, `.gif`) e de mídia
- [ ] Gerenciamento de múltiplas TVs com playlists independentes
- [ ] Empacotamento em executável (PyInstaller)
- [ ] Arquivo `requirements.txt` e/ou Docker

> Ajuste esta lista conforme seus planos reais para o projeto.

---

## 📄 Licença

Distribuído sob a licença **SUA_LICENCA**

---

<div align="center">

Feito com ☕ e Python.
Se este projeto te ajudou, deixe uma ⭐ no repositório!

</div>


</div>
