---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/value-processor.html"
breadcrumb-title: ""
description: Use o nó Processador de valor para processar e manipular valores de textura usando operações matemáticas para ajustes personalizados.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Value processor
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Processador de valor
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '170'
ht-degree: 3%
---

# Processador de valor

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Nó atômico: Processador de valor](../atomic-nodes.resources/comp_valueprocessor.png "Nó atômico: Processador de valor"){width="200px"}

<b>Entrada:</b> Nós Atômicos

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Computa um [gráfico de função de Substance](../../../../function-graphs/the-function-graph/the-function-graph.md) e gera o resultado.

É comparável a um [Processador de pixels](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md), com a diferença de que não calcula uma função para cada pixel, mas sim um único valor e o torna [disponível em um gráfico de Substance](../../../../compositing-graphs/values-compositing-graphs/values-in-substance-compositing-graphs.md).

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="value-processor.resources/value-processor-tooltip.gif" alt="dica de ferramenta do processador de valor" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>


>[!TIP]
>
> Este nó é um bom ponto de partida para aprender sobre [gráficos de função Substance](../../../../function-graphs/the-function-graph/the-function-graph.md).
> Considere também que trabalhar com esse tipo de gráfico e executar operações matemáticas é obrigatório para tirar qualquer coisa desse nó.
> 
> A página do nó [Processador de pixels](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md) fornece exemplos úteis de projetos para trabalhar com gráficos de funções.


## Parâmetros

|  |  |
| --- | --- |
| <b>função de Processador de valor</b> *Qualquer tipo de valor disponível* | [gráfico de função Substance](../../../../function-graphs/the-function-graph/the-function-graph.md) avaliado para calcular o valor de saída. |

## Conectores de entrada

|  |  |
| --- | --- |
| <b>Imagem de entrada #</b> *Tons de cinza/Cor* | Use um nó [Cor de exemplo](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) ou [Tons de cinza de amostra](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) para acessar os valores na entrada do índice especificado. |


## Exemplos

*Em breve.*
