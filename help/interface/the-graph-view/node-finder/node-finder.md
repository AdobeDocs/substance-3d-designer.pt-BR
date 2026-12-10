---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/interface/the-graph-view/node-finder.html"
breadcrumb-title: ""
description: Use o Localizador de nós para pesquisar e localizar rapidamente nós em seus gráficos de Substance para uma navegação eficiente.
helpx_creative_field: ""
helpx_description: Designer > Interface > The graph view > Node finder
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Localizador de nós
user-guide-description: ""
user-guide-title: ""
source-git-commit: e211d53716b280fb2d5681d7802047294efff6a8
workflow-type: tm+mt
source-wordcount: '1286'
ht-degree: 0%
---

# Localizador de nós

![Barra de ferramentas do localizador de nós](node-finder.resources/node-finder-toolbar.png "Barra de ferramentas do localizador de nós")

A ferramenta Localizador de Nós permite **procurar nós e variáveis** usando uma consulta de texto.\
Todos os nós que não corresponderem à consulta ficarão esmaecidos para que os resultados sejam exibidos.

A consulta pode corresponder a qualquer um destes critérios:

* Um **identificador de um gráfico** referenciado por um nó de instância
* Um **identificador de um parâmetro ou variável** exposto usado em uma função de parâmetro de nó
* **UID** de um nó (identificador exclusivo)
* O **rótulo** de um nó

A pesquisa pode percorrer [instâncias de gráfico](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) recursivamente, portanto, nós e variáveis podem ser encontrados em [subgrafos](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md).\
Se você não tiver certeza sobre o termo exato que precisa pesquisar, uma opção de pesquisa difusa estará disponível para aplicar uma tolerância à consulta.

## Interface

Na Visualização do gráfico, o Localizador de nós está localizado na extremidade direita da barra de ferramentas principal.\
Pressione **Ctrl+F** (Windows) / **Cmd+F** (macOS) para definir o foco no campo de consulta da barra de ferramentas Localizador de Nós e iniciar a pesquisa.

**Pesquisa gráficos de passagem**. Em outras palavras, uma pesquisa permanece ativa ao abrir gráficos por meio dessas ações:

* Nó de instância: abrir referência no contexto (Ctrl+E / Cmd+E) (*Observação:* a edição de gráfico no contexto precisa estar habilitada em Editar > Preferências > Gráfico)
* Processador de pixels: função Editar (Ctrl+E / Cmd+E)
* Processador de valor: função Editar (Ctrl+E / Cmd+E)
* FX-Map: Editar gráfico FX-Map (Ctrl+E / Cmd+E)
* Parâmetros de nó: função Edit

![Localizador de nós: gráficos de percurso durante a pesquisa](node-finder.resources/node-finder-traversal.gif "Localizador de nós: gráficos de percurso durante a pesquisa"){zoomable="yes" align="center"}

### Consulta

![Campo de consulta do localizador de nós](node-finder.resources/node-finder-query-field.png "Campo de consulta do localizador de nós")

Os termos da pesquisa podem ser digitados neste campo e o botão de seta abre uma lista de sugestões de consulta que incluem algumas das variáveis disponíveis no contexto atual.

