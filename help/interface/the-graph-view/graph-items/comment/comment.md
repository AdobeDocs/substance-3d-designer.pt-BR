---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/interface/the-graph-view/graph-items/comment.html"
breadcrumb-title: ""
description: Adicione comentários aos gráficos do Substance 3D Designer para documentar seu fluxo de trabalho e explicar as conexões de nós.
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items > Comment
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Comentário
user-guide-description: ""
user-guide-title: ""
source-git-commit: a1a8bdb1edb8783023191adc10e4351c7e510782
workflow-type: tm+mt
source-wordcount: '351'
ht-degree: 1%
---

# Comentário

<table>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Item de gráfico: Comentário](../graph-items.resources/graphatomic_comment.png "Item de gráfico: Comentário"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

Um comentário é simplesmente um pedaço de texto flutuante que pode ser colocado em qualquer lugar de um gráfico.

Destina-se a anotar e explicar partes de um gráfico. Sua propriedade <b>Description</b> contém o texto que está sendo exibido.

</td>
</tr>
</table>

>[!NOTE]
>
> Os comentários têm quebra de linha automática, o que visa minimizar seu impacto em um gráfico.

## Criação de comentários

O tipo padrão de comentário é colocado independentemente dos nós no gráfico.

Ela pode ser criada das seguintes maneiras:

+++ Menu Nó

Pressione a **Barra de espaço** no modo de exibição Gráfico para abrir o **menu Nó** e selecione o item &#39;Comentário&#39; na lista.

Digite `comment` no campo de pesquisa para exibir o item e localizá-lo mais rapidamente.

+++

+++ Atalho

Se um atalho de teclado estiver mapeado para o item &#39;Comentário&#39; nas [Preferências](../../../../interface/preferences-window/preferences-window.md), pressione esse atalho quando o Modo de Exibição de Gráfico tiver foco.

+++

+++ Menu contextual

Na Exibição de Gráfico, pressione **RMB** em qualquer objeto ou em um espaço vazio e selecione a opção **Adicionar Comentário**.

+++

+++ Barra de ferramentas Gráfico

Na barra de ferramentas Exibição de Gráfico, clique no botão &#39;Comentário&#39; na **Paleta de nós**.

+++

+++ Biblioteca

Na Biblioteca, selecione a categoria **Itens de gráfico** e arraste e solte o item &#39;Comentário&#39; no Modo de Exibição de Gráfico.

+++

>[!TIP]
>
> Quando um comentário é criado, sua propriedade “Description” ganha foco automaticamente para que você possa editar imediatamente o texto do comentário.

## Comentários com pai

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

Um comentário com parentesco é um comentário *anexado a um nó específico* no gráfico para que, quando o nó for movido, o comentário siga e, quando o nó for excluído, o comentário seja excluído junto com ele.

Comentários criados quando um nó *único* está selecionado no momento ou por meio do menu contextual de um único nó são pai desse nó.

Passar o mouse sobre um comentário com parentesco realçará o nó ao qual ele está anexado.

</td>
<td width="30%" style="border: 0;" valign="top">

![Comentários: comentários com parentesco](comment.resources/graph-comment_parented.gif "Comentários: comentários com parentesco"){zoomable="yes"}

</td>
</tr>
</table>

## formatação HTML

O texto pode ser formatado usando tags HTML. Essa formatação é alternada usando o botão ![](comment.resources/graph-frames_html-markup-button.png) <b>marcação de HTML</b> na propriedade <b>Descrição</b> do comentário.

>[!TIP]
>
> Saiba mais sobre este recurso na seção <b>Descrição</b> da documentação de [Quadros](../../../../interface/the-graph-view/graph-items/frame/frame.md).

![Comentários: marcação HTML](comment.resources/graph-comment_html-markup.gif "Comentários: marcação HTML"){zoomable="yes" align="center"}
