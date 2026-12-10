---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/interface/the-main-toolbar.html"
breadcrumb-title: ""
description: Saiba mais sobre a barra de ferramentas principal do Substance 3D Designer para acessar ferramentas e comandos comuns para o seu fluxo de trabalho.
helpx_creative_field: ""
helpx_description: Designer > Interface > Main toolbar
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Barra de ferramentas principal
user-guide-description: ""
user-guide-title: ""
source-git-commit: dc5c3de1463b822490c6c4270642b7f6fcbbafd3
workflow-type: tm+mt
source-wordcount: '876'
ht-degree: 3%
---

# A barra de ferramentas principal

![interface-main-toolbar.png](the-main-toolbar.resources/interface-main-toolbar.png)

A barra de ferramentas principal do Designer na parte superior da janela principal tem duas partes: o menu principal e os botões de acesso rápido. Todas as funções do botão de acesso rápido também podem ser acessadas por meio dos menus **Arquivo** e **Editar**.

>[!NOTE]
>
> No *macOS*, o menu principal é movido para a barra de menus do macOS.


## Botões de acesso rápido

| Ícone | Ação | Descrição |
|:--|:--|:--|
| ![](the-main-toolbar.resources/newsubstance.png) | **Novo gráfico de Substance** | Abre a janela [Novo gráfico](../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md). |
| ![](the-main-toolbar.resources/open.png) | **Abrir** | Abra um [pacote de Substance (.SBS, .SBSAR, .SBSASM)](../../before-you-start/overview/overview.md) existente. |
| ![](the-main-toolbar.resources/saveall.png) | **Salvar tudo** | Salva todos os pacotes listados no [Explorer](../../interface/the-explorer-window/the-explorer-window.md). |
| ![](the-main-toolbar.resources/undo.png) | **Desfazer** | Desfaz a última operação. |
| ![](the-main-toolbar.resources/redo.png) | **Refazer** | Refaz a última operação desfeita. |

## Arquivo

| Ação | Descrição |
|:--|:--|
| **Novo** | Abre um submenu para criar um gráfico ou pacote. <ul><li><b>Novo gráfico de Substance:</b> apresenta a janela <a href="../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md">Novo gráfico</a> que permite configurar um novo gráfico de <a href="../../compositing-graphs/substance-compositing-graphs.md">Substance</a></li><li><b>Novo gráfico de função Substance:</b> cria um novo pacote com um <a href="../../function-graphs/function-graphs.md">gráfico de função</a></li><li><b>Vazio:</b> cria um pacote vazio.</li></ul> |
| **Abrir** | Abra um [pacote de Substance (.SBS, .SBSAR, .SBSASM)](../../before-you-start/overview/overview.md) existente. |
| **Pacotes recentes** | Exibe uma lista de pacotes abertos recentemente. Clique em uma entrada para abri-la. |
| **Abrir últimos pacotes de sessão** | Abre todos os pacotes que estavam abertos quando a última sessão foi fechada ou encerrada. |
| **Salvar tudo** | Salva todos os pacotes abertos, incluindo pacotes carregados em segundo plano. |
| **Fechar tudo** | Fecha todos os pacotes abertos. |
| **Recarregar recursos** | Força o Designer a recarregar [todos os recursos, incluindo bitmaps e dados de SVG](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md). |
| **Sair** | Feche o Substance 3D Designer. |

## Editar

| Ação | Descrição |
|:--|:--|
| **Desfazer** | Desfazer a última operação. |
| **Refazer** | Refazer a última operação desfeita. |
| **Preferências** | Abre as [Preferências](../preferences-window/preferences-window.md). |

## Ferramentas

| Ação | Descrição |
|:--|:--|
| **Cancelar renderização** | Interrompe a operação atual do mecanismo de Substance. Pode ser usado para abortar operações pesadas e indesejadas. |
| **Suspender mecanismo** | Suspende o mecanismo de Substance. Isso pode acelerar a edição de [gráficos de Substance](../../compositing-graphs/substance-compositing-graphs.md) complexos. |
| **Mecanismo de alternância** | Abre uma janela para selecionar o mecanismo de renderização. As opções incluem:<ul><li><b>Mecanismos de GPU:</b> DirectX (Windows) / OpenGL (macOS, Linux).</li><li><b>Mecanismos de CPU:</b> NEON (Apple Silicon) / SSE (Todos os outros)</li></ul> |
| **Substance Player** | Gerenciar a integração do Designer com o Substance Player: <ul><li><b>Localizar Player:</b> informe ao Designer onde o Player está instalado.</li><li><b>Baixar Player:</b> abre a página <a href="https://helpx.adobe.com/substance-3d-player/home.html"> da documentação do Substance Player</a>, onde o Player pode ser baixado.</li></ul> |
| **Gerenciador de plug-ins** | Abre a janela [Gerenciador de Plug-ins](../../scripting/plugin-manager/plugin-manager.md), onde você pode instalar, carregar e descarregar os [Plug-ins Python para o Substance 3D Designer.](../../scripting/scripting.md) |


## Windows

