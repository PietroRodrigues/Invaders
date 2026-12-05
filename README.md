# Invaders

Protótipo de jogo de ação em **3D**, desenvolvido com **Unity e C#**, com foco em sistemas de jogabilidade, perigos ambientais, confrontos com inimigos, pontos de controle, obstáculos móveis e um confronto com chefe.

<!-- MÍDIA:
- inserir GIF ou vídeo curto em docs/media/invaders-gameplay.gif mostrando movimentação, combate, obstáculos e encontro com o chefe.
- inserir captura da arena ou do chefe em docs/media/invaders-boss.png.
Depois de enviar os arquivos para docs/media/, remova somente os delimitadores HTML que envolvem a galeria abaixo para exibi-la.
-->
<!--
<p align="center">
  <img src="docs/media/invaders-gameplay.gif" alt="Demonstração da jogabilidade de Invaders" width="340">
  <img src="docs/media/invaders-boss.png" alt="Arena ou chefe de Invaders" width="340">
</p>
-->

## Visão geral

Invaders é um protótipo no qual o jogador explora um ambiente 3D e enfrenta perigos e desafios de combate. O projeto vai além de uma demonstração básica de movimentação ao reunir diferentes sistemas de jogabilidade em um único projeto Unity.

A versão atual do código inclui sistemas de:

- Projéteis do jogador e sistema de dano
- Alvos destrutíveis
- Perigos ambientais
- Plataformas e obstáculos móveis
- Elevadores
- Pontos de controle
- Chefe com estados de vida e vulnerabilidade
- Ataques de laser do chefe
- Efeitos visuais e impactos dos lasers
- Movimentação do chefe baseada em grade

## Sistemas de jogo

### Combatee

O combate é implementado por componentes C# associados a `GameObject`s do Unity. Os alvos detectam colisões com objetos identificados pela tag `ProjetilPlayer`, enquanto o núcleo do chefe recebe dano de acordo com o valor configurado no projétil. fileciteturn36file0 fileciteturn45file0

### Encontro com o chefe

O chefe é implementado como um sistema de estados. `BossCube` controla a movimentação, os períodos de recarga e vulnerabilidade, a ativação do laser, a detecção de colisões, os efeitos visuais e a transição entre estados de ataque. A movimentação utiliza uma grade delimitada e direções aleatórias; o ataque usa raycasting para determinar o ponto de impacto do laser. fileciteturn34file0

O laser do chefe combina **Visual Effect Graph** do Unity, `LineRenderer`, `CapsuleCollider`, raycasting e efeitos de partículas para criar um ataque cujo tamanho e ponto de impacto podem mudar dinamicamente. fileciteturn34file0

### Perigos do ambiente

O protótipo possui perigos em forma de laser que causam dano periódico ao jogador. Quando disponível, o escudo recebe o dano antes da vida. Um controlador de intervalo impede que o dano seja aplicado a cada quadro. fileciteturn44file0

Os obstáculos móveis são configurados por dados serializáveis, permitindo definir eixos, distância e velocidade de movimento. Os objetos se afastam da posição inicial e retornam a ela, criando padrões reutilizáveis de movimentação do cenário. fileciteturn35file0

O sistema de elevadores utiliza `Vector3.MoveTowards` para deslocar uma plataforma entre duas posições verticais e reage à posição do jogador por meio de eventos de gatilho. fileciteturn43file0

### Pontos de controle

Os pontos de controle detectam o jogador por eventos de gatilho do Unity e armazenam a transformação do ponto de controle no componente do personagem. A ativação também pode liberar uma porta relacionada, conectando a progressão à lógica do cenário. fileciteturn42file0

### Progressão por objetivos

Os alvos são acompanhados por um controlador compartilhado chamado `MoveObstaculos`. Quando todos os alvos configurados são destruídos, o perigo de lava é desativado e a plataforma fica disponível, criando um mecanismo simples de progressão. fileciteturn36file0

## Tecnologias

- **Unity 6 — 6000.0.4f1**
- **C#**
- **Unity Physics / Colliders** — jogabilidade baseada em colisões e gatilhos
- **Raycasting** — direcionamento do laser do chefe e detecção de impacto
- **LineRenderer** — renderização dinâmica do feixe de laser
- **Visual Effect Graph** — efeitos visuais de laser e impacto
- **Coroutines** — movimentação temporizada e animada do chefe
- **Unity GameObjects & Components** — sistemas modulares de jogabilidade
- **Recursos 3D e materiais** — apresentação do ambiente e da jogabilidade

A versão do projeto Unity está configurada como **6000.0.4f1**. fileciteturn12file0

## Estrutura do projeto

```text
Invaders/
├── invaders/
│   ├── Assets/
│   │   ├── GamePlayPrototype/ # Gameplay scripts and prototype systems
│   │   └── ...                # Scenes, materials, effects and assets
│   ├── Packages/              # Unity package configuration
│   └── ProjectSettings/       # Unity project configuration
└── README.md
```

## Como executar o projeto

- Instale o **Unity 6 (6000.0.4f1)**.
- Clone o repositório e abra a pasta `invaders/` pelo Unity Hub.
- Abra a cena principal do projeto no Unity Editor e execute em Play Mode.

A versão do Unity está registrada em `invaders/ProjectSettings/ProjectVersion.txt`. Atualmente, o repositório não documenta um executável pré-compilado nem um fluxo de CI automatizado.

## Conceitos de desenvolvimento

O projeto demonstra o uso de Unity e C# na construção de sistemas de jogabilidade integrados, em vez de mecânicas isoladas. O código explora principalmente **arquitetura baseada em componentes, eventos de colisão e gatilho, transições de estado temporizadas, movimentação procedural, interações físicas e efeitos visuais**.

## Situação atual

Protótipo pessoal de desenvolvimento de jogos. O repositório representa um projeto experimental em Unity e um estudo de desenvolvimento, não um jogo comercial finalizado.