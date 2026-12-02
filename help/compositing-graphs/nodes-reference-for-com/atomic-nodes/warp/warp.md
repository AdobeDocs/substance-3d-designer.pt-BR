---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/warp.html"
breadcrumb-title: ""
description: Use o nó Distorcer para aplicar efeitos de distorção ao textura para criar efeitos de distorção e de deslocamento.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Warp
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Distorcer
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '260'
ht-degree: 9%
---

# Distorcer

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Nó atômico: Distorcer](../atomic-nodes.resources/comp_warp.png "Nó atômico: Distorcer"){width="200px"}

<b>Entrada:</b> Nós Atômicos

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Desloca os valores de pixel na imagem de entrada de acordo com as inclinações calculadas a partir de uma entrada de gradiente separada, resultando em deformação.

Diferentemente da Deformação direcional, esse nó afasta uniformemente das áreas brancas, em uma direção definida pela inclinação ou gradiente da Entrada de gradiente.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="warp.resources/warp-tooltip.gif" alt="dica de ferramenta de distorção" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

O nó pode ser um pouco complicado de trabalhar, pois o resultado do efeito é muito dependente da entrada de gradiente: pequenos ajustes ao gradiente podem fazer uma grande diferença visual com os mesmos valores de intensidade. Experimente o Contraste, a Luminância e a escala da Entrada de gradiente, bem como o controle deslizante de Intensidade neste nó.

Se você estiver familiarizado com Mapas normais, pode imaginar o funcionamento desse nó como sendo semelhante ao de converter a Entrada de gradiente em um [Mapa normal](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/normal/normal.md) e, em seguida, distorcer a Entrada base na direção definida pelos vetores de Mapa normal. Na verdade, essa mesma coisa pode ser obtida com a [Distorção de vetor](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/vector-warp/vector-warp.md). Efeitos semelhantes também podem ser encontrados no [Desfoque de Inclinação](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blurs/slope-blur/slope-blur.md).



## Parâmetros

|  |  |
| --- | --- |
| <b>Intensidade</b> *Precisão decimal* | Define a intensidade da distorção. |
| <b>modo de filtragem de entrada</b> *Booleano* | Controla se a filtragem mais próxima ou bilinear é usada para obter amostra da Entrada. |

## Conectores de entrada

|  |  |
| --- | --- |
| <b>Entrada</b> *Tons de Cinza/Cor* PRIMÁRIO | A imagem colorida ou em tons de cinza. |
| <b>Entrada de gradiente</b> *Tons de cinza* | A inclinação do gradiente da imagem de entrada em tons de cinza determina o efeito de distorção na imagem de saída. |


## Exemplos

*Em breve.*