| Ação | Descrição |
|:--|:--|
| **Novo Explorer** | Abre uma nova doca do Explorer. Você pode ter várias docking stations do Explorer abertas. |
| **Novo Visualização 3D** | Abre um novo Visualização 3D Dock. É possível ter várias docking stations abertas. |
| **Nova exibição da biblioteca** | Abre um novo encaixe da biblioteca. É possível ter várias docas de biblioteca abertas. |
| **Editor de Python** | Abre o Editor de Python usado para [avaliar e criar scripts](../../scripting/scripting.md). |
| **Redefinir layout** | Redefine o espaço de trabalho para o layout padrão. Todas as janelas serão reorganizadas e algumas janelas poderão ficar ocultas novamente. Use em caso de problemas com o layout do programa. |
| **Não maximizar janela** | Quando qualquer painel estiver *maximizado*, esta opção não o maximiza e restaura o layout como ele estava *antes* da janela ser maximizada |
| **Explorador** | Mostrar/Ocultar o [Explorer](../the-explorer-window/the-explorer-window.md). |
| **Gráfico** | Mostrar/Ocultar a(s) [Janela de gráfico](../../interface/the-graph-view/the-graph-view.md). |
| **Parâmetros** | Mostrar/Ocultar as [Propriedades](../properties/properties.md). |
| **Console** | Mostrar/Ocultar a Janela de Console. |
| **Visualização 3D** | Mostrar/Ocultar as [Visualização 3D](../../interface/3d-view/3d-view.md). |
| **Gerenciador de Dependências** | Mostrar/Ocultar o [Gerenciador de Dependências](../../interface/dependency-manager/dependency-manager.md). |
| **Exibições 2D** | Mostrar/Ocultar o [Visualização 2D](../2d-view/2d-view.md). |
| **Biblioteca** | Mostrar/Ocultar a [Janela Biblioteca.](../../interface/the-library/the-library.md) |
| **Barra de ferramentas principal** | Mostra/oculta a barra de ferramentas principal (somente nos botões de acesso rápido). |

>[!NOTE]
>
> Para saber mais sobre o gerenciamento de painéis do Designer, seus recursos de personalização e aprimoramento de fluxo de trabalho, acesse a página [Personalizando seu espaço de trabalho](../../interface/customizing-your-wor/customizing-your-workspace.md)desta documentação.

## Ajuda

| Ação | Descrição |
|:--|:--|
| **Tutorials** | Abre o site de [tutoriais do Substance 3D](https://substance3d.adobe.com/tutorials/) (antigo Instituto Substance). |
| **Notas de versão** | Abre uma janela com o log de alterações da versão mais recente. |
| **Requisitos técnicos** | Mostra os requisitos técnicos para executar o aplicativo. |
| **Documentação** | Abre seu navegador padrão [nesta documentação](https://www.adobe.com/go/Substance-3D-doc-Designer_br). |
| **Documentação de scripts** | Abre o navegador da Web nos documentos da API Python locais. |
| **Fóruns** | Abre seu navegador da Web em nosso fórum da [Comunidade de Suporte](https://forum.substance3d.com/) para entrar em contato com a comunidade e fazer perguntas. |
| **Relatar um erro** | Abre a janela de relatório de erros. |
| **Exportar log** | Exporta os arquivos de registro atuais para um arquivo compactado (.zip), para fornecer ao suporte técnico. |
| **Enviar comentários** | Abre o navegador da Web na página inicial da [Comunidade de suporte](https://www.adobe.com/go/Substance-3D-feedback-Designer_br) do Adobe. |
| **Ativos do Substance 3D** | Procure [conteúdo 3D premium](https://substance3d.adobe.com/assets) para assinantes (anteriormente Substance Source). |
| **Ativos da comunidade do Substance 3D** | Permite pesquisar [ativos gratuitos da comunidade](https://substance3d.adobe.com/community-assets/) (antigo Substance share). |
| **Gerenciar minha conta** \* | Abre a página da Web da sua conta de Adobe. |
| **Entrar/Sair** \* | Permite que você entre/saia de sua conta Adobe. |
| **Tela inicial** | Exibe a caixa de diálogo [Tela inicial](../../interface/home-screen/home-screen.md). |
| **Novidades** | Exibe uma tela, que destaca os recursos adicionados à versão mais recente do Designer |
| **Tela de boas-vindas** \* | Exibe uma tela que orienta novos usuários pelo propósito do Designer e seu lugar no [ecossistema Substance 3D](https://helpx.adobe.com/br/substance-3d.html) |
| **Parceiros** | Permite acessar as isenções de responsabilidade e avisos de integrações de terceiros de nossos parceiros no Designer. |
| **Sobre o Substance 3D Designer** | Exibe informações sobre o aplicativo e seus componentes, como o número da versão. |

\*: Essas opções estão disponíveis somente na versão do Designer instalada por meio da [Adobe Creative Cloud Desktop](https://creativecloud.adobe.com/en/apps/download/creative-cloud), que requer uma [assinatura do Substance 3D](https://www.adobe.com/br/creativecloud/plans.html?amp%3Bplan=individual#filter=3dar).
