---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/curve.html"
breadcrumb-title: ""
description: Use o nó Curva para ajustar os valores de textura usando curvas personalizáveis para um controle preciso de cor e brilho.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Curve
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Curva
user-guide-description: ""
user-guide-title: ""
source-git-commit: c388146ea8751b2e33126d66a0a7c9543103de0b
workflow-type: tm+mt
source-wordcount: '608'
ht-degree: 2%
---

# Curva

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Nó atômico: curva](../atomic-nodes.resources/comp_curve.png "Nó atômico: curva"){width="200px"}

<b>Entrada:</b> Nós Atômicos

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Remapeia os valores em uma imagem usando uma curva personalizada.

O nó fornece uma interface para o remapeamento de tonalidade de imagem, semelhante a outros aplicativos de edição de imagem 2D. O usuário pode colocar pontos e ajustar curvas de Bézier para remapear a entrada, que pode ser em tons de cinza ou colorida.É especialmente útil quando usado com transições de gradiente para remapeá-los para um perfil de height específico; permite uma modelagem muito precisa de perfis de chanfro e semelhantes.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="curve.resources/curve-tooltip.gif" alt="dica de ferramenta de curva" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Ao contrário da maioria dos outros nós, o nó Curva não tem uma interface padrão típica com controles deslizantes e parâmetros, mas em vez disso apresenta um editor de curva completo. Consulte a seção expansível abaixo sobre como usá-lo.

[No entanto, isso significa que nenhum dos parâmetros de um nó de Curva pode ser exposto a um subgrafo](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md). A única opção aqui é usar uma [Chave Múltipla](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/multi-switch/multi-switch.md) para alternar entre diferentes perfis de curva.



## Parâmetros

|  |  |
| --- | --- |
| <b>Aplicar/Expor curva</b> *Booleano* | Permite copiar a curva do usuário para a saída em vez de aplicá-la à imagem de entrada |
| <b>Endereçamento de curva</b> *Booleano* | Esse parâmetro determina como os pixels HDR fora do intervalo [0, 1] na entrada são tratados: apertados ou dobrados até [0, 1]. |
| <b>Curva</b> *Matriz de chaves curvas* | A curva personalizada usada para mapear os valores de tons de cinza de entrada.   Pode ser editado usando o [Editor de curvas](#curve-editor). |

## Editor de curva

### Criar e mover um ponto

Para criar um ponto, basta clicar duas vezes em qualquer lugar na Visualização de curva:

![](curve.resources/createmovepoint.gif)

### Controle da influência do ponto

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Para obter resultados precisos, os nós curvos oferecem modos diferentes para cada ponto:

</td>
<td style="border: 0;" valign="top">

![](curve.resources/curvepointsmodes.gif){zoomable="yes"}

</td>
</tr>
</table>

![](curve.resources/reset.png){width="20px"} Redefina o modo de ponto para o valor padrão.

![](curve.resources/lock.png){width="20px"} Bloqueie/desbloqueie os 2 manipuladores de bézier para que o usuário possa movê-los juntos ou independentemente.

![](curve.resources/bezier_both.png){width="20px"} Ambos os lados do ponto são controlados por um manipulador de Bezier.

![](curve.resources/bezier_r.png){width="20px"} O lado direito do ponto é controlado por um manipulador de Bezier enquanto o lado esquerdo permanece plano.

![](curve.resources/bezier_l.png){width="20px"} O lado esquerdo do ponto é controlado por um manipulador de Bezier enquanto o lado direito permanece plano.

![](curve.resources/flat.png){width="20px"} Os lados do ponto permanecem planos

### Mostrar histograma de entrada

Você pode mostrar/ocultar o histograma de sua entrada clicando em ![](curve.resources/histogram.png){width="20px"}.

![](curve.resources/input_histogram.png)

### Controle de cada canal individualmente (entrada de cores)

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Quando a entrada é um nó de cor, você pode ajustar a curva para cada canal:

Basta selecionar a curva que deseja ajustar na lista suspensa localizada na parte superior direita:

</td>
<td style="border: 0;" valign="top">

![](curve.resources/channels_curves.png){zoomable="yes"}

</td>
</tr>
</table>

No modo de curva de RGB, você pode alternar as curvas de canais individuais clicando em ![](curve.resources/channels.png){width="20px"}.



### Alinhamento, espelhamento e inversão

Se você clicar com o botão direito do mouse na vista de curva, irá obter mais algumas opções.

* **Alinhar parte superior:** alinhe os pontos selecionados horizontalmente com o mais alto.
* **Alinhar ao meio:** alinhe os pontos selecionados horizontalmente ao height médio da seleção.
* **Alinhar abaixo:** alinhe os pontos selecionados horizontalmente com o mais baixo.
* **Distribuir horizontalmente/verticalmente:** Distribuir os pontos no eixo selecionado
* **Virar horizontalmente/verticalmente:** vire os pontos selecionados de acordo com o eixo selecionado.
* **Espelhar horizontalmente/verticalmente:** espelha a curva inteira, de acordo com o eixo selecionado

### Atalhos de teclado

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>LMB + arrastar</b>

Desenhe uma caixa de seleção.

</td>
<td style="border: 0;" valign="top">

![](curve.resources/lmb_drag.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Shift + arrastar</b>

Restringir o movimento nos eixos X ou Y.

</td>
<td style="border: 0;" valign="top">

![](curve.resources/shift_drag.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Alt + LMB + arrastar</b>

Quebre temporariamente as alças para movê-las de forma independente.

</td>
<td style="border: 0;" valign="top">

![](curve.resources/alt_lmb_drag.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### Ajustar o enquadramento da curva

Ao ajustar os manipuladores, você pode estar no caso em que um manipulador está passando sobre a visualização da curva.

Nesse caso, você pode usar o botão ![](curve.resources/fit.png){width="20px"} para ajustar o tamanho ao conteúdo.

O botão ![](curve.resources/frame.png){width="20px"} redefine o nível de zoom como 1.

</td>
<td style="border: 0;" valign="top">

![](curve.resources/adjust_frame.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>


## Conectores de entrada

|  |  |
| --- | --- |
| <b>Entrada</b> *Tons de Cinza/Cor* PRIMÁRIO | A imagem a ser processada. |


## Exemplos

*Em breve.*
