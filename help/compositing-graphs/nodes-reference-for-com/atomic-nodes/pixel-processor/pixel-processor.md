---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/pixel-processor.html"
breadcrumb-title: ""
description: Use o nó Processador de pixels para processar pixels individuais usando expressões personalizadas para manipulação avançada de textura.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Pixel processor
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Processador de pixels
user-guide-description: ""
user-guide-title: ""
source-git-commit: 690c13636931baf27895640648dd4a90b10c5d08
workflow-type: tm+mt
source-wordcount: '353'
ht-degree: 1%
---

# Processador de pixels

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Nó atômico: Processador de pixels](pixel-processor.resources/comp_pixelprocessor_1.png "Nó atômico: Processador de pixels"){width="100%"}

<b>Entrada:</b> Nós Atômicos

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Gera uma imagem na qual o valor de cada pixel é o resultado do [gráfico de função Substance](../../../../function-graphs/the-function-graph/the-function-graph.md) especificado.

O Processador de pixels permite executar uma função personalizada para cada pixel retornado como saída, em uma entrada opcional.

É de longe o nó mais versátil, pois permite que qualquer operação matemática seja executada e retorne resultados dentro do seu gráfico.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="pixel-processor.resources/pixel-processor-tooltip.gif" alt="dica de ferramenta do processador de pixels" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Semelhante ao [FX-Map](../../../../function-graphs/fxmaps/fxmaps.md), ele requer a configuração da funcionalidade interna para executar qualquer ação. A diferença entre o Processador de pixels e o FX-Map é que ele não está focado no posicionamento de padrões, com várias funções controlando a forma e o posicionamento dos padrões. Em vez disso, uma única função é executada em paralelo para cada pixel, onde cada pixel não tem conhecimento dos resultados de cálculo de seus vizinhos.

O Processador de pixels é semelhante ao [Processador de valor](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md), que é executado somente com valores únicos e pode fornecer uma boa otimização em comparação ao Processador de pixels.

Para qualquer pessoa acostumada a criar funções de [sombreador](../../../../learning-tutorials/essentials/glossary/glossary.md#shader) em editores baseados em nó, o Processador de pixels deve oferecer um ambiente familiar.


>[!TIP]
>
> Um arquivo de projeto anotado que demonstra usos simples do nó de Processador de pixels está disponível na seção [Gráficos de Substance de amostra](../../../../compositing-graphs/sample-compositing-graphs/sample-substance-compositing-graphs.md) desta documentação.
> 
> O nó [Processador de valor](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md) é um bom ponto de partida para aprender sobre [gráficos de função Substance](../../../../function-graphs/the-function-graph/the-function-graph.md).
> 
> Considere também que trabalhar com esse tipo de gráfico e executar operações matemáticas é obrigatório para tirar qualquer coisa desse nó.
> 
> Também recomendamos que você se familiarize com o conceito de [UVs](../../../../learning-tutorials/essentials/glossary/glossary.md#uv), [amostragem de textura](../../../../learning-tutorials/essentials/glossary/glossary.md#texture-sampling) e vetores.


## Parâmetros

|  |  |
| --- | --- |
| <b>Modo de cores</b> *Booleano* | Alterna entre uma imagem em tons de cinza e uma imagem colorida de saída. |
| <b>Função por pixel</b> *Precisão decimal/Precisão decimal 4* | [gráfico de função Substance](../../../../function-graphs/the-function-graph/the-function-graph.md) avaliado por pixel na imagem de saída.   Use o conjunto de nós [Obter Precisão decimal2](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/get-nodes/get-nodes.md) para a variável <b>$pos</b> para acessar a posição [normalizada](../../../../learning-tutorials/essentials/glossary/glossary.md#normalization) do pixel atual. |

## Conectores de entrada

|  |  |
| --- | --- |
| <b>Imagem de entrada #</b> *Tons de cinza/Cor* | Use um nó [Cor de exemplo](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) ou [Tons de cinza de amostra](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) para acessar os valores na entrada do índice especificado. |


## Exemplos

*Em breve.*
