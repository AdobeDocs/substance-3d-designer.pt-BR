---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/directional-warp.html"
breadcrumb-title: ""
description: Use o nó de Deformação direcional para aplicar distorção direcional às texturas para criar efeitos de fluxo e movimento.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Directional warp
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Distorção direcional
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '231'
ht-degree: 9%
---

# Distorção direcional

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Nó atômico: distorção direcional](../atomic-nodes.resources/comp_directionalwarp.png "Nó atômico: distorção direcional"){width="200px"}

**<b>Entrada:</b> Nós Atômicos**

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Desloca os pixels em uma direção especificada de acordo com um mapa de intensidade, o que pode resultar em deformação.

Distorce uma entrada em uma direção definida pelo usuário, multiplicada por um mapa de Intensidade definido pelo usuário. Funciona de maneira semelhante a Distorcer, mas somente em uma direção específica.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="directional-warp.resources/directional-warp-tooltip.gif" alt="dica de ferramenta de distorção direcional" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

O nó Distorcer é um nó bastante simples, mas útil, que serve como uma boa base para outros efeitos mais avançados. Existem alternativas mais avançadas, como outros nós de interesse relacionados, como o [Desfoque de Inclinação](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blurs/slope-blur/slope-blur.md) e a [Distorção de vetor](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/vector-warp/vector-warp.md).



## Parâmetros

|  |  |
| --- | --- |
| <b>Intensidade</b> *Precisão decimal* | Define a intensidade da distorção. |
| <b>Ângulo de distorção</b> *Precisão decimal* | Define o ângulo do efeito de distorção, em número de voltas. |
| <b>modo de filtragem de entrada</b> *Booleano* | Controla se a filtragem mais próxima ou bilinear é usada para obter amostra da <b>Entrada</b>. |
| <b>Deslocamento do mapa de intensidade</b> *Precisão decimal* | Este valor é subtraído dos valores de imagem de <b>Entrada de intensidade</b>. |

## Conectores de entrada

|  |  |
| --- | --- |
| <b>Entrada</b> *Tons de Cinza/Cor* PRIMÁRIO | A imagem de entrada em tons de cinza ou colorida na qual o efeito de distorção deve ser aplicado. |
| <b>Entrada de intensidade</b> *Tons de cinza* | A imagem em tons de cinza que define a quantidade de distorção que deve ser aplicada à imagem de <b>entrada</b>. |


## Exemplos

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![Deformação direcional - Exemplo 1](directional-warp.resources/dir-warp.gif "Deformação direcional - Exemplo 1"){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

![Deformação direcional - Exemplo 2](directional-warp.resources/dir-warp02.gif "Deformação direcional - Exemplo 2"){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

![Deformação direcional - Exemplo 3](directional-warp.resources/dir-warp03.gif "Deformação direcional - Exemplo 3"){zoomable="yes"}

</td>
</tr>
</table>
