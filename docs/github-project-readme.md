
# 🕹️ SpaceCVT — Guia de Fluxo de Trabalho e GitHub Projects

Bem-vindo(a) ao guia de contribuição e fluxo de trabalho do **SpaceCVT**!

Para mantermos o desenvolvimento organizado, transparente e eficiente, utilizamos o **GitHub Projects**. Se você nunca usou essa ferramenta antes, não se preocupe: este documento vai te guiar passo a passo.

## 📌 O que é o GitHub Projects?

O GitHub Projects é um quadro visual (no estilo Kanban) que nos ajuda a acompanhar o ciclo de vida das tarefas, entender o status de cada entrega e saber quem é o responsável por cada demanda.

O nosso quadro é estruturado em **5 colunas principais**:

1.  **Backlog:** Ideias, rascunhos e demandas mapeadas que ainda não foram detalhadas ou priorizadas.
    
2.  **Ready:** Tarefas refinadas, com escopo claro e prontas para serem executadas pela equipe.
    
3.  **In Progress:** Tarefas em desenvolvimento ativo.
    
4.  **In Review:** Tarefas em fase de revisão de código (_code review_), validação técnica ou testes.
    
5.  **Done:** Tarefas concluídas e devidamente integradas ao projeto.
    

## 📝 1. Padrão para Criação de Issues

