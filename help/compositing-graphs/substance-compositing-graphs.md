---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/substance-compositing-graphs.html"
breadcrumb-title: ""
description: Saiba mais sobre gráficos de composição de Substance no Substance 3D Designer para criar fluxos de trabalho de texturas e materiais processuais.
helpx_creative_field: ""
helpx_description: Designer > Substance graphs
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Gráficos do Substance
user-guide-description: ""
user-guide-title: ""
source-git-commit: 5dace66171739a8e00f6272f2698c3e293365bb1
workflow-type: tm+mt
source-wordcount: '347'
ht-degree: 1%
---

# Gráficos do Substance

<table>
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

[![](substance-compositing-graphs.resources/graph-5.png){width="120px"}](https://substance3d.adobe.com/)

</td>
<td width="80%" style="border: 0;" valign="top">

Os gráficos de Substance são o tipo principal de gráfico criado no Substance 3D Designer. A finalidade é **gerar e processar dados de imagem 2D** que não estejam restritos a uma resolução, cor ou forma definidas. Eles são feitos com ferramentas extremamente versáteis de processamento de imagens e geração, não apenas resultados estáticos e predefinidos.

Os resultados podem estar na forma de um padrão simples em preto e branco, um filtro que roda apenas em outras imagens e não gera conteúdo por si só, ou mesmo um material completo e processual com múltiplos canais.

gráficos de Substance são [o tipo de gráfico mais amplamente suportado](../before-you-start/overview/overview.md) e podem ser exportados e usados em uma infinidade de fluxos de trabalho diferentes.

</td>
</tr>
</table>

## Exemplos

Abaixo você pode encontrar alguns exemplos típicos de casos de uso comuns.

+++ Forma simples

![Forma simples no gráfico de Substance](substance-compositing-graphs.resources/simpleshape.png "Forma simples no gráfico de Substance"){width="80%" zoomable="yes" align="center"}

Uma forma de máscara simples para um decalque é criada gerando [um pedaço de texto](../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md) e uma [forma de disco](../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape/shape.md), [extraindo a borda](../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/edge-detect/edge-detect.md) do disco e finalmente [mesclando-os](../compositing-graphs/nodes-reference-for-com/atomic-nodes/blend/blend.md) antes de defini-los como saída final [9&rbrace;.](../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)

O Texto com o número, ou o thickness da aresta, pode ser exposto externamente para tornar este um gráfico mais dinâmico.

+++

+++ Filtro de ajuste

![Filtro de ajuste no gráfico de Substance](substance-compositing-graphs.resources/simplefilter.png "Filtro de ajuste no gráfico de Substance"){width="80%" zoomable="yes" align="center"}

Um gráfico de filtro obtém uma mapa normal como [entrada](../compositing-graphs/nodes-reference-for-com/atomic-nodes/input-color/input-color.md) (com uma visualização personalizada), [converte-a em curvatura](../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/curvature-smooth/curvature-smooth.md) e depois [ajusta o contraste](../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/histogram-scan/histogram-scan.md) para criar uma máscara de bordas convexas como [saída](../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) final.

Os valores de contraste definidos no Histograma podem ser expostos, tornando-o um filtro simples, mas útil, em combinação com o slot de entrada dinâmico.

+++

+++ Material completo

![Material completo no gráfico de Substance](substance-compositing-graphs.resources/simplematerial.png "Material completo no gráfico de Substance"){width="80%" zoomable="yes" align="center"}

Um gráfico mais complicado [mescla dois Materiais de base](../compositing-graphs/nodes-reference-for-com/node-library/material-filters/blending-material/material-blend/material-blend.md). Um [Material de base](../compositing-graphs/nodes-reference-for-com/node-library/material-filters/pbr-utilities/base-material/base-material.md) é mantido simples, o outro usa algumas entradas personalizadas para adicionar interesse. Uma máscara é usada para determinar qual dos dois materiais aparece onde antes de ser definido como [saídas](../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) finais.

Este exemplo usa [modos de criação de link](../interface/the-graph-view/link-creation-modes/link-creation-modes.md) para simplificar o uso de vários links.

+++
