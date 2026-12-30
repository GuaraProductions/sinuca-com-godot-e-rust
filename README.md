# Sinuca com Godot e Rust

> Jogo 3D de **Sinuca** desenvolvido na **Godot Engine 4.8** com toda a lógica de gameplay, física de tacada, prévia de trajetória, câmera, interface e IA de bot implementada em **Rust** via **GDExtension (`gdext`)** e **Jolt Physics**.

**Versão do Godot:** Godot 4.8 (`Jolt Physics`) · **Extensão:** Rust (`gdext`, edition 2024)

![Gameplay da Sinuca 3D](docs/media/gameplay.png)

## Sobre o jogo

Projeto de estudo e demonstração prática integrando **Godot 4 + Rust** em um jogo completo de sinuca 3D, contando com:
- **Modos de jogo:** 2 jogadores locais ou partida contra **Bot** com planejamento automático de tacadas ([`bot_player.rs`](guara-rust/src/bot_player.rs) e [`shot_planner.rs`](guara-rust/src/shot_planner.rs)).
- **Prévia de trajetória:** Linha de mira com bola fantasma e direção prevista de impacto ([`trajectory_preview.rs`](guara-rust/src/trajectory_preview.rs) e [`aim_model.rs`](guara-rust/src/aim_model.rs)).
- **Câmera dinâmica e visão livre:** Transição automática para a mira do taco e modo de câmera livre ao redor da mesa ([`camera_rig.rs`](guara-rust/src/camera_rig.rs)).
- **Rack procedural de bolas e caçapas:** Montagem automática do triângulo de bolas a partir de [`balls.glb`](godot-rust-exploration/assets/balls.glb) via [`ball_rack.rs`](guara-rust/src/ball_rack.rs), marcadores numéricos opcionais ([`ball_markers.rs`](guara-rust/src/ball_markers.rs)) e detecção de caçapas ([`pocket.rs`](guara-rust/src/pocket.rs)).

### Menu inicial

![Menu inicial da Sinuca](docs/media/menu.png)

## Controles

| Comando | Ação |
| --- | --- |
| **Mover o mouse** | Mirar o taco |
| **Botão esquerdo (segurar)** | Preparar a tacada |
| **Puxar o mouse para baixo** | Aumentar a força da tacada |
| **Soltar o botão esquerdo** | Dar a tacada |
| **Botão direito (segurar)** | Visão livre (mover o mouse gira a câmera) |
| **Roda do mouse / `W` `A` `S` `D`** | Na visão livre: zoom e movimentação da câmera |
| **`N`** | Mostrar ou ocultar os números das bolas |
| **`R`** | Reiniciar a partida |
| **`Esc`** | Voltar ao menu |

## Requisitos

- **Godot Engine:** 4.8
- **Rust / Cargo:** Toolchain Rust compatível com `edition = "2024"` (`rustup`)

## Como compilar e executar

### 1. Clone o repositório

```bash
git clone https://github.com/GuaraProductions/sinuca-com-godot-e-rust.git
cd sinuca-com-godot-e-rust
```

### 2. Compile a extensão em Rust

```bash
cd guara-rust
cargo build
```

> Para build otimizado (*release*), execute `cargo build --release`. O manifesto [`guara-rust.gdextension`](godot-rust-exploration/guara-rust.gdextension) aponta automaticamente para os binários de **Linux**, **Windows** e **macOS** em `guara-rust/target/`.

### 3. Execute na Godot 4.8

1. Abra a **Godot 4.8**, clique em **Importar** e selecione [`godot-rust-exploration/project.godot`](godot-rust-exploration/project.godot).
2. Pressione **F5** para executar a cena principal [`src/Main.tscn`](godot-rust-exploration/src/Main.tscn).

## Estrutura do Projeto

- [`guara-rust/`](guara-rust/) — Crate Rust da extensão GDExtension:
  - [`Cargo.toml`](guara-rust/Cargo.toml) — Configuração do crate e dependência `godot` (`gdext`)
  - [`src/lib.rs`](guara-rust/src/lib.rs) — Ponto de entrada da `ExtensionLibrary`
  - [`src/game_manager.rs`](guara-rust/src/game_manager.rs) — Regras da partida, turnos e placar
  - [`src/pool_cue.rs`](guara-rust/src/pool_cue.rs), [`src/aim_model.rs`](guara-rust/src/aim_model.rs), [`src/trajectory_preview.rs`](guara-rust/src/trajectory_preview.rs) — Controle do taco, mira e linha de trajetória
  - [`src/ball.rs`](guara-rust/src/ball.rs), [`src/ball_rack.rs`](guara-rust/src/ball_rack.rs), [`src/ball_markers.rs`](guara-rust/src/ball_markers.rs), [`src/pocket.rs`](guara-rust/src/pocket.rs) — Bolas, rack e caçapas
  - [`src/bot_player.rs`](guara-rust/src/bot_player.rs), [`src/shot_planner.rs`](guara-rust/src/shot_planner.rs), [`src/table_query.rs`](guara-rust/src/table_query.rs) — IA do bot e consultas espaciais da mesa
  - [`src/camera_rig.rs`](guara-rust/src/camera_rig.rs), [`src/main_menu.rs`](guara-rust/src/main_menu.rs), [`src/ui.rs`](guara-rust/src/ui.rs), [`src/exit_prompt.rs`](guara-rust/src/exit_prompt.rs) — Câmera e interface
- [`godot-rust-exploration/`](godot-rust-exploration/) — Projeto Godot 4.8:
  - [`project.godot`](godot-rust-exploration/project.godot) — Configurações do projeto e ações de entrada
  - [`guara-rust.gdextension`](godot-rust-exploration/guara-rust.gdextension) — Manifesto multiplataforma da extensão Rust
  - [`src/Main.tscn`](godot-rust-exploration/src/Main.tscn) — Cena principal da sala e mesa de sinuca
  - [`src/Ball/Ball.tscn`](godot-rust-exploration/src/Ball/Ball.tscn), [`src/PoolCue/PoolCue.tscn`](godot-rust-exploration/src/PoolCue/PoolCue.tscn), [`src/Pocket/Pocket.tscn`](godot-rust-exploration/src/Pocket/Pocket.tscn), [`src/Ui/ui.tscn`](godot-rust-exploration/src/Ui/ui.tscn) — Subcenas do jogo
  - [`assets/`](godot-rust-exploration/assets/) — Modelos 3D da sala, mesa e bolas (`.glb` e fontes `.blend`)

## Licença

Este projeto está licenciado sob os termos de [`LICENSE`](LICENSE).