Toda alteração ou funcionalidade no projeto (seja um novo modelo 3D no Blender, um _script_ em C# na Unity, uma interface no Figma ou a correção de um _bug_) **deve possuir uma Issue aberta antes de iniciar o trabalho**.

Para manter a organização e facilitar a busca, utilize obrigatoriamente o padrão de título abaixo:

> `[Escopo/Módulo] Descrição clara da demanda`

### Exemplos Práticos:

-   `[DOCS] Criar Guia de Fluxo de Trabalho (README do GitHub Project)`
    
-   `[3D] Otimizar malha do Rover usando a técnica Low Poly`
    
-   `[VR] Implementar sistema de Snap Zones no chassi do CubeSat`
    
-   `[UI] Criar painel flutuante de tutorial no Figma`
    
-   `[BUG] Corrigir queda de FPS no Laboratório Alfa`
    

**O que incluir na descrição da Issue?** Seja objetivo e claro. Descreva o contexto da demanda, o resultado esperado e adicione checklists com os critérios de aceite. Se for um _bug_, inclua os passos para reproduzi-lo, além de anexar capturas de tela, vídeos ou _logs_, quando aplicável.

## 🚀 2. Passo a Passo: Como Contribuir (Ciclo de Vida da Tarefa)

Siga estas etapas para manter o quadro sempre atualizado e garantir que as automações do GitHub funcionem corretamente.

### Passo 1: Escolha uma Tarefa

Acesse a aba **Projects** do repositório, consulte a coluna **`Ready`** e escolha uma _Issue_ alinhada às suas habilidades.

### Passo 2: Assuma a Responsabilidade (Assign)

Abra a _Issue_ e, no menu lateral direito, adicione seu usuário no campo **Assignees**. Isso sinaliza à equipe que você assumiu a demanda e evita retrabalho.

### Passo 3: Mova para “In Progress”

Arraste o cartão da coluna **`Ready`** para a coluna **`In Progress`**.

### Passo 4: Crie a sua Branch

Caso a tarefa envolva alterações no código-fonte ou em ativos do projeto, crie uma _branch_ a partir da branch principal (`main` ou `dev`) seguindo uma nomenclatura descritiva:

-   `feature/snap-zones-cubesat`
    
-   `fix/bug-colisao-rover`
    
-   `ui/tutorial-interface`
    
-   `sound/grab-effect`
    
-   `hotfix/camera-fix`
    

### Passo 5: Execute o Trabalho e Faça o Commit

Desenvolva a solução na Unity, Blender, Figma ou no código. Faça _commits_ periódicos com mensagens claras sobre o que foi realizado.

> **Nota:** Para demandas puramente conceituais ou administrativas que não exijam alteração de arquivos no repositório, registre o progresso e o resultado final diretamente nos comentários da própria _Issue_ (utilizando links, imagens ou textos descritivos).

### Passo 6: Abra o Pull Request (PR) e Ative a Automação 🪄

Ao concluir as alterações, envie sua _branch_ para o GitHub e abra um **Pull Request**.

Para que o GitHub feche a _Issue_ e atualize o quadro automaticamente, **vincule a Issue na descrição do PR** utilizando uma das palavras-chave padrão do GitHub seguidas do número da _Issue_ (ex.: `#12`):

-   `Closes #12`
    
-   `Fixes #12`
    
-   `Resolves #12`
    

### Passo 7: Revisão e Conclusão (Done)

A equipe revisará suas alterações. Assim que o Pull Request for aprovado e o _merge_ for realizado na _branch_ principal:

1.  A _Issue_ associada será encerrada automaticamente pelo GitHub.
    
2.  O cartão correspondente será movido automaticamente para a coluna **`Done`**.
    

_(Obs.: Caso a demanda tenha sido tratada sem a abertura de um PR, lembre-se de fechar a Issue e movê-la manualmente para a coluna **`Done`** após a validação da equipe)._

## 🏷️ 3. Dicionário de Labels (Etiquetas)

As etiquetas facilitam a filtragem visual e a categorização rápida dos cartões no quadro. Utilize as opções padrão do projeto:

-   🟩 **`enhancement`** / **`feature`**: Implementação de novas funcionalidades ou recursos no sistema.
    
-   🟥 **`bug`**: Problemas, falhas ou comportamentos incorretos que precisam de correção.
    
-   🟦 **`documentation`**: Criação, atualização ou revisão de documentações, relatórios e guias.
    
-   🟪 **`good first issue`**: Tarefas introdutórias e de baixa complexidade, ideais para novos integrantes da equipe.
    

## 🔬 4. Critérios de Revisão e Qualidade

Para garantir que o ecossistema do **SpaceCVT** permaneça estável, performático e sem travamentos no Meta Quest 3, toda tarefa que estiver na coluna **`In Review`** deve cumprir os seguintes critérios antes de ser movida para **`Done`**:

-   **Aprovação de Revisores:** Pelo menos **1 revisor principal** (membro da equipe ou orientador) deve revisar e aprovar o _Pull Request_.
    
-   **Sem Erros de Compilação:** O projeto Unity 6 deve compilar perfeitamente, sem erros de _script_ (C#) ou dependências quebradas dos pacotes OpenXR / XR Interaction Toolkit.
    
-   **Preservação de Performance:** Alterações em modelos 3D ou cenários não devem quebrar a otimização _Low Poly_, mantendo a taxa de quadros (FPS) estável para prevenir o desconforto visual (_motion sickness_).
    
-   **Resolução de Comentários:** Todos os questionamentos ou sugestões apontados durante a revisão do PR devem ser respondidos ou implementados.
    
-   **Branch Atualizada:** A _branch_ da tarefa deve estar sincronizada com a _branch_ principal e livre de conflitos de _merge_.
    

## 📊 5. Campos Personalizados (Custom Fields)

Os _Custom Fields_ ajudam a priorizar tarefas e a planejar a complexidade e o tempo de cada entrega. Eles devem ser preenchidos no menu lateral do cartão antes de a tarefa ser movida da coluna `Backlog` para `Ready`:

### 🎯 **`Priority` (Prioridade)**

Indica a urgência de resolução da demanda:

-   🟣  **Urgent:** Bugs críticos que travam a aplicação, falhas no Meta Quest 3 ou entregas prioritárias com prazo imediato.
    
-   🔴 **High:** Tarefas de grande importância que devem ser priorizadas, como preparar a _build_ mais recente para uma demonstração ou evento.
    
-   🟡 **Medium:** Funcionalidades normais do planejamento (ex.: novas Snap Zones, ajustes de áudio ou refatoração de scripts).
    
-   🟢 **Low:** Ajustes estéticos secundários, pequenas melhorias visuais no Figma ou atualizações de documentação.
    

### 📐 **`Size` (Tamanho da Entrega — T-Shirt Size)**

Ajuda a visualizar a estimativa temporal de duração da tarefa:

-   **`XS` (Extra Small):** Alterações muito pequenas e pontuais que podem ser resolvidas em poucas horas.
    
-   **`S` (Small):** Alteração pequena que exige até meio dia de trabalho.
    
-   **`M` (Medium):** Desenvolvimento padrão de funcionalidade isolada (aproximadamente 1 a 2 dias).
    
-   **`L` (Large):** Alteração estrutural grande, como modelar um cenário completo no Blender ou integrar novos módulos (3 a 5 dias).
    
-   **`XL` (Extra Large):** Demandas muito grandes, como desenvolver uma nova mecânica completa do zero ou remodelar um ambiente inteiro (7 a 14 dias).
    

### ⚡  **`Effort` (Esforço Técnico)**

Indica o nível de complexidade e risco técnico da demanda:

-   🔴 **High:** Integração de novos pacotes, lógica complexa de física/VR ou reestruturação de cenários com técnicas de LOD e Occlusion Culling.
    
-   🟡 **Medium:** Criação de scripts intermediários em C#, modelagem de um objeto individual no Blender ou desenvolvimento de novas telas no Figma.
    
-   🟢 **Low:** Alterações diretas de texto, correções gramaticais na documentação ou ajustes simples de variáveis no _Inspector_ da Unity.
    

> 💡 **Regra de Ouro:** Se uma tarefa receber uma indicação de esforço alto (🔴  **High**) ou tamanho **XL**, ela deve ser dividida em duas ou mais _Issues_ menores e independentes antes de entrar em desenvolvimento.

_Este guia garante clareza, transparência e agilidade no desenvolvimento do ecossistema SpaceCVT. Em caso de dúvidas ou sugestões de melhoria neste fluxo, converse com a equipe ou abra uma Issue com a etiqueta `documentation`._