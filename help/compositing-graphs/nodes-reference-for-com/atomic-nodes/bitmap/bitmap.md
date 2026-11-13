---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/bitmap.html"
breadcrumb-title: ""
description: Use o nó Bitmap para importar e usar imagens bitmap como texturas em gráficos de composição de Substance.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Bitmap
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Bitmap
user-guide-description: ""
user-guide-title: ""
source-git-commit: 690c13636931baf27895640648dd4a90b10c5d08
workflow-type: tm+mt
source-wordcount: '456'
ht-degree: 0%
---

# Bitmap

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Nó atômico: Bitmap](bitmap.resources/comp_bitmap.png "Nó atômico: Bitmap"){width="100%"}

<b>Entrada:</b> Nós Atômicos

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Carrega um [recurso de bitmap](../../../../resources/bitmap-resource/bitmap-resource.md) no gráfico.

Este nó é usado para importar um [bitmap](../../../../learning-tutorials/essentials/glossary/glossary.md#bitmap) para o seu gráfico ou para criar um novo bitmap a ser usado com as [ferramentas de pintura de bitmap](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md).

Existem algumas maneiras de criar este nó, e todas elas exigem que você entenda[a diferença entre os recursos de vinculação e importação.](../../../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="bitmap.resources/bitmap-tooltip.gif" alt="dica de ferramenta de bitmap" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Você pode criar o nó do zero ou soltando um [bitmap](../../../../learning-tutorials/essentials/glossary/glossary.md#bitmap) em um formato compatível na exibição Gráfico.


>[!TIP]
>
> Os bitmaps de 8 bits gerados ou importados podem ser pintados usando as [ferramentas de pintura de bitmaps](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md) no encaixe do [Visualização 2D](../../../../interface/2d-view/2d-view.md).

>[!IMPORTANT]
>
> Este nó é dependente de um recurso externo, portanto, há alguns pontos a serem considerados ao trabalhar com eles:
> 
> * Os nós de bitmap podem retornar colorido ou em tons de cinza, mas o padrão é colorido mesmo que o recurso seja um bitmap em tons de cinza. Isso pode afetar o desempenho e a complexidade do gráfico, portanto, sempre mude para o [modo de cores](#parameters) &#39;Tons de cinza&#39; se necessário.
> * A exclusão de um nó de bitmap não exclui o [recurso de bitmap](../../../../resources/bitmap-resource/bitmap-resource.md) no [pacote](../../../../learning-tutorials/essentials/glossary/glossary.md#package). Isso precisa ser feito manualmente no [Explorer](../../../../interface/the-explorer-window/the-explorer-window.md).
> * Por outro lado, tenha cuidado ao excluir um [recurso de Bitmap](../../../../resources/bitmap-resource/bitmap-resource.md) no Explorer: ele ainda funcionará no gráfico dessa sessão, pois é mantido em cache, mas será marcado como ausente na próxima vez que você carregar o [pacote](../../../../learning-tutorials/essentials/glossary/glossary.md#package).
> * Quando um gráfico de Substance é [cozido](../../../../learning-tutorials/essentials/glossary/glossary.md#cooking), a resolução do bitmap será fixada em sua resolução dentro do gráfico e não com base em seu tamanho original. É recomendável verificar se o [parâmetro base](../../../../learning-tutorials/essentials/glossary/glossary.md#base-parameter) &#39;Tamanho de saída&#39; de um nó de Bitmap usa o [método de herança](../../../../learning-tutorials/essentials/glossary/glossary.md#inheritance) &#39;Absoluto&#39;, e se o nó é seguido por um nó [Transformar 2D](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/transformation-2d/transformation-2d.md) definido como &#39;Em relação ao pai&#39; (ou seja, a resolução do gráfico de host).


## Parâmetros

|  |  |
| --- | --- |
| <b>Modo de cores</b> *Booleano* | Determina o tipo de saída do nó, para retornar em cor ou em escala de cinza. |
| <b>Caminho do recurso PKG</b> *Cadeia de Caracteres* | Caminho para o [recurso de bitmap](../../../../resources/bitmap-resource/bitmap-resource.md) que está sendo referenciado pelo nó.   É recomendável não digitar manualmente, mas copiar um recurso do explorador e colá-lo no campo de texto de parâmetro ou arrastar e soltar um recurso de bitmap diretamente do [Explorador](../../../../interface/the-explorer-window/the-explorer-window.md) no nó Bitmap do gráfico. |
| <b>Redimensionar método</b> *Inteiro* | O método de reamostragem a ser usado ao aumentar ou diminuir a escala de um bitmap:<ul data-preserve-html="true"> <li data-preserve-html="true"><i>Alongar suavemente:</i> aplique a [filtragem bilinear](../../../../learning-tutorials/essentials/glossary/glossary.md#bilinear-filtering) para interpolar sobre os pixels de origem da imagem ampliada.</li> <li data-preserve-html="true"><i>Esticar mais próximo:</i> estica a imagem e usa a cor do pixel de origem mais próximo como está.</li> </ul> |

## Ferramentas de pintura de bitmap

Os bitmaps podem ser editados no Designer. Saiba mais sobre as ferramentas de edição em [esta seção](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md).


## Exemplos

*Em breve.*
