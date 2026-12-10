---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/interface/the-graph-view/graph-items/dot-node.html"
breadcrumb-title: ""
description: Use nós de ponto e nós de portal no Substance 3D Designer para criar pontos de conexão e organizar o fluxo do gráfico.
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Nó ponto (também Portal)
user-guide-description: ""
user-guide-title: ""
source-git-commit: a1a8bdb1edb8783023191adc10e4351c7e510782
workflow-type: tm+mt
source-wordcount: '567'
ht-degree: 0%
---

# Nó ponto (também Portal)

<table>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Item de gráfico: Nó ponto (também Portal)](../graph-items.resources/graphatomic_dot.png "Item de gráfico: Nó ponto (também Portal)"){width="200"}

</td>
<td width="75%" style="border: 0;" valign="top">

O nó **Ponto** é um auxiliar que permite simplificar e limpar gráficos redirecionando e agrupando conexões. É especialmente útil para gráficos com muitas conexões longas que se estendem por outras conexões ou nós.

Um par de nós Ponto pode ser usado como **portais** para ocultar uma conexão que percorra uma longa distância ou em locais onde o roteamento da conexão seria desafiador.

</td>
</tr>
</table>

## Criação de nós de ponto

Os nós pontos podem ser adicionados em qualquer tipo de gráfico, em qualquer uma das seguintes maneiras:

+++ Inserir no link

Mantenha a tecla **Alt** pressionada enquanto passa o mouse sobre uma conexão para exibir a visualização do nó Ponto e, em seguida, clique em LMB para adicionar um nó Ponto na conexão nesse local.

![Inserindo um nó Ponto](dot-node.resources/dot-node-insert-optim.gif "Inserindo um nó Ponto"){zoomable="yes" align="center"}

+++

+++ Conector do nó

Pressione a tecla **Alt** enquanto arrasta uma nova conexão de um conector de nó para inserir um nó Ponto nesse local.

Você pode continuar arrastando a nova conexão e repetir a operação para rotear essa conexão como quiser.

![Ponto: criando do conector](dot-node.resources/graph-dot_create-from-connector.gif "Ponto: criando do conector"){width="80%" zoomable="yes" align="center"}

+++

+++ Menu Nó

Pressione a **Barra de espaço** para exibir o **menu Nó** e, em seguida, selecione o item “Ponto” ou digite `dot` no campo de pesquisa para exibir o item e localizá-lo mais rapidamente.

![Nó ponto no menu Nó](dot-node.resources/dot-node-insert-menu.png "Nó ponto no menu Nó"){width="80%" zoomable="yes" align="center"}

+++

>[!TIP]
>
> Quando um nó Ponto é criado, sua propriedade &#39;Nome&#39; ganha foco automaticamente para que você possa editar imediatamente o nome do nó.

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

## Mesclando vínculos

Mantenha **Alt** pressionado ao mover um nó Ponto sobre links que se originam da mesma origem dos nós Pontos para mesclá-los.

</td>
<td width="40%" style="border: 0;" valign="top">

![Mesclando links](dot-node.resources/dot-node-congrenate-links-optim.gif "Mesclando links"){zoomable="yes"}

</td>
</tr>
</table>

## Portais

<table style="border: 0">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

![Nó ponto como portal - ícone](dot-node.resources/dot-node-portal.png "Nó ponto como portal - ícone")

</td>
<td width="85%" style="border: 0;" valign="top">

Os nós pontos podem ser usados como **portais** para enviar dados por uma longa distância no gráfico sem ter um link longo e incômodo que prejudique a legibilidade. Isso oculta efetivamente o vínculo entre os nós Ponto.

</td>
</tr>
</table>

![Nó ponto como portal](dot-node.resources/dot-node-portal-demo.gif "Nó ponto como portal"){width="80%" zoomable="yes" align="center"}

### Criação de portais

Um portal é criado automaticamente entre dois nós de ponto - um transmissor e um receptor - quando o nó de ponto do transmissor é nomeado. A nomeação de um nó Ponto é feita por meio da configuração de um identificador exclusivo em sua propriedade **Name**.

Quando um ou mais nós Ponto nomeados existem em um gráfico, qualquer nó Ponto pode ser conectado a ele como um receptor por:

* Criar uma ligação entre a entrada do receptor e a saída de um transmissor;
* Selecionando o nome do transmissor na propriedade **Portal de Entrada** do receptor.

Duplicar ou copiar receptores preserva sua conexão com o transmissor como um portal.

### Identificação de portais

Os nós de ponto usados como portais têm um ícone de sinal wireless colocado ao lado do conector usado como um portal.

Selecionar qualquer nó Ponto usado como um portal exibe as conexões ocultas a outros portais como uma linha tracejada.

### Exclusão de portais

Um portal é excluído quando o **Nome** do transmissor é limpo ou quando a conexão oculta é excluída por:

* Selecionar um portal, depois selecionar a conexão oculta e excluí-la;
* Selecionando o receptor e pressionando o botão **X** ao lado do menu suspenso **Portal de Entrada** em Propriedades.

>[!IMPORTANT]
>
> Não há suporte para o uso de nós de ponto como portais em [gráficos FX-Map](../../../../function-graphs/fxmaps/fxmaps.md).

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

### Tutorial

Produzimos um tutorial dedicado sobre nós de ponto como portais. Clique na miniatura para assisti-la no YouTube.

</td>
<td width="50%" style="border: 0;" valign="top">

[![dot-node-portal-tutorial.jpg](dot-node.resources/dot-node-portal-tutorial.jpg)](https://www.youtube.com/watch?v=n8ihB3YBRPo)

</td>
</tr>
</table>
