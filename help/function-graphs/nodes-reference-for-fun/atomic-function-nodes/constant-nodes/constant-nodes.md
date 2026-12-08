---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/constant-nodes.html"
breadcrumb-title: ""
description: Acesse nós constantes nos gráficos de função do Substance 3D Designer para definir valores e parâmetros constantes.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Constant
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Constante
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '582'
ht-degree: 0%
---

# Constante

Nós constantes são uma maneira de criar um valor estático para uso dentro de gráficos de função Substance. Diferentemente de [variáveis](../../../../function-graphs/variables/variables.md), elas não podem ser modificadas externamente.

Além disso, esta página fornece algumas informações adicionais para cada tipo de dados e casos de uso comuns.

## Inteiros

Inteiros constantes geram números inteiros e têm uma etapa de 1.

[Eles podem ser convertidos em Precisão decimal](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md), o que é recomendado ao executar qualquer operação mais complexa do que adições, subtrações e comparações simples.

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Ícone de tipo inteiro](constant-nodes.resources/fn-constant-integer.png "Ícone de tipo inteiro")

</td>
<td width="80%" style="border: 0;" valign="top">

**Inteiro**

Um inteiro possui um único componente. É útil como um índice para fazer seleções, como:

* Selecionando uma opção apresentada ao usuário como um menu suspenso. (Consulte &#39;Lista suspensa&#39; em [esta página](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md))
* Selecionando a entrada de um nó [Chave múltipla](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/multi-switch/multi-switch.md).

>[!IMPORTANT]
>
> **Não há suporte para *inteiros negativos**&#x200B;em funções de parâmetro*. Consulte [esta página](../../../../technical-issues/parameters-not-working/parameters-not-working-as-expected.md) na seção “Problemas técnicos” para obter uma solução alternativa.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Ícone de tipo Integer2](constant-nodes.resources/fn-constant-integer2.png "Ícone de tipo Integer2")

</td>
<td width="80%" style="border: 0;" valign="top">

**Inteiro2**

Um nó Integer2 gera um vetor inteiro estático de 2 componentes com `(X, Y)` componentes.\
É usado, por exemplo, para definir X e Y 2D lado a lado em um [Tile Generator](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/tile-generator/tile-generator.md).

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Ícone de tipo Integer3](constant-nodes.resources/fn-constant-integer3.png "Ícone de tipo Integer3")

</td>
<td width="80%" style="border: 0;" valign="top">

**Inteiro3**

Um nó Integer3 gera um vetor inteiro estático de 3 componentes com `(X, Y, Z)` componentes.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Ícone de tipo Integer4](constant-nodes.resources/fn-constant-integer4.png "Ícone de tipo Integer4")

</td>
<td width="80%" style="border: 0;" valign="top">

**Inteiro4**

Um nó Integer4 gera um vetor inteiro estático de 4 componentes com `(X, Y, Z, W)` componentes.

</td>
</tr>
</table>

## Precisão decimal

Precisões decimais constantes geram números fracionários, não números inteiros, o que significa que sempre terão valores após o sinal decimal, e podem ser inseridos ou diminuídos em etapas menores que 1. (Padrão: 0,01)

[As Precisões decimais podem ser convertidas em inteiros](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md), mas serão arredondadas para cima ou para baixo até o inteiro mais próximo, o que significa que os dados e a precisão serão perdidos.

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Ícone de tipo de Precisão decimal](constant-nodes.resources/fn-constant-float.png "ícone de tipo de Precisão decimal")

</td>
<td width="80%" style="border: 0;" valign="top">

**Precisão decimal**

Uma Precisão decimal, tem um único componente, o (1) é omitido do nome para abreviação. A Precisão decimal é muito comum e é usada para qualquer valor que exija um controle preciso na forma de um controle deslizante ou ângulo.\
Você pode encontrá-lo em quase todos os parâmetros do Nó. É também o tipo de dados preferido para um valor em tons de cinza!

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![ícone de tipo de Precisão decimal 2](constant-nodes.resources/fn-constant-float2.png "ícone de tipo de Precisão decimal 2")

</td>
<td width="80%" style="border: 0;" valign="top">

**Precisão decimal 2**

Um nó Precisão decimal2 gera um vetor de Precisão decimal estático de 2 componentes. Os componentes são nomeados como `X, Y`.\
É usado para [coordenadas de amostragem](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) e para [deslocamentos de transformação](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/transforms/transforms.md)

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![ícone de tipo de Precisão decimal 3](constant-nodes.resources/fn-constant-float3.png "ícone de tipo de Precisão decimal 3")

</td>
<td width="80%" style="border: 0;" valign="top">

**Precisão decimal 3**

Um nó Precisão decimal3 gera um vetor de Precisão decimal estático de 3 componentes. Os componentes são nomeados como `X,Y,Z`.\
É usado principalmente para representar [coordenadas de escala 3D](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/cube-3d/cube-3d.md) e como uma maneira mais simples de armazenar cores sem dados de Alpha.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![ícone de tipo de Precisão decimal 4](constant-nodes.resources/fn-constant-float4.png "ícone de tipo de Precisão decimal 4")

</td>
<td width="80%" style="border: 0;" valign="top">

**Precisão decimal 4**

Um Precisão decimal4 gera um Vetor de Precisão decimal estático de 4 componentes. Os componentes são nomeados como `X,Y,Z,W`.\
É a maneira preferencial de armazenar e definir informações de [Cores, onde dados XYZW representam valores RGBA.](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/uniform-color/uniform-color.md)

</td>
</tr>
</table>

## Outros

Existem dois tipos de dados adicionais dentro dos gráficos de função Substance: booleanos e strings. Cadeias de caracteres foram introduzidas junto com o nó [Texto](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md) no Designer versão 6.

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Ícone de tipo booliano](constant-nodes.resources/fn-constant-boolean.png "Ícone de tipo booliano")

</td>
<td width="80%" style="border: 0;" valign="top">

**Booleano**

Um booleano é o tipo de dados mais simples que existe, conhecendo apenas dois estados: `True` ou `False`, `1` ou `0`.\
É representado pela cor branca. Não é possível fazer intercâmbio entre Boolean e Integer sem [Projeção](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md) ou usando [nós Lógicos](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/logical-nodes/logical-nodes.md).

É uma maneira excelente de controlar o fluxo de uma função ou gráfico, usando um nó [If/Else](../control-nodes/control-nodes.md#ifelse).

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Ícone de tipo de cadeia de caracteres](constant-nodes.resources/fn-constant-string.png "Ícone de tipo de cadeia de caracteres")

</td>
<td width="80%" style="border: 0;" valign="top">

**Cadeia de Caracteres**

Um nó String gera uma String estática, isto é, um pedaço de texto.\
Ele geralmente não pode ser usado muito em conjunto com outros nós de função. Seu principal objetivo é funcionar como uma saída final para o [nó de texto](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md).

</td>
</tr>
</table>
