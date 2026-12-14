# 🚀 Astronauta em Marte — Edição Arcade Profissional

Um jogo de ação e plataforma 2D desenvolvido em **HTML5 Canvas** e **JavaScript puro (Vanilla ES6+)**, com física responsiva, áudio procedural via **Web Audio API**, efeitos visuais dinâmicos e suporte completo para **Teclado, Touch (Mobile) e Gamepad**.

---

## 🎮 Sobre o Jogo

Em **Operação Ares • Setor 04**, você controla um astronauta que precisa atravessar um perigoso cânion marciano desde a área de pouso do foguete até a **Base Segura**. Pelo caminho, você deverá gerenciar seu suprimento de oxigênio, utilizar seu jetpack para superar abismos e crateras vulcânicas, desviar de chuvas de meteoros e neutralizar patrulhas alienígenas.

### ✨ Principais Recursos e Mecânicas

* **Física de Plataforma Refinada (*Game Feel*)**:
  * Loop independente de taxa de atualização (*clamped delta-time*).
  * **Coyote Time** e **Jump Buffering** para saltos precisos nas bordas.
  * **Pulo de Altura Variável** (solte o botão antes para saltos curtos).
  * **Jetpack Recarregável**: segure o botão de pulo no ar para planar e ganhar altitude.
  * *Screen Shake*, *Hitstop* nos impactos e câmera suave com *look-ahead*.
* **Combate e Inimigos**:
  * **Blaster de Plasma**: dispare projéteis de energia para eliminar ameaças à distância.
  * **Salto Esmagador**: pule sobre alienígenas e drones para destruí-los e recarregar o jetpack.
  * **Alienígenas Patrulheiros**: patrulham o terreno, entram em estado de alerta e disparam rajadas tazer.
  * **Drones Voadores**: sobrevoam o cânion e miram diretamente na posição do jogador.
* **Perigos Ambientais e Progressão**:
  * **Crateras de Lava** e **Fendas de Vapor Vulcânico** com ciclos de erupção.
  * **Chuva de Asteroides** com indicadores visuais de alerta antecipado no topo da tela.
  * **Checkpoints Ativáveis**: salvam seu progresso ao longo dos 1.750 metros de percurso e restauram parte do oxigênio.
  * **Coletáveis & Sistema de Combo**: colete **Tanques de O₂** para sobreviver e **Cristais Marcianos** em sequência para multiplicar sua pontuação até `8x`.
* **Áudio Procedural Integrado (`SoundEngine`)**:
  * Efeitos sonoros sintetizados em tempo real via **Web Audio API** (sem necessidade de arquivos `.mp3` ou `.wav` externos), incluindo ambiente espacial, propulsores, lasers, explosões e alertas.

---

## 🕹️ Controles

| Ação | Teclado | Mobile (Touch) | Gamepad |
| :--- | :--- | :--- | :--- |
| **Mover para Esquerda / Direita** | `A` / `D` ou `◀` / `▶` | Botões direcionais (`◀` / `▶`) | Analógico Esquerdo / D-Pad |
| **Pular** | `Espaço`, `W` ou `▲` | Botão `PULO/JET` | Botão `A` / `Cross` |
| **Usar Jetpack** | Segurar `Espaço`, `W` ou `▲` no ar | Segurar `PULO/JET` no ar | Segurar `A` / `Cross` no ar |
| **Disparar Blaster** | `Z`, `X`, `J` ou `Enter` | Botão `TIRO` | Botão `X` / `B` |
| **Pausar / Continuar** | `P` ou `Esc` | Botão `⏸` no topo direito | — |
| **Ativar / Silenciar Áudio** | — | Botão `🔊` no topo direito | — |

---

## 🛠️ Arquitetura Técnica

O projeto foi estruturado em um único arquivo autocontido (`missao_marte.html`) para facilitar a distribuição, hospedagem e execução imediata em qualquer navegador moderno:

* **Renderização Responsiva (`VIRTUAL_HEIGHT = 1080`)**: Escala automaticamente para telas *desktop* e *mobile* com suporte a `devicePixelRatio` (Retina/HiDPI) e paralaxe em múltiplas camadas (estrelas, lua Fobos, montanhas distantes, penhascos e solo marciano).
* **Motor de Áudio (`SoundEngine`)**: Utiliza osciladores (`sine`, `square`, `sawtooth`, `triangle`), filtros passa-baixa/banda (`BiquadFilterNode`) e buffers de ruído branco para gerar toda a sonoplastia dinamicamente.
* **HUD Sci-Fi**: Interface em HTML/CSS sobreposta com barras em tempo real para **Oxigênio do Traje**, **Combustível do Jetpack**, **Minimapa de Progresso** com marcadores de checkpoint e **Contador de Combo**.

---

## 🚀 Como Executar

Não há necessidade de instalar dependências, servidores ou etapas de *build*:

1. Baixe ou clone este repositório.
2. Abra o arquivo `missao_marte.html` diretamente em qualquer navegador moderno (**Chrome, Edge, Firefox, Safari**).
3. Clique em **Iniciar Missão** e boa sorte em Marte!

> **Dica para hospedagem:** Você pode publicar o arquivo `missao_marte.html` (renomeando-o para `index.html`, se desejar) gratuitamente no **GitHub Pages**, **Vercel** ou **Netlify**.

---

## 📄 Licença

Este projeto é de código aberto e pode ser modificado, estudado e distribuído livremente.