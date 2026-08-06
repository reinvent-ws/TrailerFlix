<p align="center">
  <img width="480" height="258" alt="Gravação de Tela 2026-06-24 101923" src="https://github.com/user-attachments/assets/778ed47a-2f7a-4600-9248-4a8c48033983" />
</p>

---

# 🎬 TrailerFlix — Portal de Trailers de Cinema

O **TrailerFlix** é uma plataforma web moderna e responsiva projetada para entusiastas do cinema assistirem e navegarem pelos últimos trailers de filmes e séries em cartaz. Com uma interface inspirada nos principais serviços de streaming atuais, o projeto combina fluidez visual, troca instantânea de conteúdos e um sistema automatizado de reprodução contínua.

**TrailerFlix** is a modern and responsive web platform designed for movie enthusiasts to watch and browse the latest trailers for films and series currently showing. With an interface inspired by today's leading streaming services, the project combines visual fluidity, instant content switching, and an automated continuous playback system.

---

## 🚀 Funcionalidades Principais

* **Player de Vídeo Integrado:** Incorporação otimizada do player do YouTube operando de forma 100% dinâmica.
* **Modo de Reprodução Contínua (Autoplay/Loop):** Quando um trailer chega ao fim, o sistema sorteia e inicia automaticamente o próximo conteúdo do catálogo, garantindo uma experiência contínua.
* **Troca Dinâmica de Contexto:** Ao clicar em qualquer pôster do catálogo, o trailer principal, o logotipo flutuante e o plano de fundo desfocado (blur background) da aplicação mudam instantaneamente.
* **Mini-Modal de Logotipo Flutuante:** Efeito interativo que rastreia o movimento do cursor do mouse, exibindo o logotipo transparente do filme ao passar o ponteiro por cima dos pôsteres.
* **Catálogo Orientado a Dados:** Toda a lista de filmes, vídeos, imagens de pôsteres e logotipos é gerenciada de forma limpa através de um arquivo `movies.json` descentralizado.
* **Otimização de Performance:** Consumo inteligente de memória RAM através da destruição de instâncias ociosas do player e carregamento preguiçoso (*lazy loading*) dos pôsteres.

---

## 🛠️ Tecnologias Utilizadas

O projeto foi construído utilizando tecnologias web puras (Vanilla Architecture) para garantir máxima performance, leveza e facilidade de manutenção:

* **HTML5:** Estruturação semântica do layout e divisão de áreas fixas de exibição.
* **CSS3:** Estilização moderna, uso de Flexbox/Grid layouts, efeitos de desfoque de fundo (`backdrop-filter: blur`), transições suaves de opacidade e design voltado a dashboards de entretenimento.
* **JavaScript (ES6+):** Manipulação assíncrona do DOM, consumo de arquivos JSON locais via `Fetch API` e gerenciamento avançado de eventos do mouse.
* **YouTube Iframe Player API:** Integração com a API oficial do Google para controle de estados do player (Reproduzindo, Pausado, Finalizado).
* **Lucide Icons:** Biblioteca de ícones vetoriais modernos e minimalistas para a barra de navegação lateral.

---

## 📦 Estrutura de Arquivos do Projeto

```text
├── home.html          # Página principal estruturada e indexação de scripts
├── styles.css         # Estilização completa, animações e regras de layout
├── script.js          # Lógica do catálogo, API do YouTube e eventos flutuantes
└── movies.json        # Banco de dados local contendo os metadados dos filmes
```

---

<p align="center">
  <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/64715285-2dfc-4f3a-9b7f-d88909816728" />
</p>
