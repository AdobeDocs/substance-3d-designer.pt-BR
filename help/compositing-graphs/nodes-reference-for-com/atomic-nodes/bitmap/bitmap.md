---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/bitmap.html"
breadcrumb-title: ""
description: Use o nó Bitmap para importar e usar imagens bitmap como texturas em gráficos de composição de Substance.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Bitmap
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Bitmap
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '656'
ht-degree: 0%
---

# Bitmap

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Nó atômico: Bitmap](../atomic-nodes.resources/comp_bitmap.png "Nó atômico: Bitmap"){width="200px"}

<b>Entrada:</b> Nós Atômicos

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Carrega um [recurso de bitmap](../../../../resources/bitmap-resource/bitmap-resource.md) no gráfico.

Este nó é usado para importar um [bitmap](../../../../learning-tutorials/essentials/glossary/glossary.md#b) para o seu gráfico ou para criar um novo bitmap a ser usado com as [ferramentas de pintura de bitmap](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md).

Existem algumas maneiras de criar este nó, e todas elas exigem que você entenda[a diferença entre os recursos de vinculação e importação.](../../../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="bitmap.resources/bitmap-tooltip.gif" alt="dica de ferramenta de bitmap" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Você pode criar o nó do zero ou soltando um [bitmap](../../../../learning-tutorials/essentials/glossary/glossary.md#b) em um formato compatível na exibição Gráfico.

>[!TIP]
>
> Os bitmaps de 8 bits gerados ou importados podem ser pintados usando as [ferramentas de pintura de bitmaps](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md) no encaixe do [Visualização 2D](../../../../interface/2d-view/2d-view.md).

>[!IMPORTANT]
>
> Este nó é dependente de um recurso externo, portanto, há alguns pontos a serem considerados ao trabalhar com eles:
> 
> * Os nós de bitmap podem retornar colorido ou em tons de cinza, mas o padrão é colorido mesmo que o recurso seja um bitmap em tons de cinza. Isso pode afetar o desempenho e a complexidade do gráfico, portanto, sempre mude para o [modo de cores](#parameters) &#39;Tons de cinza&#39; se necessário.
> * A exclusão de um nó de bitmap não exclui o [recurso de bitmap](../../../../resources/bitmap-resource/bitmap-resource.md) no [pacote](../../../../learning-tutorials/essentials/glossary/glossary.md#p). Isso precisa ser feito manualmente no [Explorer](../../../../interface/the-explorer-window/the-explorer-window.md).
> * Por outro lado, tenha cuidado ao excluir um [recurso de Bitmap](../../../../resources/bitmap-resource/bitmap-resource.md) no Explorer: ele ainda funcionará no gráfico dessa sessão, pois é mantido em cache, mas será marcado como ausente na próxima vez que você carregar o [pacote](../../../../learning-tutorials/essentials/glossary/glossary.md#p).
> * Quando um gráfico de Substance é [cozido](../../../../learning-tutorials/essentials/glossary/glossary.md#c), a resolução do bitmap será fixada em sua resolução dentro do gráfico e não com base em seu tamanho original. É recomendável verificar se o [parâmetro base](../../../../learning-tutorials/essentials/glossary/glossary.md#b) &#39;Tamanho de saída&#39; de um nó de Bitmap usa o [método de herança](../../../../learning-tutorials/essentials/glossary/glossary.md#i) &#39;Absoluto&#39;, e se o nó é seguido por um nó [Transformar 2D](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/transformation-2d/transformation-2d.md) definido como &#39;Em relação ao pai&#39; (ou seja, a resolução do gráfico de host).


## Parâmetros

|  |  |
| --- | --- |
| <b>Modo de cores</b><br>Booleano | Determina o tipo de saída do nó, para retornar em cor ou em escala de cinza. |
| <b>Caminho de recurso PKG</b><br>Cadeia de caracteres | Caminho para o [recurso de bitmap](../../../../resources/bitmap-resource/bitmap-resource.md) que está sendo referenciado pelo nó.   É recomendável não digitar manualmente, mas copiar um recurso do explorador e colá-lo no campo de texto de parâmetro ou arrastar e soltar um recurso de bitmap diretamente do [Explorador](../../../../interface/the-explorer-window/the-explorer-window.md) no nó Bitmap do gráfico. |
| <b>Modo de redimensionamento</b><br>Inteiro | Controla como o bitmap é dimensionado dentro da tela de saída:<ul><li><b>Esticar:</b> estica o bitmap para preencher completamente a tela.</li><li><b>Manter a taxa de proporção:</b> dimensione a imagem para se ajustar à tela, preservando a taxa de proporção original.</li><li><b>Sem redimensionamento:</b> não dimensione o bitmap. Isso corta o bitmap se for maior que a tela.</li></ul> |
| <b>Método de redimensionamento</b><br>Inteiro | O método de filtragem do bitmap quando redimensionado:<ul><li><b>Suavizar:</b> aplica uma filtragem bilinear para interpolar pixels com seus vizinhos, para obter uma aparência mais suave e desfocada.</li><li><b>Mais próximo:</b> aplica o valor do pixel mais próximo como ele está, resultando em uma aparência mais nítida, mas com alias.</li></ul> |
| <b>Alinhamento</b><br>Inteiro | O método de posicionamento do bitmap na tela de saída quando ele não o preenche:<ul><li><b>Centralizado:</b> alinhe o bitmap no centro da tela de saída</li><li><b>Superior esquerdo:</b> alinhe o bitmap no canto superior esquerdo da tela de saída</li></ul><i>Observação:</i> este parâmetro é ignorado quando o <b>Modo de redimensionamento</b> está definido como <code>Ampliar</code>. |
| <b>Cor de preenchimento</b><br>Precisão decimal 4 | A cor usada para preencher espaço vazio quando o bitmap não cobre toda a saída.<br><br><i>Observação:</i> este parâmetro é ignorado quando o <b>modo de Redimensionamento</b> está definido como <code>Esticar</code>. |


## Recursos adicionais

### Ferramentas de pintura de bitmap

Os bitmaps podem ser editados no Designer. Saiba mais sobre as ferramentas de edição em [esta seção](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md).

### Contexto UDIM

Ao trabalhar em um gráfico de Substance em um contexto UDIM, os nós Bitmap que fazem referência a recursos de bitmap configurados como modelos UDIM selecionarão automaticamente a imagem correta para o bloco UDIM atual.


## Exemplos

<table style="table-layout:fixed">
    <tr style="border: 0;">
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-stretch.png" class="modal-image" alt="Modo de redimensionamento: Esticar" />
            <i>Modo de redimensionamento: Ampliar</i>
        </td>
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-keep-aspect-ratio.png" class="modal-image" alt="Modo de redimensionamento: manter a taxa de proporção" />
            <i>Modo de redimensionamento: manter proporção</i>
        </td>
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-no-resize.png" class="modal-image" alt="Modo de redimensionamento: sem redimensionamento" />
            <i>Modo de redimensionamento: nenhum redimensionamento</i>
        </td>
    </tr>
</table>
