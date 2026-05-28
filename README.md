# 🚀 Nebula Arcade

> Portal de jogos online estilo Friv com design cyberpunk futurista. 5 jogos completos rodando diretamente no navegador — sem downloads, sem instalação!

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

![Nebula Arcade Preview](https://img.shields.io/badge/🎮-5%20Jogos%20Completos-b026ff)

---

## 🎮 Jogos Incluídos

| Jogo | Gênero | Descrição |
|------|--------|-----------|
| **Space Shooter** | Ação | Defenda a galáxia de hordas alienígenas! Nave com tiros automáticos, 4 tipos de inimigos e power-ups. |
| **Neon Snake** | Arcade | O clássico cobrinha com estilo cyberpunk. Grid neon, comida especial e controle por swipe. |
| **Cyber Breaker** | Puzzle/Ação | Destrua blocos coloridos com física realista. Paddle neon, power-ups e níveis progressivos. |
| **Void Runner** | Endless Runner | Corra pelo vazio espacial! Pule, abaixe e desvie de obstáculos enquanto coleta cristais. |
| **Neon Pong** | Esporte | O clássico Pong vs IA com visual futurista. Power-ups, velocidade progressiva e efeitos neon. |

---

## ✨ Funcionalidades

- 🎯 **5 jogos completos** em HTML5 Canvas
- 🔊 **Sistema de áudio** via Web Audio API (sem arquivos externos)
- ✨ **Partículas e efeitos visuais** em todos os jogos
- 🏆 **Ranking global** com filtros por jogo e período
- 👤 **Sistema de login/cadastro** com persistência LocalStorage
- 📱 **100% responsivo** — desktop, tablet e mobile
- 🎨 **Design cyberpunk** com glassmorphism e neon glow
- ⚡ **Zero dependências** — funciona 100% offline
- 🖱️ **Controles múltiplos** — teclado, mouse e touch

---

## 🚀 Como Jogar

### Opção 1: Online (GitHub Pages)
Acesse: `https://SEU-USUARIO.github.io/nebula-arcade`

### Opção 2: Local
```bash
# Clone o repositório
git clone https://github.com/SEU-USUARIO/nebula-arcade.git

# Entre na pasta
cd nebula-arcade

# Abra no navegador (qualquer um dos métodos)
# Método 1: Duplo clique em index.html
# Método 2: Servidor local
python -m http.server 8000
# Acesse: http://localhost:8000
```

---

## 🏗️ Arquitetura

```
nebula-arcade/
├── index.html              # Página principal
├── styles.css              # Estilos cyberpunk
├── js/
│   ├── main.js             # Entry point e UI controller
│   ├── core/
│   │   ├── AudioSystem.js  # Motor de áudio Web Audio API
│   │   ├── ParticleSystem.js # Sistema de partículas
│   │   ├── Storage.js      # Gerenciamento LocalStorage
│   │   └── Utils.js        # Funções utilitárias
│   └── games/
│       ├── SpaceShooter.js # Jogo 1
│       ├── NeonSnake.js    # Jogo 2
│       ├── CyberBreaker.js # Jogo 3
│       ├── VoidRunner.js   # Jogo 4
│       └── NeonPong.js     # Jogo 5
```

---

## 🎨 Design System

| Elemento | Valor |
|----------|-------|
| **Background** | `#0a0a12` (preto espacial) |
| **Primário** | `#b026ff` (roxo neon) |
| **Secundário** | `#00d4ff` (azul neon) |
| **Acento** | `#ff00aa` (rosa neon) |
| **Sucesso** | `#00ff88` (verde neon) |
| **Perigo** | `#ff3366` (vermelho neon) |
| **Fonte Títulos** | Orbitron (Google Fonts) |
| **Fonte Corpo** | Rajdhani (Google Fonts) |

---

## 🎯 Requisitos Técnicos

- Navegador moderno com suporte a ES6 Modules
- Chrome 61+, Firefox 60+, Safari 11+, Edge 16+
- Web Audio API para sons
- Canvas 2D para renderização dos jogos
- LocalStorage para persistência de dados

---

## 📝 Licença

Este projeto está licenciado sob a licença MIT — veja o arquivo [LICENSE](LICENSE) para detalhes.

---

## 🤝 Contribuição

Contribuições são bem-vindas! Sinta-se à vontade para:
- Reportar bugs
- Sugerir novos jogos
- Melhorar o design
- Adicionar traduções

---

## 🙏 Créditos

- Design inspirado em Friv, Miniclip e estética cyberpunk
- Sons gerados proceduralmente via Web Audio API
- Ícones e emojis nativos do sistema

---

<div align="center">
  <br>
  <p>Feito com 💜 e muito código</p>
  <p><strong>© 2026 Nebula Arcade</strong></p>
</div>
