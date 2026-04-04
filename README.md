# Local Video Streaming System 🖥️🎵📰

[![GitHub repo size](https://img.shields.io/github/repo-size/[SEU_NOME_DE_USUARIO]/[NOME_DO_REPOSITORIO]?style=flat-square&logo=github)](https://github.com/[SEU_NOME_DE_USUARIO]/[NOME_DO_REPOSITORIO])
[![License](https://img.shields.io/github/license/[SEU_NOME_DE_USUARIO]/[NOME_DO_REPOSITORIO]?style=flat-square&color=2ecc71&logo=open-source-initiative)]([LINK_PARA_Sua_licença.txt])
[![Python](https://img.shields.io/badge/python-3.8+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/flask-2.0+-000000?style=flat-square&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Webview](https://img.shields.io/badge/pywebview-v3.0+-teal?style=flat-square&logo=visual-studio-code&logoColor=teal)](https://pywebview.flowrl.com/)

<div align="center">
  <img src="logo.png" alt="Local Video Streaming System Logo" width="300" />
</div>

> [Português] Uma solução completa de sinalização digital e rádio interna local, desenvolvida em Python e Flask. Controle TVs remotamente na sua rede local sem depender da internet. Ideal para supermercados, varejos e redes de comunicação corporativa.

---

[English] A complete local digital signage and in-store audio solution built with Python and Flask. Control TVs remotely on your local network without internet dependence. Perfect for supermarkets, retailers, and corporate communication networks.

---

## ✨ Recursos Principais (Features)

A plataforma é dividida em dois componentes: a **Central de Transmissão (Admin)** e o **TV Player (Client)**.

### 🎮 Central de Transmissão (Painel Admin)

* **📺 Gestão de Playlist:** Crie, ordene e agende playlists de vídeos com repetições e loop automático.
* **⏰ Agendamento Inteligente:** Defina horários específicos (início e fim) para vídeos individuais ou letreiros aparecerem apenas quando necessário.
* **🔊 Controles em Tempo Real:** Ajuste de volume e mudo instantâneos que sincronizam com a TV. Comandos de avançar/retroceder na playlist.
* **🎵 Hora da Música (In-Store Radio):** Agende e gerencie playlists de áudio para transformar a TV em uma rádio interna, com controles de reprodução completos.
* **📻 Vinhetas/Ducking:** Agende anúncios de áudio curtos que sobrepõem o vídeo ou música, reduzindo o volume do conteúdo principal automaticamente (efeito ducking).
* **📰 Letreiro Digital (Marquee):** Adicione múltiplos letreiros de texto corrido (marquee) personalizáveis (cor, duração, horários) sobrepostos ao vídeo.
* **📸 Monitoramento de Tela:** Solicite capturas de tela (screenshots) da TV remotamente para verificar o que está sendo exibido.
* **🖼️ Customização:** Envie logotipos personalizados e fundos para a tela de descanso ou modo rádio. Fallback automático caso não haja logo.
* **🖥️ Aplicação Desktop:** A central abre como uma aplicação nativa de desktop usando `pywebview`.

### 📺 TV Player (Cliente)

* **🔄 Sincronização em Tempo Real (SSE):** O player utiliza Server-Sent Events (SSE) para reagir instantaneamente a comandos da central sem recarregar a página.
* **🎬 Reprodução de Mídia Mista:** Transições fluidas entre modo vídeo (playlists) e modo rádio (música).
* **📰 Sobreposições Dinâmicas:** Exibe letreiros e vinhetas de áudio perfeitamente alinhados com o conteúdo de fundo.
* **⏰ Hora Certa (Visual):** Exibe a hora atual na tela em intervalos configuráveis para utilidade do cliente.
* **Fallback Logo:** Exibe um logotipo personalizável quando não há conteúdo para reproduzir.

## 🛠️ Stack Tecnológico (Stack)

* **Back-end:** Python, Flask, `pywebview`, `gevent`.
* **Front-end (Painel/Player):** HTML5 (Vanilla), CSS3, JavaScript (Vanilla), SSE (EventSource).
* **Mídia:** Vídeos (.mp4, .webm), Áudios (.mp3, .mpeg, .wav), Imagens (.png).

## 🚀 Como Iniciar (Get Started)

O sistema foi desenhado para ser local e portátil.

1.  **Pré-requisitos:** Python 3.8+ instalado.
2.  **Clone o repositório:**
    ```bash
    git clone [https://github.com/](https://github.com/)[SEU_NOME_DE_USUARIO]/[NOME_DO_REPOSITORIO].git
    cd [NOME_DO_REPOSITORIO]
    ```
3.  **Instale as dependências:**
    ```bash
    pip install Flask gevent pywebview
    ```
4.  **Execute a Central:**
    ```bash
    python [NOME_DO_SEU_ARQUIVO_FLASK].py
    ```
    Isso abrirá a aplicação Desktop da Central de Transmissão (`/admin`). O servidor Flask iniciará em `http://0.0.0.0:5000`.

5.  **Acesse o TV Player:**
    Em qualquer TV ou dispositivo conectado à mesma rede local, abra o navegador e acesse:
    ```
    http://[IP_DO_SEU_COMPUTADOR]:5000/
    ```

## 📁 Estrutura de Pastas (Folder Structure)

O sistema cria automaticamente a estrutura de mídia na primeira execução.

```text
/
├── central.py                # Arquivo principal Flask
├── admin.html                # Interface da Central (Admin)
├── index.html                # Interface do TV Player (Cliente)
├── media/                    # [GERADA AUTOMATICAMENTE] Pasta raiz de mídia
│   ├── logos/                # Armazena o logotipo (logo.png)
│   ├── fundos/               # Armazena o fundo do relógio (clock_bg.png)
│   ├── vinhetas/             # Armazena áudios curtos (jingles)
│   ├── musicas/              # Armazena arquivos de música (rádio)
│   └── [videos.mp4...]      # Vídeos da playlist na raiz da pasta media/
└── ... outros arquivos ...
