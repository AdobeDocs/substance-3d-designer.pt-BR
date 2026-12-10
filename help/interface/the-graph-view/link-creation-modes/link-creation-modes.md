---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/interface/the-graph-view/link-creation-modes.html"
breadcrumb-title: ""
description: Saiba mais sobre os modos de criação de links na visualização de gráfico do Substance 3D Designer para conectar nós de maneira eficiente.
helpx_creative_field: ""
helpx_description: Designer > Interface > The graph view > Link creation modes
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Modos de criação de link
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4bc8119f74d46907451904f1824a73608cec762c
workflow-type: tm+mt
source-wordcount: '424'
ht-degree: 0%
---

# Modos de criação de link

Nos gráficos de Substance, você pode conectar nós usando um dos três modos a seguir:

<table style="table-layout:fixed">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![Modo de criação do link: padrão](link-creation-modes.resources/link-creation-mode-standard.gif "Modo de criação do link: padrão"){zoomable="yes"}\
*Clique para ampliar*

</td>
<td style="border: 0;" valign="top">

![Modo de criação do link: material](link-creation-modes.resources/link-creation-mode-material.gif "Modo de criação do link: material"){zoomable="yes"}\
*Clique para ampliar*

</td>
<td style="border: 0;" valign="top">

![Modo de criação do link: material compacto](link-creation-modes.resources/link-creation-mode-compact-material.gif "Modo de criação do link: material compacto"){zoomable="yes"}\
*Clique para ampliar*

</td>
</tr>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-standard.png) **Padrão** (1)

Nenhuma condição é aplicada.

</td>
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-material.png) **Material** (2)

As entradas e as saídas são comparadas com base em seus usos.

Se apenas um dos dois tiver um uso, a conexão será executada como no modo Padrão.

</td>
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-compact.png) **Material compacto** (3)

Igual ao material.

Entradas e saídas pertencentes a um mesmo *grupo* estão recolhidas.

</td>
</tr>
</table>

Você pode alternar entre os modos a qualquer momento na barra de ferramentas do gráfico clicando no botão ![](link-creation-modes.resources/link-creation-mode.png) **Modo de criação do link** ou nos atalhos de teclado listados acima.

Nos modos **Material** e **Material compacto**, conexões entre entradas e saídas com *usos não correspondentes* são proibidas.

## Os modos

|                 | ![ícone-padrão-do-modo-de-criação-de-link.png](link-creation-modes.resources/link-creation-mode-icon-standard.png)<br>Padrão | ![link-creation-mode-icon-material.png](link-creation-modes.resources/link-creation-mode-icon-material.png)<br>Material | ![link-creation-mode-icon-compact.png](link-creation-modes.resources/link-creation-mode-icon-compact.png)<br>Material compacto |
|-----------------|-------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **Entradas** | Todas as entradas são visíveis. | Todas as entradas são visíveis | Apenas 1 entrada por grupo |
| **Saídas** | Todas as saídas são visíveis. | Todas as saídas são visíveis | Somente 1 saída por grupo |
| **Links** | Todos os vínculos ficam visíveis. | Todos os vínculos estão visíveis | Somente 1 link por grupo (verde) |
| **Conexões** | Você conecta os links um por um. | Você conecta os vínculos em conjunto como um grupo de materiais de vínculo múltiplo com base nos usos correspondentes.<br>Quando um uso está presente em uma extremidade, a conexão é Padrão. | Você conecta os vínculos em conjunto como um grupo de materiais de vínculo único. |

{style="table-layout:fixed"}

## Atribuição de grupos

<table>
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

Você deve atribuir grupos aos nós **Entrada** e **Saída** do gráfico para usar os modos **Material** e **Material compacto**.

Atribua um grupo nos parâmetros **Atributos** do nó, preenchendo o nome do grupo na propriedade **Grupo**. Um grupo pode ser qualquer valor de cadeia de caracteres e os links serão agrupados se compartilharem o *mesmo*, nome de grupo que diferencia maiúsculas de minúsculas.

Entradas e saídas agrupadas de um gráfico são denotadas visualmente por serem *delimitadas em uma cápsula escura* em instâncias de nó que fazem referência a esse gráfico.

</td>
<td width="25%" style="border: 0;" valign="top">

![Agrupar cápsula no nó](link-creation-modes.resources/link-creation-mode-group-node.png "Agrupar cápsula no nó"){zoomable="yes"}

</td>
</tr>
</table>

![Atributo de grupo](link-creation-modes.resources/link-creation-mode-group.png "Atributo de grupo"){zoomable="yes" align="center"}\
*Clique para ampliar*

## Correspondência de link com uso

Depois que os vínculos são agrupados, as entradas individuais precisam ser correspondidas com as saídas. Isso é feito por meio do atributo **Uso** dos nós **Entrada** e **Saída**. Se o uso entre a entrada e a saída *corresponder*, um link será criado. Se nenhum uso correspondente for encontrado, nenhum link será criado.

![Atributo de uso](link-creation-modes.resources/link-creation-mode-usage.png "Atributo de uso"){zoomable="yes" align="center"}\
*Clique para ampliar*
