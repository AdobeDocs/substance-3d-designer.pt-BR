---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/fx-map.html"
breadcrumb-title: ""
description: Use o nó FX-Map para aplicar gráficos de função a texturas a fim de criar efeitos e padrões processuais.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > FX-Map
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: FX-Map
user-guide-description: ""
user-guide-title: ""
source-git-commit: c388146ea8751b2e33126d66a0a7c9543103de0b
workflow-type: tm+mt
source-wordcount: '341'
ht-degree: 1%
---

# FX-Map

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Nó atômico: FX-Map](../atomic-nodes.resources/comp_fxmaps.png "Nó atômico: FX-Map"){width="200px"}

<b>Entrada:</b> Nós Atômicos

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

O FX-Map pode replicar e subdividir uma imagem ou entrada de padrão várias vezes e controlar a distribuição de cada padrão graças a parâmetros e funções lógicas.

É um dos nós atômicos mais poderosos, bem como o nó mais complexo disponível na aplicação.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="fx-map.resources/fxmap-tooltip.gif" alt="dica de ferramenta fx-map" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Semelhante ao [Processador de pixels](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md), cabe a você definir e criar as funções que determinam o comportamento e a saída deste nó.


>[!TIP]
>
> Consulte o [guia dedicado](../../../../function-graphs/fxmaps/fxmaps.md) para saber mais e entender mais sobre o processo FX-Map.

>[!IMPORTANT]
>
> É recomendável estar familiarizado com todos os aspectos do software e não ter problemas para criar [funções matemáticas](../../../../function-graphs/function-graphs.md) para os parâmetros antes de tentar usar o nó FX-Map.


Lembre-se de que, diferentemente de outros nós, a maior parte do comportamento de um FX-Map não é determinada pelos parâmetros, mas [editando as funções FX-Map](../../../../function-graphs/fxmaps/fxmaps.md) dentro dele.

|  |  |
| --- | --- |
| <b>Modo de cores</b> *Booleano* | Alterna entre uma imagem em tons de cinza e uma imagem colorida de saída. A cor será muito mais lenta do que a escala de cinza. |
| <b>Fundo</b> *Precisão decimal/Precisão decimal 4* | Define a cor inicial do plano de fundo na qual serão compostos os resultados. |
| <b>Região de renderização</b> *Precisão decimal 4* | Permite definir o intervalo de pixels inicial para cada lado do FX-Map, resultando em um efeito de amplificação. |
| <b>Região de divisão</b> *Precisão decimal 4* | Permite que você desloque a distância de divisão em blocos gráficos do FX-Map. |
| <b>Selecionar para fora</b> *Booleano* | Executa uma otimização por [remoção](../../../../learning-tutorials/essentials/glossary/glossary.md#c) de padrões que estão fora do intervalo normal. |
| <b>Aspereza</b> *Precisão decimal* | Funciona como um multiplicador de profundidade e opacidade. Isso aplica uma tendência ao processo de mesclagem do FX-map. |
| <b>Opacidade global</b> *Precisão decimal* | Define a opacidade global da saída do FX-map. |

## Guia do FX-Map

*Em breve.*

## Conectores de entrada

|  |  |
| --- | --- |
| <b>Fundo</b> *Tons de Cinza/Cor* PRIMÁRIO | A cor de plano de fundo da imagem de saída. |
| <b>Imagem de entrada #</b> *Tons de cinza/Cor* |  |


## Exemplos

![](fx-map.resources/fxmap_example.png)

## Projetos de amostra

<table style="border: 0">
{{sample-fx-maps-grid}}
{{sample-fx-maps-noise}}
</table>

## Projetos de amostra

<table style="border: 0">
{{sample-fx-maps-grid}}
{{sample-fx-maps-noise}}
</table>