Saiba mais sobre as consultas que você pode executar na seção [Pesquisar consulta](#search-query) abaixo.

### Tipo de nó

![Tipo de nó](node-finder.resources/node-finder-node-types.png "Tipo de nó") Este botão permite filtrar resultados da pesquisa para reter apenas um tipo específico de nós.

Observe que todos os nós de instância são do *mesmo tipo* de nó - na verdade, do tipo &#39;instância&#39; - enquanto os nós atômicos são de seu próprio tipo.

+++ Tipos de gráfico

A lista é contextual para o tipo de gráfico atual.

<table>
<tr style="border: 0;">
<td width="40%" style="border: 0;" align="center">

![Tipos de nós (composição)](node-finder.resources/node-finder-types-compositing.png "Tipos de nós (composição)"){align="center"}

*Tipos de nó para composição de gráficos*

</td>
<td width="40%" style="border: 0;" align="center">

![Tipos de nós (função)](node-finder.resources/node-finder-types-function.png "Tipos de nós (função)"){align="center"}

*Tipos de nó para gráficos de função*

</td>
<td width="20%" style="border: 0;" align="center">
</td>
</tr>
</table>

+++

+++ Pesquisando por tipo de nó

![Localizador de nós: pesquisando por tipo de &#39;Níveis&#39; (composição)](node-finder.resources/node-finder-compositing-levels.png "Localizador de nós: pesquisando por tipo de &#39;Níveis&#39; (composição)"){zoomable="yes"}\
*Procurando o tipo de nó &#39;Níveis&#39; em um Substance gráfico*

![Localizador de nós: pesquisando por tipo &#39;Swizzle Float3&#39; (função)](node-finder.resources/node-finder-functions-swizzle.png "Localizador de nós: pesquisando por tipo &#39;Swizzle Float3&#39; (função)"){zoomable="yes"}\
*Procurando o tipo de nó &#39;Swizzle Float3&#39; em um gráfico de função Substance*

+++

### Opções de pesquisa

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

O botão <b>Opções de pesquisa ![](node-finder.resources/node-finder-search-options.png)</b> abre uma lista de configurações usadas para pesquisa que podem ser ativadas e desativadas.

Saiba mais sobre essas opções na seção Opções de pesquisa abaixo.

</td>
<td width="30%" style="border: 0;" valign="top">

![Opções de pesquisa do localizador de nós](node-finder.resources/node-finder-search-options-open.png "Opções de pesquisa do localizador de nós"){zoomable="yes"}

</td>
</tr>
</table>

## Consulta de pesquisa

Para localizar nós, uma consulta de texto é comparada com as propriedades do nó listadas abaixo.

>[!NOTE]
>
> Sua consulta deve ser digitada com as seguintes advertências em mente:
> 
> * A pesquisa não diferencia maiúsculas de minúsculas. Por exemplo, “meu rótulo de nó” e “Meu rótulo de nó” retornam os mesmos resultados.
> * Os espaços em branco antes e depois da consulta são ignorados.
> * Várias consultas não podem ser executadas ao mesmo tempo no mesmo gráfico. Por exemplo, &#39;níveis de desfoque&#39; não corresponderão aos nós &#39;Níveis&#39; e &#39;Desfoque&#39;. Da mesma forma, os operadores lógicos não são suportados.

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Identificadores do gráfico de instância

[Os nós de instância](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) podem ser encontrados usando o <b>identificador</b> dos gráficos aos quais fazem referência.

</td>
<td width="30%" style="border: 0;" valign="top">

![Localizador de nós: pesquisando por identificador de gráficos](node-finder.resources/node-finder-functions-identifier.png "Localizador de nós: pesquisando por identificador de gráficos"){zoomable="yes"}\
*Clique na imagem para ampliar*

</td>
</tr>
</table>

+++ Identificador no Explorer

Os gráficos são listados por seus identificadores no Explorer.

![Explorador: conteúdo do pacote](node-finder.resources/explorer-package-simple.png "Explorador: conteúdo do pacote"){zoomable="yes"}

+++

+++ Identificador na dica de ferramenta do nó da instância

A dica de ferramenta dos nós de instância inclui o identificador de seu gráfico referenciado.

![identificador de gráfico na dica de ferramenta do nó da instância](node-finder.resources/node-finder-compositing-identifier.png "identificador de gráfico na dica de ferramenta do nó da instância"){zoomable="yes"}

+++

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Parâmetros e variáveis expostos

O identificador de [parâmetros expostos](../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md), ou qualquer outra variável, pode ser pesquisado diretamente.

</td>
<td width="30%" style="border: 0;" valign="top">

![Localizador de nós: Variáveis de nós](node-finder.resources/node-finder-compositing-variable.png "Localizador de nós: Variáveis de nós"){zoomable="yes"}\
*Clique na imagem para ampliar*

</td>
</tr>
</table>

+++ Sugestões de consulta

O campo de consulta pode ser expandido para revelar uma lista de sugestões.

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

Isso inclui [variáveis internas](../../../function-graphs/variables/system-variables/system-variables.md) disponíveis para o tipo de gráfico atual, bem como os identificadores dos parâmetros expostos do gráfico.

</td>
<td width="30%" style="border: 0;" valign="top">

![Sugestões de consulta do localizador de nós](node-finder.resources/node-finder-available-query-suggestions.png "Sugestões de consulta do localizador de nós"){zoomable="yes" align="center"}\
*Clique na imagem para ampliar*

</td>
</tr>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

O identificador de parâmetros expostos também pode ser copiado ou editado diretamente nas [propriedades do gráfico de Substance](../../../compositing-graphs/graph-parameters/graph-parameters.md).

</td>
<td width="30%" style="border: 0;" valign="top">

![Localizador de nós: parâmetros expostos](node-finder.resources/node-finder-compositing-exposed-parameter.png "Localizador de nós: parâmetros expostos"){zoomable="yes"}\
*Clique na imagem para ampliar*

</td>
</tr>
</table>

+++

+++ Pesquisa de uma variável em um aviso/erro do Console

Quando um gráfico tiver erros ou avisos gerados por uma <b>variável</b> usada por um nó, vá para <b>Windows > Console</b> para exibir a mensagem completa de erro/aviso que incluirá a variável. Em seguida, você pode copiar e colar essa variável no campo de consulta Localizador de nós para localizar rapidamente o nó que está causando o problema.

As variáveis também podem ser copiadas diretamente dos dados XML no arquivo SBS usando qualquer editor de texto.

![Localizador de nós: pesquisando variável de aviso/erro de Console](node-finder.resources/node-finder-console-identifier.png "Localizador de nós: pesquisando variável de aviso/erro de Console"){zoomable="yes" align="center"}

+++

+++ Obter/Definir nós

Ao pesquisar uma variável em um gráfico - incluindo parâmetros expostos - a pesquisa realçará todos os nós em que um nó [Get](../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/get-nodes/get-nodes.md) ou [Set](../../../function-graphs/fxmaps/using-functions-in-fxmaps/using-the-set-sequence/using-the-set-sequence-nodes.md) usa essa variável em qualquer uma das funções de parâmetro do nó.

![Localizador de nós: pesquisando uma variável corresponde a Obter nós que a utilizam](node-finder.resources/node-finder-exposed-parameter-01.gif "Localizador de nós: pesquisando uma variável corresponde Obter nós que a utilizam"){zoomable="yes" align="center"}

+++

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### UID do nó

Cada nó em um gráfico tem um número de identificador exclusivo (UID) que pode ser usado para procurar esse nó.

</td>
<td width="30%" style="border: 0;" valign="top">

![Localizador de nós: pesquisar por UID](node-finder.resources/node-finder-compositing-uid-search.png "Localizador de nós: pesquisar por UID"){zoomable="yes"}\
*Clique na imagem para ampliar*

</td>
</tr>
</table>

+++ Copiando a UID de um nó

O UID de um nó pode ser copiado para a área de transferência a partir do menu contextual.

A ação copia a UID neste formato: `uid=1234567890`

![Localizador de nós: copiar ação de UID do nó](node-finder.resources/node-finder-compositing-uid-copy.png "Localizador de nós: copiar ação de UID do nó"){zoomable="yes"}

+++

+++ Pesquisando um UID de nó a partir de um aviso/erro de Console

Quando um gráfico apresentar erros ou avisos gerados por um nó, acesse Windows > Console para exibir a mensagem completa de erro/aviso que incluirá a <b>UID</b> do nó. Em seguida, você pode copiar e colar esse UID no campo de consulta Localizador de nós para localizar rapidamente o nó que está causando o problema.

Os UIDs de nós também podem ser copiados diretamente dos dados XML no arquivo SBS usando qualquer editor de texto.

![Localizador de nós: pesquisando a UID do nó no Console](node-finder.resources/node-finder-console-uid.png "Localizador de nós: pesquisando a UID do nó no Console"){zoomable="yes" align="center"}

+++

### Rótulo do Nó

Os nós também podem ser encontrados usando seus rótulos.

Pesquisar nós específicos é particularmente eficaz ao usar o rótulo exato com a pesquisa difusa desativada.

## Opções de pesquisa

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

O botão <b>Opções de pesquisa ![](node-finder.resources/node-finder-search-options.png)</b> permite alternar os modos <b>recursivo</b> e <b>difuso</b> para pesquisar nós.

Ambos podem ser ativados ao mesmo tempo.

</td>
<td width="33.33%" style="border: 0;" valign="top">

![Opções de pesquisa do localizador de nós](node-finder.resources/node-finder-search-options-open.png "Opções de pesquisa do localizador de nós"){zoomable="yes"}

</td>
</tr>
</table>

### Modo recursivo

Habilite esta opção para que as pesquisas atravessem [instâncias do gráfico](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) para incluir resultados de [subgrafos](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md).

Essa opção pode ser essencial ao Troubleshoot gráficos, caso você precise encontrar um nó por seu UID obtido de uma mensagem de aviso ou erro no Console.

![Localizador de nós: pesquisa recursiva](node-finder.resources/node-finder-recursion-01.png "Localizador de nós: pesquisa recursiva"){zoomable="yes" align="center"}

*A consulta à direita realça o nó de instância abaixo, pois seu gráfico referenciado à esquerda tem correspondências para essa consulta*

+++ Exemplo 1

![Localizador de nós: exemplo de pesquisa recursiva 1](node-finder.resources/node-finder-recursion-01.gif "Localizador de nós: exemplo de pesquisa recursiva 1"){zoomable="yes"}

Um nó de instância faz referência a um gráfico em que vários nós correspondem à consulta.

+++

+++ Exemplo 2

![Localizador de nós: exemplo de pesquisa recursiva 2](node-finder.resources/node-finder-recursion-02.gif "Localizador de nós: exemplo de pesquisa recursiva 2"){zoomable="yes" align="center"}

Ativar a opção &#39;Pesquisa recursiva&#39; realça o nó da instância que faz referência a um gráfico em que um nó de Processador de pixels usa uma variável correspondente à consulta.

+++

### Modo difuso

Se você não tiver certeza sobre a ortografia exata de uma consulta, esta opção habilita uma <b>tolerância</b> nos resultados.

Observe que o uso dessa opção provavelmente resultará em correspondências indesejadas.

![Localizador de nós: Modo difuso](node-finder.resources/node-finder-functions-fuzzy.png "Localizador de nós: Modo difuso"){zoomable="yes" align="center"}
