# Space Invaders

Um clone do clássico Space Invaders feito em JavaScript puro (ES Modules) com renderização em `<canvas>`, sem frameworks ou bibliotecas externas.

![status](https://img.shields.io/badge/status-funcionando-brightgreen)

## 🎮 Como jogar

1. Abra a tela inicial e clique em **Play**.
2. Destrua todos os invasores antes que eles cheguem até você ou colidam com a nave.
3. A cada onda eliminada, o nível aumenta e os invasores ficam mais rápidos.
4. Use os obstáculos (blocos vermelhos) como escudo — eles vão se desgastando com os tiros.
5. Se a nave for atingida, o jogo termina e você pode reiniciar.

### Controles

| Tecla   | Ação                |
|---------|---------------------|
| `A`     | Mover para esquerda |
| `D`     | Mover para direita  |
| `Enter` | Atirar              |

## 🚀 Como rodar o projeto

Como o `index.js` é carregado como **ES Module** (`type="module"`), o navegador bloqueia a execução se você abrir o `index.html` diretamente pelo sistema de arquivos (`file://`). É necessário servir os arquivos por um servidor local.

Escolha uma das opções abaixo:

**Opção 1 — VS Code (mais fácil)**
1. Instale a extensão **Live Server**.
2. Clique com o botão direito em `index.html` → **Open with Live Server**.

**Opção 2 — Node.js**

    npx serve .

Depois acesse o endereço mostrado no terminal (geralmente `http://localhost:3000`).

**Opção 3 — Python**

    python3 -m http.server 8000

Acesse `http://localhost:8000`.

## 📁 Estrutura do projeto

    space-invaders-main/
    ├── index.html              # Estrutura da página e telas (start / game over / HUD)
    ├── .editorconfig           # Padrões de formatação do código
    └── src/
        ├── index.js            # Loop principal do jogo, eventos e regras
        ├── style.css           # Estilos das telas e HUD
        ├── assets/
        │   ├── audios/         # Efeitos sonoros (tiro, hit, explosão, próximo nível)
        │   └── images/         # Sprites (nave, invasor, motor)
        ├── classes/
        │   ├── Grid.js         # Grade de invasores (posicionamento e movimento em bloco)
        │   ├── Invader.js      # Invasor individual (desenho, tiro, colisão)
        │   ├── Obstacle.js     # Obstáculos destrutíveis
        │   ├── Particle.js     # Partículas das explosões
        │   ├── Player.js       # Nave do jogador (movimento, animação do motor, tiro)
        │   ├── Projectile.js   # Projéteis (do jogador e dos invasores)
        │   ├── SoundEffects.js # Gerenciamento de sons
        │   └── Star.js         # Estrelas de fundo (parallax)
        └── utils/
            └── constants.js    # Constantes globais (caminhos de assets, estados do jogo)

## ✨ Funcionalidades

- Grade de invasores com tamanho e velocidade variáveis a cada onda
- Nave com animação de motor em sprite sheet
- Obstáculos destrutíveis que protegem o jogador
- Sistema de partículas para explosões
- Efeitos sonoros para tiro, acerto, explosão e troca de nível
- Pontuação, nível e recorde (high score) exibidos em tempo real
- Fundo com estrelas animadas (efeito parallax)
- Canvas responsivo ao redimensionar a janela

## 📄 Licença

Projeto de estudo/uso pessoal.
