---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/gradient-map.html"
breadcrumb-title: ""
description: Use o nó Mapa de gradiente para mapear valores em tons de cinza para cores usando rampas de gradiente para colorir e aplicar efeitos.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Gradient map
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Mapa de gradiente
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '1160'
ht-degree: 2%
---

# Mapa de gradiente

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Nó atômico: mapa de gradiente](../atomic-nodes.resources/comp_gradient.png "Nó atômico: mapa de gradiente"){width="200px"}

<b>Entrada:</b> Nós Atômicos

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Remapeia os valores em tons de cinza em uma imagem usando um gradiente personalizado.

Este nó tem uma finalidade dupla: pode ser usado simplesmente como um <b> </b>nó de conversão de tons de cinza em cor ou, para colorir a entrada de tons de cinza, mapeá-la para uma rampa de cores personalizada.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="gradient-map.resources/gradient-map-tooltip.gif" alt="dica de ferramenta do mapa de degradê" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

O nó oferece um editor de degradê avançado e repleto de recursos para mapear várias cores com precisão: acesse a seção [Editor de degradê](#gradient-editor) nesta página para saber mais.



|  |  |
| --- | --- |
| <b>Modo de cores</b> *Booleano* | Define o modo de saída como Cor ou Tons de Cinza. |
| <b>Endereçamento de gradiente</b> *Booleano* | Define o gradiente para valores de repetição (lado a lado) ou de fixação que estejam fora do intervalo [0, 1]. |
| <b>Gradiente</b> *Matriz de chaves de gradiente* | O gradiente de gradiente personalizado usado para mapear os valores de tons de cinza de entrada.   Pode ser editado no local ou usando o [Editor de gradiente](#gradient-editor). |

## Editor de gradiente

Essa janela oferece controles para editar o gradiente de referência usado pelo nó de Mapa de gradiente para mapear valores em tons de cinza para cores.

Ele pode ser aberto a partir das <b>Propriedades</b> do nó do Mapa de gradiente das seguintes maneiras:

* Clique no LMB no botão <b>Editor de Degradê</b>;
* Clique duas vezes em LMB em um fixar na barra de gradientes. O fixar clicado será então selecionado automaticamente no Editor de Gradiente para que você possa editar seus valores diretamente.

![Editor de gradiente](gradient-map.resources/image2017-2-17-16-13-5.png "Editor de gradiente")

### Edição dos fixares de gradiente

As cores e suas posições ao longo do gradiente são controladas por fixares colocados ao longo da barra de gradientes.

Cada fixar define uma cor em sua posição ao longo do gradiente.

As partes do gradiente antes e depois do primeiro e do último fixares são definidas com as cores dessas fixares, respectivamente.

![Editor de gradiente - Exibição de gradiente](gradient-map.resources/image2017-2-17-17-27-46.png "Editor de gradiente - Exibição de gradiente")

Os seguintes controles estão disponíveis para editar fixares:

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Adicionar fixar</b>

Clique no LMB do gradiente ou logo abaixo para adicionar um fixar na posição em que você clicou na barra de gradientes.

O novo fixar será definido para a cor do gradiente nessa posição.

</td>
<td style="border: 0;" valign="top">

![Editor de Degradê - Adicionar fixar](gradient-map.resources/move-pin.gif "Editor de Degradê - Adicionar fixar")

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Mover fixar</b>

Segure o LMB e arraste os fixares selecionados ao longo da barra de gradientes para movê-los.

Você também pode definir a posição de um fixar com um valor numérico selecionando-o e usando o parâmetro <b>Posição</b>. A posição é um valor no intervalo [0;1] em que 0 é o início do gradiente e 1 é o seu fim.

![Editor de gradiente - parâmetro de posição de Fixar](gradient-map.resources/image2015-8-27-13-56-2.png "Editor de gradiente - parâmetro de posição de Fixar")

</td>
<td style="border: 0;" valign="top">

![Editor de Degradê - Mover fixar](gradient-map.resources/movepin2.gif "Editor de Degradê - Mover fixar")

</td>
</tr>
</table>

Quando vários fixares são selecionados, todos eles podem ser movidos *simultaneamente*. Quando um ou mais fixares atingem e terminam o gradiente à medida que são movidos, dois comportamentos estão disponíveis dependendo do botão do mouse usado para se mover:

* <b>LMB:</b> Fixares permanecem no final, o que significa que serão empilhados nesse local à medida que chegarem e suas posições relativas forem alteradas;
* <b>MMB:</b> Fixares fazem loop em torno da outra extremidade do gradiente, o que significa que suas posições relativas permanecem inalteradas.

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Excluir fixar</b>

Selecione os fixares e pressione Delete ou arraste os fixares para fora da barra de gradientes para excluí-los.

</td>
<td style="border: 0;" valign="top">

![Editor de Degradê - Excluir fixar](gradient-map.resources/removepin.gif "Editor de Degradê - Excluir fixar")

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Inverter posições</b>

Espelha as posições dos fixares selecionados no gradiente.

</td>
<td style="border: 0;" valign="top">

![Editor de gradiente: inverter posições](gradient-map.resources/invert.gif "Editor de gradiente: inverter posições")

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Limpar tudo</b>

Remove todos os fixares da barra de gradientes.

</td>
<td style="border: 0;" valign="top">

![Editor de gradiente - Limpar tudo](gradient-map.resources/remove.gif "Editor de gradiente - Limpar tudo")

</td>
</tr>
</table>

<b>Inverter cores</b>

Esse botão alterna as cores das fixares selecionadas para o negativo.

<b>Remover Saturação</b>

Esse botão remove a saturação das cores definidas nos fixares selecionados.

### Modos de interpolação

Após a configuração dos fixares, é possível controlar como as cores fazem a transição de um fixar para o outro usando os modos de interpolação disponíveis:

+++Linear
O modo de interpolação padrão: aplica uma interpolação linear simples entre cada fixar, para que o gradiente progrida uniformemente.

+++

+++Tangentes planas
Ao pensar na transição entre gradientes como curvas de Bézier em que fixares são pontos da curva, esse modo define esses pontos como tangentes horizontais.

Isso resulta em uma transição que evoca uma interpolação de passo suave.

Quando este modo é selecionado, o parâmetro <b>Ponto médio</b> é habilitado e permite que você desloque a posição horizontal do ponto médio vertical da curva entre os pontos. Isso efetivamente dá uma dica da escala entre as tangentes “out” e “in”.

+++

+++Suavização
Aplica suavização à curva de interpolação entre cada ponto.

Quando esse modo é selecionado, o parâmetro <b>Smoothness</b> é habilitado e permite ajustar a intensidade da suavização, onde o valor 0 é igual ao modo de interpolação <b>Linear</b>.

+++

+++Sem interpolação
A cor muda apenas no local do fixar e permanece constante até o próximo fixar na barra de gradientes.

Isso resulta em etapas rígidas entre as cores, e apenas as cores definidas pelos fixares estão presentes no gradiente.

+++

### seletor de cores

![Editor de gradiente - Seletor de cores](gradient-map.resources/image2017-2-17-18-21-29.png "Editor de gradiente - Seletor de cores")

O Seletor de cores permite definir uma cor de várias maneiras:

* <b>Barra de matiz e gradiente</b>

  <table>
  <tr style="border: 0;">
  <td style="border: 0;" valign="top">

  Ajuste as posições do cursor no gradiente e do entalhe na barra de matiz para definir uma cor.

  </td>
  <td style="border: 0;" valign="top">

  ![Seletor de cores - Área de gradiente e barra de matiz](gradient-map.resources/colorpalette.gif "Seletor de cores - Área de gradiente e barra de matiz")

  </td>
  </tr>
  </table>

* <b>Controles deslizantes de RGB, HSV e Alpha</b>

  <table>
  <tr style="border: 0;">
  <td style="border: 0;" valign="top">

  Os controles deslizantes RGB, HSV e Alpha permitem definir uma cor com precisão, ajustando os controles deslizantes ou definindo diretamente seus valores numéricos.

  Como alternativa, use um hexcode no campo de entrada dedicado abaixo dos controles deslizantes.

  </td>
  <td style="border: 0;" valign="top">

  ![Seletor de cores - controles deslizantes RGB, HSV e Alpha](gradient-map.resources/image2017-2-17-18-31-41.png "Seletor de cores - controles deslizantes RGB, HSV e Alpha")

  </td>
  </tr>
  </table>

* <b>Selecionar na tela</b>

  <table>
  <tr style="border: 0;">
  <td style="border: 0;" valign="top">

  Use o botão <b>Escolher</b> e clique em LMB em qualquer lugar da tela para obter uma amostra da cor nesse local.

  </td>
  <td style="border: 0;" valign="top">

  ![Seletor de Cores - Escolher na tela](gradient-map.resources/pick.gif "Seletor de Cores - Escolher na tela")

  </td>
  </tr>
  </table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

A cor selecionada será visualizada na metade superior da miniatura de cor.\
A metade inferior exibe a cor usada anteriormente. Clique duas vezes no LMB para reverter a cor ajustada para ele.

</td>
<td width="16.67%" style="border: 0;" valign="top">

![Seletor de cores - Reverter cor](gradient-map.resources/image2015-8-27-14-40-39.png "Seletor de cores - Reverter cor")

</td>
</tr>
</table>

Quando vários fixares são selecionados, os controles deslizantes de RGB, HSV e Alpha se transformam em controles deslizantes de delta (Δ), o que significa que eles são usados para compensar o valor de cada fixar pela mesma quantidade.

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Além disso, os seguintes recursos estão disponíveis abaixo da miniatura de cor como botões:

<b>Inverter:</b> alterna a cor para o negativo;

<b>Para cinza:</b> reduz a saturação da cor;

<b>Copiar </b>*:* copia a cor atualmente selecionada para a área de transferência;

<b>Colar:</b> alterne para a cor atual na área de transferência;

<b>sRGB</b>: use o espaço de cores sRGB para exibir cores. Quando desativada, o espaço de cor linear é usado;

<b>Precisão decimal:</b> exibe os valores de RGB, HSV e Alpha no controle deslizante de ponto flutuante.

</td>
<td width="25.00%" style="border: 0;" valign="top">

![Seletor de Cores - Botões](gradient-map.resources/invert2.gif "Seletor de Cores - Botões")

</td>
</tr>
</table>

### Conta-gotas de gradiente

O Conta-gotas de gradiente é um dos recursos mais úteis que esse nó oferece, pois você pode criar gradientes complexos apenas desenhando uma linha em uma imagem de referência.

![Editor de Degradê - Seletor de Degradê](gradient-map.resources/pickgradient.gif "Editor de Degradê - Seletor de Degradê")

O controle deslizante <b>Precisão</b> ajudará você a ajustar o gradiente recém-criado aumentando ou diminuindo o número de teclas: quanto mais baixos forem os valores, mais preciso será o gradiente que corresponderá aos valores escolhidos.

## Conectores de entrada

|  |  |
| --- | --- |
| <b>Entrada</b> *Tons de cinza* PRIMÁRIO | A imagem em tons de cinza a ser processada. |


## Exemplos

*Em breve.*
