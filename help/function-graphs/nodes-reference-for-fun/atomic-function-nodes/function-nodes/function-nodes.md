---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/function-nodes.html"
breadcrumb-title: ""
description: Acesse nós de função nos gráficos de função do Substance 3D Designer para chamar e executar gráficos de função personalizados.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Function
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Função
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '408'
ht-degree: 0%
---

# Nós de função

Os nós de função transformam o valor de entrada de acordo com a função matemática que representam.

Embora seus conectores de entrada geralmente não sejam tipados, eles não suportam todos os tipos de valor.

## Lista de nós

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Ícone de nó Pow](function-nodes.resources/Pow_Node.jpg "Ícone de nó Pow")

</td>
<td width="75%" style="border: 0;" valign="top">

**Pow**

Retorna a primeira entrada elevada à potência da segunda entrada: `X^Y`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![ícone do nó Pow](function-nodes.resources/2Pow_Node.jpg "ícone do nó Pow")

</td>
<td width="75%" style="border: 0;" valign="top">

**2Pow**

Retorna 2 à potência do valor de entrada: `2^X`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Ícone de nó Raiz Quadrada](function-nodes.resources/SquareRoot_Node.jpg "ícone de nó Raiz Quadrada")

</td>
<td width="75%" style="border: 0;" valign="top">

**Raiz quadrada**

Retorna a raiz quadrada de seu valor de entrada: `√X`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Ícone de nó exponencial](function-nodes.resources/Exponential_Node.jpg "Ícone de nó exponencial")

</td>
<td width="75%" style="border: 0;" valign="top">

**Exponencial**

Retorna o valor exponencial de seu valor de entrada: `e^X`\
`e` é aproximadamente igual a 2.7182818.

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Ícone de nó de logaritmo](function-nodes.resources/Logarithm_Node.jpg "Ícone de nó de logaritmo")

</td>
<td width="75%" style="border: 0;" valign="top">

**Logaritmo**

Retorna o logaritmo natural do valor de entrada: `ln(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Ícone de nó da Base do Logaritmo 2](function-nodes.resources/LogarithmBase2_Node.jpg "Ícone de nó da Base do Logaritmo 2")

</td>
<td width="75%" style="border: 0;" valign="top">

**Base do logaritmo 2**

Retorna o logaritmo de base 2 de seu valor de entrada: `log2(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Ícone de nó absoluto](function-nodes.resources/Absolute_Node.jpg "Ícone de nó absoluto")

</td>
<td width="75%" style="border: 0;" valign="top">

**Absoluto**

Retorna o valor absoluto de sua entrada: `abs(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Ícone de nó Ceil](function-nodes.resources/Ceil_Node.jpg "Ícone de nó Ceil")

</td>
<td width="75%" style="border: 0;" valign="top">

**Ceil**

Arredonda o valor de entrada para cima. Retorna o menor valor inteiro não menor que X: `ceil(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![ícone do nó do Número inteiro](function-nodes.resources/Floor_Node.jpg "ícone do nó do Número inteiro")

</td>
<td width="75%" style="border: 0;" valign="top">

**Número inteiro**

Arredonda o valor de entrada para baixo. Retorna o maior valor inteiro não maior que X: `floor(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Ícone do nó de Interpolação Linear](function-nodes.resources/LinearInterpolation_Node.jpg "ícone do nó de Interpolação Linear")

</td>
<td width="75%" style="border: 0;" valign="top">

**Interpolação linear**

Retorna a interpolação linear entre dois valores na função de um valor flutuante: `(1 - X) * A + X * B`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Ícone de nó mínimo](function-nodes.resources/Minimum_Node.jpg "Ícone de nó mínimo")

</td>
<td width="75%" style="border: 0;" valign="top">

**Mínimo**

Retorna o menor dos dois valores de entrada: `min(A, B)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Ícone de nó máximo](function-nodes.resources/Maximum_Node.jpg "Ícone de nó máximo")

</td>
<td width="75%" style="border: 0;" valign="top">

**Máximo**

Retorna o maior dos dois valores de entrada: `max(A, B)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Ícone de nó cosseno](function-nodes.resources/Cosine_Node.jpg "Ícone de nó cosseno")

</td>
<td width="75%" style="border: 0;" valign="top">

**Cosseno**

Retorna o cosseno de seu valor de entrada em radianos: `cos(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Ícone de nó seno](function-nodes.resources/Sine_Node.jpg "Ícone de nó seno")

</td>
<td width="75%" style="border: 0;" valign="top">

**Seno**

Retorna o seno de seu valor de entrada em radianos: `sin(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Ícone de nó Tangent](function-nodes.resources/Tangent_Node.jpg "ícone de nó Tangent")

</td>
<td width="75%" style="border: 0;" valign="top">

**Tangente**

Retorna a tangente de seu valor de entrada em radianos: `tan(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![ícone do nó do Arco tangente 2](function-nodes.resources/ArcTangent2_Node.jpg "ícone do nó do Arco tangente 2")

</td>
<td width="75%" style="border: 0;" valign="top">

**Arco tangente 2**

Retorna o ângulo entre o vetor 2D de entrada e a horizontal.

É o recíproco da função **Cartesiana**.\
Não é necessário alternar o componente X e Y do vetor de entrada como na função `atan2` usual.

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Ícone de nó absoluto](function-nodes.resources/Absolute_Node.jpg "Ícone de nó absoluto")

</td>
<td width="75%" style="border: 0;" valign="top">

**Cartesiano**

Converte coordenadas polares em coordenadas cartesianas.

É o recíproco da função **Arco tangente 2**: `Length * Float2(cos(Angle), sin(Angle))`\
Coordenadas polares são uma distância da origem e um ângulo em radianos da horizontal.

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Ícone de nó aleatório](function-nodes.resources/Random_Node.jpg "Ícone de nó aleatório")

</td>
<td width="75%" style="border: 0;" valign="top">

**Aleatório**

Retorna um valor aleatório entre 0 e o valor de entrada `X`

</td>
</tr>
</table>
