---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/normal.html"
breadcrumb-title: ""
description: Use o nó Normal para processar e manipular texturas de mapa normal para controlar os detalhes da superfície e a iluminação.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Normal
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Normal
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '220'
ht-degree: 7%
---

# Normal

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Nó atômico: Normal](../atomic-nodes.resources/comp_normal.png "Nó atômico: Normal"){width="200px"}

<b>Entrada:</b> Nós Atômicos

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Calcula um mapa normal a partir de uma imagem em tons de cinza interpretada como um mapa de altura.

O nó converte um mapa de entrada em tons de cinza em uma saída de Mapa normal de espaço tangente. Ele tem algumas opções de usuário para definir a intensidade e a codificação.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="normal.resources/normal-tooltip.gif" alt="dica de ferramenta normal" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

É um nó muito útil que é usado com frequência para converter entradas de mapa de altura em mapas normais para materiais prontos em tempo real. Existem alternativas a serem encontradas no [Normal Sobel](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/normal-map/normal-sobel/normal-sobel.md) e no Height para Unidades Mundiais Normais.



## Parâmetros

|  |  |
| --- | --- |
| <b>Intensidade</b> *Precisão decimal* | Modifica a intensidade do mapa de altura.   Define a intensidade com que o mapa de altura de entrada é interpretado para conversão em normais. Dependendo dos mapas de entrada, valores acima de 100 têm pouco mais efeito. |
| <b>Formato normal</b> *Booleano* | Inverte as coordenadas Y do mapa de altura (OpenGL).   Define como o canal Verde (Y) é codificado. Basicamente, um interruptor “Flip Green/Y”. |
| <b>Conteúdo do canal alfa</b> *Booleano* | Preencha o canal alfa da mapa normal com a textura de entrada.   Preencher Alpha com entrada/forçar Alpha para 1: permite que o canal alfa seja definido como sólido, em vez de usar a entrada como um Alpha adicional. |

## Conectores de entrada

|  |  |
| --- | --- |
| <b>Entrada</b> *Tons de cinza* PRIMÁRIO | Imagem de entrada interpretada como um mapa de altura. |


## Exemplos

*Em breve.*
