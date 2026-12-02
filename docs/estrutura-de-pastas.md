# Arquitetura de Arquivos do SpaceCVT

## 1. Visão Geral
- **Objetivo:** 
Este documento tem como finalidade orientar os colaboradores atuais e futuros do projeto SpaceCVT quanto aos padrões de nomenclatura, governança de assets e arquitetura de diretórios. Seu propósito é assegurar a padronização, a escalabilidade e a consistência do repositório, facilitando a integração (onboarding) de novos membros e otimizando o fluxo de trabalho contínuo da equipe.

- **Versão do Unity:** 6000.3.10f1

## 2. Árvore de Pastas (Visão Prática)

```
Assets/
├── Content/              # Tudo relacionado a arte do jogo
│   ├── Animations/       # Animações de personagens e objetos
│   ├── Audio/            # Efeitos sonoros e trilha sonora
│   ├── Effects/          # Partículas e efeitos visuais (VFX)
│   ├── Materials/        # Materiais de renderização
│   ├── Models3D/         # Modelos tridimensionais (FBX, OBJ, etc.)
│   ├── Sprites/          # Imagens 2D e elementos visuais
│   ├── Texturas/         # Mapas de textura para os materiais
│   └── UI/               # Elementos da interface de usuário
├── Plugins/              # (Quase) TODOS os pacotes importados
│   └── [NomeDoPackage]/  # Subpastas dedicadas a cada pacote
├── Prefabs/              # Pasta de TODOS os prefabs feitos pela equipe
├── Samples/              # Pasta necessária para o plugin do VR
├── Scenes/               # Cenas presentes no jogo (fases, menus, etc.)
├── Scripts/              # Pasta de TODOS os scripts feitos pela equipe
├── Settings/             # Pasta padrão da Unity para configurações
└── XR/                   # Pasta necessária para o plugin do VR
```

## 3. Detalhamento dos Diretórios

- **<u>Content/:**</u> pasta que contém subpastas relacionadas a arte do jogo, as pastas são: Animations (para tudo relacionado à animações), Audio (para tudo relacionado aos sons e audios), Effects (todos os recursos visuais de pós-processamento, partículas, shaders e efeitos especiais), Materials (para todos os materiais), Models3D (para todos os modelos 3D criados), Sprite (para todas as artes 2D ou sprite criadas manualmente), Texturas (para todas as texturas), UI (Para tudo relacionado à interface gráfica).

- **<u>Plugins/:</u>** essa pasta contém todo pacote externo que é usado no projeto. Dentro dele deve haver somente pastas dos pacotes.

- **<u>Prefabs/:</u>** essa pasta contém todos os prefabs criados manualmente. Deve-se organizar os prefabs por categorias em pastas. (EX: Prefabs --> ModelosRover --> Arquivos prefabs)

- **<u>Samples/:</u>** essa pasta é necessária para o plugin do VR funcionar. Não dever ser mexida.

- **<u>Scenes/:</u>** nessa pasta deve ficar as cenas do jogo. Nomeie-as de acordo com seu interior (EX: Cena_Planetario)

- **<u>Scripts/:</u>** todos os script feitos manualmente devem ser colocados nessa pasta

- **<u>Settings/:</u>** essa pasta é padrão das configurações do projeto da Unity. Não dever ser mexida

- **<u>XR/:</u>** essa pasta é necessária para o plugin do VR funcionar. Não dever ser mexida.

## 4. Regras de Nomenclatura e Convenções

**Prefabs:** PFB_nomeDoPrefab.

**Audio:** A_nomeDoAudio.

**Materiais:** M_nomeDoMaterial.

**Modelos 3D:** nomeDoModelo_model.

**Sprites:** nomeDoSprite_sprite.

**Texturas:** T_nomeDaTextura.

**UI:** UI_nomeDaSprite.

**Cenas:** SC_nomeDaCena.

**Scripts C#:** nomeDaFuncionalidade.