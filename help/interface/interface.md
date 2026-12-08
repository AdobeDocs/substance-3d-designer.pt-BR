---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/interface.html"
breadcrumb-title: ""
description: Saiba mais sobre a interface da área de trabalho do Substance 3D Designer, incluindo visualizações, painéis e opções de personalização.
helpx_creative_field: ""
helpx_description: Designer > Workspace
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Espaço de trabalho
user-guide-description: ""
user-guide-title: ""
source-git-commit: 68f4e265ed6bfff47965698b9cee1dfe444bc5b6
workflow-type: tm+mt
source-wordcount: '528'
ht-degree: 1%
---

# Espaço de trabalho

O espaço de trabalho é dividido em áreas separadas chamadas <b>docks</b>, que podem ser [redimensionadas, movidas e desencaixadas](../interface/customizing-your-wor/customizing-your-workspace.md) da janela principal do Designer em uma doca flutuante.

Este é o layout de encaixe padrão do Designer:

![Janela principal do Substance 3D Designer](interface.resources/interface-main-window.jpg "janela principal do Substance 3D Designer")

>[!NOTE]
>
> Dimensionamento de interface
> 
> O Designer adquire a escala específica de elementos da interface do usuário *do sistema operacional*. Portanto, qualquer ajuste no dimensionamento da interface de usuário deve ser feito nas configurações de exibição do SO.
> 
> Para sistemas Windows: para garantir que as configurações de exibição sejam aplicadas corretamente no Designer, *saia* da sessão de usuário do sistema operacional e entre novamente após alterar essas configurações.

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

## Menu principal e barra de ferramentas

A barra de ferramentas principal permite acessar menus extras, como a[janela Preferências](../interface/preferences-window/preferences-window.md), e tem alguns botões para criar rapidamente um novo gráfico de Substance e pacote.

</td>
<td style="border: 0;" valign="top">

![Menu principal e barra de ferramentas](interface.resources/interface-main-toolbar.png "Menu principal e barra de ferramentas")

</td>
</tr>
</table>

* <b>Arquivo: </b>Permite criar novos pacotes e recursos, bem como salvar e fechar pacotes nos quais você está trabalhando. As funções deste menu também estão disponíveis como botões rápidos nesta barra de ferramentas.
* <b>Editar: </b>fornece as funções Desfazer e Refazer (disponíveis como botões rápidos abaixo), bem como acesso a [Preferências](../interface/preferences-window/preferences-window.md), para personalização na profundidade.
* <b>Ferramentas:</b> Controla Substance Engine e permite acessar o Gerenciador de Plug-ins.
* <b>Janelas:</b> permite que você oculte ou mostre qualquer uma das janelas (algumas estão ocultas por padrão) e permite que você redefina o layout da janela de volta ao padrão.
* <b>Ajuda: </b>Fornece acesso a informações adicionais e recursos online, como o Instituto Substance ou este site de documentação.

## Menu principal e barra de ferramentas

![Menu principal e barra de ferramentas](interface.resources/interface-main-toolbar.png "Menu principal e barra de ferramentas")

A barra de ferramentas principal é o ponto de acesso para vários recursos, configurações e informações, como as [Preferências](../interface/preferences-window/preferences-window.md).

Ele também oferece alguns botões para funções básicas:
* Criar um novo gráfico de Substance
* Carregar um pacote
* Salvar todos os pacotes
* Desfazer e refazer ações com pilhas de histórico suspensas

>[!NOTE]
>
>No **macOS**, o menu principal é movido para a barra de menus do macOS.

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

## Explorer

![Explorador](interface.resources/interface-explorer.png "Explorador"){zoomable="yes"}

A janela do Explorer é a principal maneira de gerenciar [pacotes](../before-you-start/overview/what-is-a-3d-file/what-is-a-substance-3d-file.md) e seus [recursos](../resources/resources.md). É aqui que começam e terminam todas as sessões de trabalho.

[Saiba mais →](the-explorer-window/the-explorer-window.md)

</td>
<td width="50%" style="border: 0;" valign="top">

## Biblioteca

![Biblioteca](interface.resources/interface-library.png "Biblioteca"){zoomable="yes"}

O Dock da biblioteca fornece acesso a todo o conteúdo incluído na biblioteca do Designer por padrão, bem como ao seu [conteúdo personalizado](../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md).

[Saiba mais →](the-library/the-library.md)

</td>
</tr>
</table>


## Exibição de gráfico

O encaixe da Exibição de gráfico é a janela mais importante do Substance 3D Designer. Ele exibe as redes nodais de qualquer tipo de gráfico disponível no Designer ([gráficos de Substance](../compositing-graphs/substance-compositing-graphs.md), [gráficos de funções de Substance](../function-graphs/function-graphs.md), [gráficos de FX-Map](../function-graphs/fxmaps/fxmaps.md)) e permite que você os crie e edite.

[Saiba mais →](the-graph-view/the-graph-view.md)

![Exibição de gráfico](interface.resources/interface-graph-view.png "Exibição de gráfico")

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

## Visualização 2D

O Visualização 2D é uma viewport para visualizar a saída de nós e recursos de bitmap. Ele oferece vários modos de visualização e ferramentas de inspeção.

[Saiba mais →](2d-view/2d-view.md)

![Visualização 2D](interface.resources/interface-2d-view.png "Visualização 2D"){zoomable="yes"}

</td>
<td width="50%" style="border: 0;" valign="top">

## Visualização 3D

A visualização 3D hospeda uma visualização de uma cena 3D para visualizar materiais, com ambientes intercambiáveis para diferentes condições de iluminação. Ele apresenta nossos renderizadores 3D internos.

[Saiba mais →](3d-view/3d-view.md)

![Visualização 3D](interface.resources/interface-3d-view.png "Visualização 3D"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

## Propriedades

O Dock de Propriedades é uma lista contextual de atributos, parâmetros ajustáveis e dados brutos para inspecionar e editar as propriedades de conteúdo no Explorer, na visualização de Gráfico e na visualização 3D.

[Saiba mais →](properties/properties.md)

</td>
<td width="30%" style="border: 0;" valign="top">

![Propriedades](interface.resources/interface-properties.png "Propriedades"){zoomable="yes"}

</td>
</tr>
</table>
