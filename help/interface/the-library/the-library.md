---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/interface/the-library.html"
breadcrumb-title: ""
description: Use a Biblioteca no Substance 3D Designer para acessar e gerenciar predefinições de nó, materiais e conteúdo personalizado.
helpx_creative_field: ""
helpx_description: Designer > Interface > Library
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Biblioteca
user-guide-description: ""
user-guide-title: ""
source-git-commit: 5dace66171739a8e00f6272f2698c3e293365bb1
workflow-type: tm+mt
source-wordcount: '1043'
ht-degree: 0%
---

# A biblioteca

Esta página apresenta o painel da **Biblioteca** do Substance 3D Designer, seu layout e as ferramentas que ele oferece para pesquisa e filtragem de conteúdo.

![Biblioteca](the-library.resources/library-main.png "Biblioteca"){width="80%" zoomable="yes" align="center"}

## Visão geral

O painel **Biblioteca** é um *gerenciador de recursos* de exibição dividida, onde você pode encontrar e reunir todos os seus *ativos* com os quais precisa trabalhar no seu gráfico.

Ele monitora *pastas* no disco rígido ou na rede, que são adicionadas à lista de [Caminhos observados da biblioteca](https://docs.substance3d.com/display/SDDOC/Project+Settings#ProjectSettings-proj-libraryLibrary) nas [Configurações do projeto](../../interface/preferences-window/project-settings/project-settings.md). Todas as alterações que ocorrem nessas pastas (adição, remoção e atualização de conteúdo) são *transitadas* para a **Biblioteca**.

>[!WARNING]
>
> **Sobre conteúdo personalizado**
> 
> Embora seus recursos personalizados sejam adicionados à **Biblioteca**, eles podem não estar visíveis devido às regras de filtragem definidas para as categorias existentes. Recomendamos que você crie seus próprios filtros organizados em pastas, para garantir que seu conteúdo possa ser encontrado de forma confiável ao trabalhar em seus projetos.\
> Consulte a seção [Gerenciando conteúdo e filtros personalizados](./managing-custom-content/managing-custom-content-and-filters.md) da documentação para obter mais informações.

A **Biblioteca** pode monitorar todos os ativos que têm suporte dos [Recursos](../../resources/resources.md):

* Gráficos de [Pacotes de Substance](../../before-you-start/overview/overview.md) (SBS) e [Arquivos de Substance](../../before-you-start/overview/overview.md) (SBSAR)
* [Imagens de bitmap](../../resources/bitmap-resource/bitmap-resource.md)
* [Imagens vetoriais](../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)
* [Gráficos de função](../../function-graphs/function-graphs.md)
* [Arquivos AxF](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md)
* [Fontes](../../resources/font-resource/font-resource.md)
* [Cenas 3D](../../resources/3d-scene-resource/3d-scene-resource.md)

O painel está dividido em duas partes principais:

* A seção **Categorias** à esquerda
* A seção **Conteúdo** à direita

## Categorias

Localizada à esquerda do painel **Biblioteca**, a seção **Categorias** contém todos os ativos *categorias* (por exemplo, pastas) e *filtros*, como uma exibição de árvore.\
Você pode clicar em qualquer item neste modo de exibição de árvore para exibir seu conteúdo, juntamente com o conteúdo de *todos os seus itens filho*.

### As categorias

As categorias e filtros padrão contêm todos os ativos enviados com o Designer. Eles não podem ser editados ou removidos.\
As categorias padrão incluem:

* Favoritos: reúne todos os ativos que você sinalizou como “Favoritos”
* [Itens de gráfico](../../interface/the-graph-view/graph-items/graph-items.md): lista objetos especiais para organizar gráficos
* [Nós atômicos](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md): lista nós atômicos para [gráficos de Substance](../../compositing-graphs/substance-compositing-graphs.md)
* [Nós FX-Map](../../function-graphs/fxmaps/fxmaps.md): inclui nós específicos para gráficos computados por [nós FX-Map](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md)
* [Nós de função](../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/atomic-function-nodes.md): lista nós atômicos para [gráficos de função](../../function-graphs/function-graphs.md)
* [geradores de Textura](../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/texture-generators.md): contém nós que representam [gráficos de Substance](../../compositing-graphs/substance-compositing-graphs.md) que geram conteúdo de forma autônoma
* [Filtros](../../compositing-graphs/nodes-reference-for-com/node-library/filters/filters.md): contém nós que representam [gráficos de Substance](../../compositing-graphs/substance-compositing-graphs.md) que modificam uma entrada
* [Ferramentas de spline e caminhos](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-paths-tools.md): o catálogo de nós [Spline](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-tools.md) e [Paths](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/path-tools.md)
* [Função SDF](../../function-graphs/nodes-reference-for-fun/function-node-library/function-node-library.md#sdf-functions): inclui nós para criação de Funções SDF 3D, a serem usados com os nós [respingo de forma v2](../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md) e [visualizador 3D](../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/3d-viewer/3d-viewer.md)
* [Funções](../../function-graphs/nodes-reference-for-fun/function-node-library/function-node-library.md): inclui nós que representam [gráficos de função](../../function-graphs/the-function-graph/the-function-graph.md)
* [exibição 3D](../3d-view/3d-view.md): oferece conteúdo relacionado a mapas usados para iluminação baseada em imagem em uma cena 3D, como no [Visualização 3D](../../interface/3d-view/3d-view.md), como mapas de ambiente e nós para a criação de mapas de ambiente
* Materiais PBR: materiais pré-fabricados que podem ser usados como espaços reservados para testar outros nós, “receitas” ou uma configuração de espaço de trabalho personalizada. Para saber mais sobre a criação de materiais, recomendamos dar uma olhada em nossas [amostras de materiais](../../compositing-graphs/creating-compositing-gra/material-samples/material-samples.md) dedicadas.
* [Valores](../../compositing-graphs/nodes-reference-for-com/node-library/values/constant.md): nós para gerar valores simples em gráficos de Substance.

## Conteúdo

O conteúdo da **Biblioteca** é exibido como *miniaturas rotuladas*. Essas miniaturas terão um aspecto diferente dependendo dos seguintes fatores:

* [gráficos de Substance](../../compositing-graphs/substance-compositing-graphs.md) em arquivos [SBS](../../before-you-start/overview/overview.md) e [SBSAR](../../before-you-start/overview/overview.md) são representados por sua *primeira saída* ou por seu *ícone personalizado* se algum foi definido pelo autor do gráfico
* [Bitmaps](../../resources/bitmap-resource/bitmap-resource.md) e [gráficos vetoriais (SVG)](../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md) são representados por uma *renderização em miniatura* do próprio bitmap
* [Cenas 3D](../../resources/3d-scene-resource/3d-scene-resource.md), [Gráficos de função](../../function-graphs/the-function-graph/the-function-graph.md), [fontes](../../resources/font-resource/font-resource.md) e arquivos [AxF](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md) são representados por *ícones genéricos* para cada tipo

>[!WARNING]
>
> **No caso de problemas de miniaturas**
> 
> Nossa etapa de solução de problemas recomendada para quaisquer problemas relacionados às miniaturas da biblioteca (imagem incorreta, renderização travada no ícone de atualização etc.) é acionar manualmente uma *atualização de miniaturas*.\
> Para fazer isso, use o botão **Reconstruir miniaturas** na seção [Biblioteca](../../interface/preferences-window/preferences-window.md) da [janela Preferências](../../interface/preferences-window/preferences-window.md).

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

### Uso de um ativo da biblioteca

Para usar um ativo da biblioteca, *arraste-o e solte* no local desejado.\
Você pode selecionar *vários* itens na seção **Conteúdo** mantendo a tecla **Ctrl** pressionada enquanto clica nos itens. Nesse caso, a operação de arrastar e soltar colocará nós no gráfico para a *seleção inteira*.

</td>
<td width="50%" style="border: 0;" valign="top">

![Descartando um nó da Biblioteca](the-library.resources/library-create-node.gif "Descartando um nó da Biblioteca"){zoomable="yes"}

</td>
</tr>
</table>

### Pesquisar um ativo por nome

A barra **Pesquisar**, localizada na parte superior esquerda da seção **Conteúdo**, permite pesquisar *qualquer ativo por nome*. Ao procurar conteúdo dessa maneira, a seleção atual na seção **Categorias** é ignorada e o *conteúdo inteiro* da **Biblioteca** é pesquisado.\
Você pode filtrar os resultados da pesquisa por *tipo de gráfico*, usando o ícone ![](the-library.resources/library-icon-search-filter.png) **Filtrar por...** ao lado da barra **Pesquisa**.

>[!NOTE]
>
> A barra de pesquisa levará em consideração o nome do ativo que você está procurando, mas também as *marcas* que o ativo pode conter ou a *categoria* à qual ele pertence.\
> Por exemplo, digitar &#39;*Normal*&#39; listará todos os ativos que podem ser usados para gerar ou modificar um mapa normal. Esta é uma boa maneira de descobrir novos nós e, portanto, novas possibilidades!

![Pesquisa de ativos na Biblioteca](the-library.resources/library-search-2.png "Pesquisa de ativos na Biblioteca"){width="80%" zoomable="yes" align="center"}

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

### Visualização de ativos da biblioteca

Usando o botão suspenso ![](the-library.resources/library-icon-view-mode.png) **Modo de Exibição**, você pode selecionar o tamanho de exibição para itens de conteúdo.

</td>
<td width="25%" style="border: 0;" valign="top">

![Modo de exibição de ativos da biblioteca](the-library.resources/library-display-modes.png "Modo de exibição de ativos da biblioteca")

</td>
</tr>
</table>

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

O botão ![](the-library.resources/library-icon-toggle-label.png) **Alternar Rótulos** permite exibir ou ocultar os rótulos dos nós.

</td>
<td width="50%" style="border: 0;" valign="top">

![Alternar rótulo](the-library.resources/library-toggle-label.png "Alternar rótulo"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Ao colocar o cursor em um item de conteúdo, uma dica de ferramenta aparecerá após um curto período de tempo exibindo uma *descrição* do item, se o autor tiver fornecido uma.\
*Clique com o botão direito do mouse* no item para exibir informações adicionais, incluindo um caminho para o arquivo de origem desse item.

</td>
<td width="40%" style="border: 0;" valign="top">

![Dica de ferramenta de informações do ativo](the-library.resources/library-item-tooltip.png "Dica de ferramenta de informações do ativo"){zoomable="yes"}

</td>
</tr>
</table>

>[!NOTE]
>
> Para [nós de instância](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md), ou seja, nós não atômicos, este caminho é um *hiperlink* que exibirá o arquivo no navegador de arquivos do sistema.\
> Os nós atômicos usam um caminho com alias especial (por exemplo, `graphatomic://`, `structure://`, ...) que não podem ser clicadas porque apontam para uma biblioteca interna.

<table style="border: 0">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Favoritos

Você pode adicionar qualquer item da seção <b>Conteúdo</b> à lista **Favoritos** usando o botão ![](the-library.resources/library-icon-favoritepng.png) **Adicionar a Favoritos**. O botão também permite *remover* conteúdo desta lista se já estiver adicionado.

Quando o conteúdo é adicionado a esta lista, ele fica disponível na categoria **Favoritos** da **Biblioteca** e será exibido na *parte superior* da lista de menus **Nó** ao procurar um nó no gráfico, desde que os termos de pesquisa correspondam a ele.

</td>
<td width="30%" style="border: 0;" valign="top">

![Favoritos na Biblioteca](the-library.resources/library-favourites.png "Favoritos na Biblioteca"){zoomable="yes"}

</td>
</tr>
</table>
