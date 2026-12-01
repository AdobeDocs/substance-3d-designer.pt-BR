---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/working-with-3d-scenes/extracting-materials-values-and-textures.html"
breadcrumb-title: ""
description: Extraia propriedades de material de cenas 3D para usar em gráficos de Substance para fluxos de trabalho de criação de material.
helpx_creative_field: ""
helpx_description: Designer > Working with 3D scenes > Extracting materials values and textures
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Extraindo valores e texturas de materiais
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: 275f2886ffb55c83739d20ddb5842b9edb1acab6
workflow-type: tm+mt
source-wordcount: '853'
ht-degree: 0%
---

# Extraindo valores e texturas de materiais

As propriedades dos materiais podem ser extraídas para serem usadas em gráficos de Substance.

## Novo gráfico do textura

A ação Criar gráfico a partir de entradas de textura cria um novo gráfico de Substance com todas as texturas usadas por um material

Algumas coisas acontecem ao usar esta ação:

* Um gráfico de Substance com o nome do material criado no local selecionado.
* Um [recurso de bitmap](../../../../resources/bitmap-resource/bitmap-resource.md) é criado para cada textura usada pelo material e colocado em uma pasta nomeada após o material, em uma pasta &#39;Recursos&#39;.
* No gráfico, os nós [Bitmap](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md) são criados para cada um desses recursos de bitmap e conectados automaticamente aos nós [Saída](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) configurados após as propriedades de material usando o textura.
* Se cada canal de uma mesma textura for usado para orientar propriedades de material diferentes (a técnica é chamada de [embalagem de canal](../../../essentials/glossary/glossary.md#c)), os nós de [conversão de tons de cinza](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/grayscale-conversion/grayscale-conversion.md) serão adicionados automaticamente para selecionar os canais apropriados.
* O gráfico é conectado automaticamente ao material e sua aparência não deve ser alterada até que você faça edições no gráfico.

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![Criar gráfico a partir de entradas de textura - Ação no visor &#39;Visualização 3D&#39;](extracting-materials-values-and-textures.resources/createGraphFromTexturesActionViewport.png "Criar gráfico a partir de entradas de textura - Ação no visor &#39;Visualização 3D&#39;"){zoomable="yes"}

*Ação no Visualização 3D viewport*

</td>
<td style="border: 0;" valign="top">

![Criar gráfico a partir das entradas de textura - Ação no menu &#39;Materiais&#39;](extracting-materials-values-and-textures.resources/createGraphFromTexturesActionMaterials.png "Criar gráfico a partir das entradas de textura - Ação no menu &#39;Materiais&#39;"){zoomable="yes"}

*Ação no menu Materiais*

</td>
<td style="border: 0;" valign="top">

![Criar gráfico a partir de entradas de textura - Ação no encaixe &#39;Propriedades&#39;](extracting-materials-values-and-textures.resources/createGraphFromTexturesActionProps.png "Criar gráfico a partir de entradas de textura - Ação no encaixe &#39;Propriedades&#39;"){zoomable="yes"}

*Ação na área de Propriedades*

</td>
</tr>
</table>

![Resultado da criação de gráfico a partir de texturas de material](extracting-materials-values-and-textures.resources/createGraphFromTexturesResult.png "Resultado da criação de gráfico a partir de texturas de material"){zoomable="yes"}

*Resultado da criação do gráfico a partir de texturas de material*

+++Demonstração
![Criar gráfico a partir de entradas de textura - Demonstração](extracting-materials-values-and-textures.resources/createGraphFromTextures.gif "Criar gráfico a partir de entradas de textura - Demonstração"){zoomable="yes"}



+++

>[!TIP]
>
> Você pode acessar a ação rápida e diretamente na porta de visualização do Visualização 3D, colocando o cursor no objeto e pressionando <b>Shift+LMB</b> para selecioná-lo. em seguida, clique em RMB para acessar um menu contextual que hospeda a ação.

>[!NOTE]
>
> Para formatos que usam o *textura incorporado* (por exemplo: USDZ), as texturas precisam ser extraídas e copiadas em disco. Isso resulta em uma etapa adicional para selecionar o local para o qual as texturas devem ser extraídas.

## Extrair textura

A ação “Extrair textura para gráfico” cria um novo nó Bitmap em um gráfico existente para uma textura usada por um material.

Algumas coisas acontecem ao usar esta ação:

* Um [recurso de bitmap](../../../../resources/bitmap-resource/bitmap-resource.md) é criado para a textura usada pelo material e colocado em uma pasta nomeada após o material, em uma pasta &#39;Recursos&#39;.
* No gráfico selecionado, um nó [Bitmap](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md) é criado para esse recurso de bitmap e conectado automaticamente a um nó [Saída](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) configurado após a propriedade de material que usa essa textura.

Se uma Saída configurada para a propriedade de material *já existir* no gráfico, *nenhum nó será criado* e apenas a criação do recurso de bitmap será executada.

Por exemplo: extrair uma textura da propriedade &#39;Cor de base&#39; para um gráfico que já hospeda um nó de Saída configurado para &#39;Cor de base&#39; resultará em nenhum nó criado no gráfico.

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![Extrair textura para gráfico - Ação na área de Propriedades](extracting-materials-values-and-textures.resources/extractTextureAction.png "Extrair textura para gráfico - Ação na área de Propriedades"){zoomable="yes"}

Ação para a propriedade de material na área de Propriedades

</td>
<td style="border: 0;" valign="top">

![Extrair textura para gráfico - caixa de diálogo “Selecionar gráfico de destino”](extracting-materials-values-and-textures.resources/extractSelectGraph.png "Extrair textura para gráfico - caixa de diálogo “Selecionar gráfico de destino”"){zoomable="yes"}

Caixa de diálogo “Selecionar gráfico de destino”

</td>
<td style="border: 0;" valign="top">



</td>
</tr>
</table>

![Resultado da extração da textura](extracting-materials-values-and-textures.resources/extractTextureResult.png "Resultado da extração da textura"){zoomable="yes"}

Resultado da extração da textura

+++Demonstração
![Extrair textura para gráfico - Demonstração](extracting-materials-values-and-textures.resources/extractTextureToGraph.gif "Extrair textura para gráfico - Demonstração"){zoomable="yes"}



+++

A ação &#39;Extrair textura como recurso&#39; cria apenas um recurso de bitmap para a textura usada pelo material e o coloca em uma pasta nomeada após o material, em uma pasta &#39;Recursos&#39;.

>[!NOTE]
>
> Para formatos que usam o *textura inserido* (por exemplo: USDZ), a textura precisa ser extraída e copiada em disco. Isso resulta em uma etapa adicional para selecionar o local para o qual a textura deve ser extraída.

## Extrair valor

A ação &#39;Extrair valor para gráfico&#39; cria um novo nó [Processador de valor](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md) em um gráfico existente para um valor de propriedade de material.

Algumas coisas acontecem ao usar esta ação:

* No gráfico selecionado, um nó [Processador de valor](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md) é criado para esse valor de propriedade e conectado automaticamente a um nó [Saída](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) configurado após essa propriedade de material.
* No [gráfico de função Substance](../../../../function-graphs/function-graphs.md) do nó de Processador de valor, um [nó de constante](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/constant-nodes/constant-nodes.md) correspondente ao tipo de valor é criado, definido como o valor extraído conforme definido como a saída do gráfico.

Se uma Saída configurada para a propriedade de material *já existir* no gráfico, *nenhum nó será criado*.

Por exemplo: extrair um valor da propriedade &#39;Nível de anisotropia&#39; para um gráfico que já hospeda um nó de Saída configurado para &#39;Nível de anisotropia&#39; resultará em nenhum nó criado no gráfico.

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![Extrair valor para gráfico - Ação no Dock de propriedades](extracting-materials-values-and-textures.resources/extractValueAction.png "Extrair valor para gráfico - Ação no Dock de propriedades"){zoomable="yes"}

Ação para a propriedade de material na área de Propriedades

</td>
<td style="border: 0;" valign="top">

![Extrair valor para gráfico - caixa de diálogo “Selecionar gráfico de destino”](extracting-materials-values-and-textures.resources/extractSelectGraph.png "Extrair valor para gráfico - caixa de diálogo “Selecionar gráfico de destino”"){zoomable="yes"}

Caixa de diálogo “Selecionar gráfico de destino”

</td>
<td style="border: 0;" valign="top">

![Extrair valor para gráfico - Nó constante na função do nó de Processador de valor](extracting-materials-values-and-textures.resources/extractValueResult2.png "Extrair valor para gráfico - Nó constante na função do nó de Processador de valor"){zoomable="yes"}

Nó constante na função do nó Processador de valor

</td>
</tr>
</table>

![Resultado da extração de valor](extracting-materials-values-and-textures.resources/extractValueResult.png "Resultado da extração de valor"){zoomable="yes"}

Resultado da extração do valor

+++Demonstração
![Extrair valor para gráfico - Demonstração](extracting-materials-values-and-textures.resources/extractValueToGraph.gif "Extrair valor para gráfico - Demonstração"){zoomable="yes"}



+++
