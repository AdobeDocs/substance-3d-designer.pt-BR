---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/get-nodes.html"
breadcrumb-title: ""
description: Acesse os nós Obter nos gráficos de função do Substance 3D Designer para recuperar valores de variáveis e dados.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Variables
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Variáveis
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '477'
ht-degree: 1%
---

# Variáveis

Variáveis são uma forma de **armazenar valores** para buscá-los posteriormente (**Obter**) e/ou modificá-los (**Definir**).

![gráfico de função Substance - Obter gráfico de função float](get-nodes.resources/assign-getfloat.gif "Substance - Obter float"){width="80%" zoomable="yes" align="center"}

O que um nó Get essencialmente faz é pegar uma variável dinâmica e retorná-la a partir da saída Get Nodes para uso em uma função. Estes nós Get formam o vínculo entre os Parâmetros de Entrada definidos nos [parâmetros de gráfico](../../../../compositing-graphs/graph-parameters/graph-parameters.md) e nas [funções de parâmetro](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md).

Sempre que usar um nó Obter, você deverá selecionar um valor disponível no menu suspenso. Obter nós **obterá um valor do tipo correspondente**. Isso significa que você verá apenas as opções válidas no menu de um nó Obter; nunca será possível escolher uma opção inválida. Se uma variável não estiver disponível, isso significa que há uma incompatibilidade de tipos

Há várias **variáveis internas**: variáveis especiais predefinidas que você não pode se declarar. Estes são bastante importantes e para os nós abaixo é listado quais variáveis do sistema estão disponíveis.

Quando um parâmetro é [exposto](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md), ele consiste em aplicar uma função de parâmetro nele que inclua apenas um nó Get do tipo correto.


## Obter

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Obter flutuação2 - Ícone](get-nodes.resources/fn_variables_getfloat2.png "Obter flutuação2 - Ícone"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

Esses nós permitem buscar o valor de uma variável que existe *no escopo atual*.

O nome da variável que está sendo buscada é definido na área de Propriedades.

</td>
</tr>
</table>

Nós &#39;Get&#39; algumas limitações que você precisa ter em mente:

* **Eles são digitados**, portanto, é necessário verificar se a variável contém um valor do mesmo tipo que o nó. As inconsistências de tipo são relatadas no Console.
* **Eles não verificam a existência da variável** no escopo atual. Variáveis não encontradas são relatadas no Console.
* Em funções complexas que usam nós de fluxo de controle, como Sequência, tenha cuidado com a **ordem na qual você define e obtém variáveis**. Quando o Designer detecta um caso de “Obter antes de definir”, ele é relatado no Console.

>[!NOTE]
>
> Vários nós &#39;Get&#39; oferecerão variáveis internas para acessar valores existentes de acordo com o contexto atual - por exemplo: a posição atual do pixel em um Processador de pixels, o modo de divisão em blocos gráficos atual de um nó, ...
> 
> Todas as variáveis internas estão listadas em [esta página dedicada](../../../../function-graphs/variables/system-variables/system-variables.md).

### Obter nós

+++ Precisão decimal

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![Obter flutuação - Ícone](get-nodes.resources/fn_variables_getfloat.png "Obter flutuação - Ícone"){width="200px"}\
**Obter Precisão decimal**

</td>
<td width="25%" style="border: 0;" valign="top">

![Obter flutuação2 - Ícone](get-nodes.resources/fn_variables_getfloat2.png "Obter flutuação2 - Ícone"){width="200px"}\
**Obter Precisão decimal2**

</td>
<td width="25%" style="border: 0;" valign="top">


![Obter flutuante3 - Ícone](get-nodes.resources/fn_variables_getfloat3.png "Obter flutuante3 - Ícone"){width="200px"}\
**Obter Precisão decimal3**

</td>
<td width="25%" style="border: 0;" valign="top">

![Obter flutuação4 - Ícone](get-nodes.resources/fn_variables_getfloat4.png "Obter flutuação4 - Ícone"){width="200px"}\
**Obter Precisão decimal4**

</td>
</tr>
</table>

+++

+++ Inteiros

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![Obter inteiro - Ícone](get-nodes.resources/fn_variables_getint.png "Obter inteiro - Ícone"){width="200px"}
**Obter Inteiro**

</td>
<td width="25%" style="border: 0;" valign="top">

![Obter inteiro2 - Ícone](get-nodes.resources/fn_variables_getint2.png "Obter inteiro2 - Ícone"){width="200px"}\
**Obter Inteiro2**

</td>
<td width="25%" style="border: 0;" valign="top">

![Obter inteiro3 - Ícone](get-nodes.resources/fn_variables_getint3.png "Obter inteiro3 - Ícone"){width="200px"}\
**Obter Inteiro3**

</td>
<td width="25%" style="border: 0;" valign="top">

![Obter inteiro4 - Ícone](get-nodes.resources/fn_variables_getint4.png "Obter inteiro4 - Ícone"){width="200px"}\
**Obter Inteiro4**

</td>
</tr>
</table>

+++

+++ Outros

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![Obter booleano - Ícone](get-nodes.resources/fn_variables_getboolean.png "Obter booleano - Ícone"){width="200px"}\
**Obter Booleano**

</td>
<td width="25%" style="border: 0;" valign="top">

![Obter cadeia de caracteres - Ícone](get-nodes.resources/fn_variables_getstring.png "Obter cadeia de caracteres - Ícone"){width="200px"}\
**Obter Cadeia de Caracteres**

</td>

<td width="25%" style="border: 0;" valign="top">
</td>
<td width="25%" style="border: 0;" valign="top">
</td>
</tr>
</table>

+++

## Definir

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Definir: ícone de nó](get-nodes.resources/fn_variables_set.png "Definir: ícone de nó"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

Descrição ainda não disponível.

</td>
</tr>
</table>

## É definido

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Está definido: ícone de nó](get-nodes.resources/fn_variables_isdefined.png "Está definido: ícone de nó"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

Descrição ainda não disponível.

</td>
</tr>
</table>
