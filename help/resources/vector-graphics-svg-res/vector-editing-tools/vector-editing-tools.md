---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/resources/vector-graphics-svg-resource/vector-editing-tools.html"
breadcrumb-title: ""
description: Use ferramentas de edição vetorial para criar e modificar gráficos de SVG no Substance 3D Designer para texturas processuais.
helpx_creative_field: ""
helpx_description: Designer > Resources > Vector graphics (SVG) resource > Vector editing tools
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Ferramentas de edição de vetor
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '1866'
ht-degree: 1%
---

# Ferramentas de edição de vetor

Esta página descreve as ferramentas de edição disponíveis no painel [Visualização 2D](https://docs.substance3d.com/display/SDDOC/2D+view) para gráficos vetoriais compatíveis.


## Visão geral

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

O painel [Visualização 2D](https://docs.substance3d.com/display/SDDOC/2D+view) oferece ferramentas básicas de edição vetorial que permitem criar ou editar gráficos vetoriais *manualmente* diretamente no [Substance 3D Designer](https://www.adobe.com/br/products/substance3d-designer.html). Essas ferramentas são particularmente úteis, por exemplo, para criar rapidamente *máscaras* ou *padrões*.

As ferramentas são compatíveis com a entrada da caneta. Para aproveitar as vantagens das exibições com caneta, você pode [desencaixar](https://docs.substance3d.com/display/SDDOC/Customizing+your+workspace) o painel [Visualização 2D](https://docs.substance3d.com/display/SDDOC/2D+view) e, em seguida, colocá-lo e redimensioná-lo em qualquer configuração que seja mais confortável para pintura.

As edições podem ser *desfeitas individualmente*, e todos os outros recursos do painel Visualização 2D ainda estão *disponíveis* enquanto você edita a imagem vetorial, como o painel [Histograma](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Histogram), a [exibição lado a lado](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Viewport) e a [imagem de fundo](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Backgroundimage).

</td>
<td style="border: 0;" valign="top">

![](vector-editing-tools.resources/2dview-vectorediting-main.png){zoomable="yes"}

</td>
</tr>
</table>

>[!IMPORTANT]
>
> Você só pode editar [recursos de gráficos vetoriais](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md) que são [novos ou importados](https://docs.substance3d.com/display/SDDOC/Importing%2C+Linking+and+New+Resources).

>[!TIP]
>
> Os usuários com acesso ao **Adobe Illustrator** podem criar gráficos vetoriais no Illustrator e, em seguida, importar os arquivos do Illustrator (`.ai`) para o Designer para usar as pranchetas do arquivo diretamente em gráficos como bitmaps rasterizados.
>
> Saiba mais na página dedicada: [Importando arquivos do Illustrator](../../ai-artboard-resource/ai-artboard-resource.md)


## Ativação das ferramentas de edição de vetores

As ferramentas de edição de vetores serão habilitadas automaticamente no painel [Visualização 2D](https://docs.substance3d.com/display/SDDOC/2D+view) quando os seguintes critérios relativos a uma imagem de gráficos vetoriais forem atendidos:

* A imagem de gráficos vetoriais é um recurso [novo ou importado](https://docs.substance3d.com/display/SDDOC/Importing%2C+Linking+and+New+Resources)
* O bitmap é exibido no painel [Visualização 2D](https://docs.substance3d.com/display/SDDOC/2D+view)

*Novas* imagens de gráficos vetoriais podem ser criadas das seguintes maneiras:

* No painel [Explorador](https://docs.substance3d.com/display/SDDOC/The+Explorer+Window), clique no RMB em um *pacote SBS* ou em uma *pasta* dentro de um pacote para abrir o menu contextual, abra o submenu **Novo** e selecione a opção **SVG**
* Em um [gráfico](https://docs.substance3d.com/display/SDDOC/The+Graph+view), crie um [nó de SVG](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md) e selecione a opção **Do novo recurso...** no menu contextual

A janela **Novos dados vetoriais** será aberta, permitindo que você defina o *nome* e a *resolução* do novo recurso de gráficos vetoriais.

>[!TIP]
>
> Para obter o melhor desempenho com as ferramentas de edição de vetores, recomendamos o uso de imagens de gráficos vetoriais com resoluções que são *potências de dois*, por exemplo, 128, 256, 512, 1024, ...

### Exportação de gráficos vetoriais de outro software

O *somente* do Designer oferece suporte para gráficos vetoriais usando o formato de arquivo **SVG**.

Para obter a melhor compatibilidade e confiabilidade no Designer e em suas ferramentas de edição, verifique se todos os objetos são convertidos em *contornos* e desagrupados em *objetos separados* usando *cores simples*, de modo que *nenhum dos seguintes itens permaneça*:

* **Texto**
* **Gradientes**
* **Padrões** (para preenchimentos e contornos de traçado)
* **Estilos**

Os usuários do **Adobe Illustrator** podem consultar a imagem anexada para obter as *configurações de exportação recomendadas para o SVG.*

+++ Opções de exportação para Adobe Illustrator

![Opções de exportação do Illustrator para o SVG](vector-editing-tools.resources/demo-svg.png "Opções de exportação do Illustrator para o SVG"){width="80%" align="center" zoomable="true"}

+++

>[!NOTE]
>
> Para saber mais sobre limitações de SVG, exportando de outros softwares e propriedades de SVG no Designer, consulte a seção [Recurso de gráficos vetoriais (SVG)](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md).


## Ferramentas

As ferramentas e opções de pintura estão organizadas em *barras de ferramentas* no painel [Visualização 2D](https://docs.substance3d.com/display/SDDOC/2D+view). Essas barras de ferramentas podem ser realocadas para *qualquer lado* do painel ou como uma *barra de ferramentas flutuante*, clicando e segurando **LMB** na *alça* - exibido como uma linha tripla - e depois soltando **LMB** no local desejado.

Duas barras de ferramentas são exibidas quando as ferramentas de edição de vetor estão ativadas:

* **Seleção de ferramenta** **barra de ferramentas**: permite *selecionar uma ferramenta*, bem como as *cores de preenchimento/contorno*, e é colocada no lado *esquerdo* do painel do Visualização 2D por padrão
* **Barra de ferramentas de opções**: permite definir as *opções* da *ferramenta atualmente selecionada* e está posicionada no lado *superior* do painel Visualização 2D por padrão

Os atalhos de teclado permitem acessar as ferramentas rapidamente e são marcados abaixo entre parênteses após o nome da ferramenta/função:

+++ Seleção de cor

![](vector-editing-tools.resources/2dview-paintingtools-icon-colors-primary.png)![](vector-editing-tools.resources/2dview-paintingtools-icon-colors-secondary.png) A **seleção de cores** *miniaturas* permite definir uma cor de *preenchimento* e de *contorno* para formas vetoriais. Você pode abrir o **Editor de cores** para cada uma dessas cores das seguintes maneiras:

* **Cor de preenchimento:** clique na miniatura de cores de *preenchimento* (parte superior) ou clique duas vezes em LMB na tela

* **Cor do contorno:** clique na miniatura de *cores do contorno* (inferior) ou *mantenha a tecla Ctrl* pressionada e clique duas vezes no LMB na tela

As cores definidas serão então aplicadas às *formas atualmente selecionadas*.

Se a cor atual do *contorno* for *preta* - isto é, luminância 0 ou RGB (0, 0, 0) - ela *não* será aplicada às formas selecionadas até que você *clique na miniatura da cor do contorno*.

+++

+++ Transformação

![Ferramenta de transformação](vector-editing-tools.resources/2dview-vectorediting-transformation.png "Ferramenta de transformação"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-transformation.png) A ferramenta **Transformação** (V) pode selecionar formas, que são incluídas em um gizmo de transformação.\
Este gizmo permite executar as seguintes ações:

| Ação | Descrição |
| :-- | :-- |
| **Mover** | Clique e mantenha pressionado o LMB *dentro* do gizmo. |
| **Escala** | Clique e mantenha pressionado o LMB em qualquer uma das *alças quadradas* ao longo do cursor para *dimensionar* o objeto horizontalmente, verticalmente ou ambos. Por padrão, o dimensionamento é feito relativamente à alça no lado *oposto* do gizmo. Você pode manter a tecla Alt pressionada para executar o dimensionamento relativamente ao *centro* do cursor e manter a tecla Shift pressionada para *bloquear* a *proporção* de largura/height do cursor. |
| **Girar** | Clique e mantenha pressionado o LMB próximo a qualquer uma das *alças quadradas* ao longo do cursor, *fora* do cursor. |

+++

+++ Nó

![Ferramenta Nó](vector-editing-tools.resources/2dview-vectorediting-node.png "Ferramenta Nó"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-node.png) A ferramenta **Nó** (A) permite selecionar vértices individuais (isto é, nós) da forma selecionada e editar sua posição e alças, bem como adicionar e remover vértices. Depois que uma forma é selecionada, as seguintes ações podem ser executadas:

| Ação | Descrição |
| :-- | :-- |
| **Adicionar vértice** | Ctrl+LMB no contorno da forma |
| **Remover vértice** | Ctrl+LMB no vértice |
| **Mover vértice** | Manter LMB no vértice |
| **Mover alças de vértice** | Segure o LMB na alça |
| **Mover a alça do vértice de forma independente** | Segure Alt+LMB na alça. Observe que os identificadores serão *desvinculados* após esse ponto até que sejam *redefinidos* |
| **Redefinir alças** | Clique em Alt+LMB no vértice. As alças serão redefinidas para a *posição do vértice* |
| **Mover alças de vértice de redefinição** | Mantenha Alt+LMB pressionado no vértice. Os identificadores *vinculados* serão exibidos |

+++

+++ Forma

![Ferramenta Forma](vector-editing-tools.resources/2dview-vectorediting-main.png "ferramenta Forma"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icons-shape.png) A ferramenta **Formas** (M) oferece um conjunto de formas primitivas, usando a cor de *preenchimento* atual, que pode ser criada e editada:

* Retângulo
* Elipse
* Retângulo arredondado: os ângulos arredondados têm um raio bloqueado.
* Polígono: cria um octógono.

Para desenhar uma primitiva, Mantenha o LMB em qualquer lugar na tela em qualquer um de seus *cantos*. Pressione Alt+LMB para desenhar a forma a partir do seu *centro*.

+++

+++ Caneta

![Ferramenta Caneta](vector-editing-tools.resources/2dview-vectorediting-pen.png "Ferramenta Caneta"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-pen.png) A ferramenta **Caneta** (P) permite desenhar uma nova forma personalizada, usando a cor de *preenchimento* atual. Há dois modos disponíveis: **Caminho** e **&#x200B;**.

**CAMINHO**

A forma é desenhada um vértice por vez. Os seguintes controles estão disponíveis:

| Ação | Descrição |
| :-- | :-- |
| **Adicionar vértice de entrada direta/saída direta** | Clique em LMB |
| **Adicionar vértice de entrada/saída de curva** (tangentes alinhadas) | Mantenha o LMB pressionado e arraste |
| **Adicionar vértice de entrada/saída de curva** (tangentes não alinhadas) | Segure LMB e arraste e, em seguida, segure Alt+LMB |
| **Adicionar vértice de entrada/saída reta** | Igual ao vértice curvar para dentro/curvar para fora (tangentes não alinhadas), mas a linha para fora precisa ser colocada *em cima do novo vértice* |
| **Adicionar vértice de entrada direta/saída de curva** | Pressione Alt+LMB e arraste |
| **Fechar forma no próximo vértice** | Pressione Ctrl |
| **Fechar forma no vértice atual** | Pressione Enter ou clique no LMB no *primeiro vértice* da forma atual |

**&#x200B;**

Permite desenhar formas diretamente arrastando a caneta pela tela enquanto segura o LMB.

Os vértices são *colocados automaticamente* ao longo do traçado para que o caminho resultante corresponda ao traçado o mais próximo possível. A forma é *fechada automaticamente* quando o traçado termina, conectando o primeiro vértice ao último no traçado.

+++

+++ Extrusão

![Ferramenta Extrusão](vector-editing-tools.resources/2dview-vectorediting-extrude.png "Ferramenta Extrusão"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude.png) A ferramenta **Extrusão** (E) *adiciona* uma forma de um *diâmetro de conjunto*, desenhado ao longo de um caminho usando o *modo de desenho* selecionado, e aplica o resultado na tela seguindo o *modo de mesclagem* definido na barra de ferramentas de opções.

Os seguintes modos de desenho estão disponíveis:

| Modo Desenho | Descrição |
| :-- | :-- |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-freeformpng.png) **Forma Livre** | Desenha a forma *diretamente, arrastando* a caneta pela tela enquanto mantém o LMB pressionado.<br>A forma é adicionada quando o traçado termina. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-polygonal.png) **Poligonal** | Desenha a forma *uma face por vez* clicando em LMB para adicionar um ângulo.<br>A forma é adicionada quando a tecla Enter é pressionada.<br><br>A forma desenhada pode ser controlada usando estes parâmetros:<ul><li><b>Tamanho</b>: controla o diâmetro da forma radial desenhada no local do cursor.</li><li><b>Smoothness</b>: controla a quantidade pela qual a forma desenhada deve ser *suavizada e simplificada* quando adicionada ao final do traçado.</li></ul> |

Quando o desenho é concluído, a forma é adicionada e mesclada com a forma atualmente selecionada usando um destes *modos de mesclagem* disponíveis:

| Modo de mesclagem | Descrição |
| :-- | :-- |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-nomerge.png) **Sem mesclagem** | A forma é desenhada *na parte superior* da forma selecionada como um *objeto separado*. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-union.png) **União** | A forma é *adicionada* à forma selecionada. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-subtract.png) **Subtração** | A forma está *recortada* da forma selecionada. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-intersection.png) **Interseção** | Somente as partes *sobrepostas* da nova forma e da forma selecionada permanecem. |

+++


## Operações de forma

![Operações de forma](vector-editing-tools.resources/2dview-vectorediting-shape-operations.png "Operações de forma"){zoomable="yes"}

Além das ferramentas listadas acima, várias operações podem ser executadas em *formas selecionadas* usando o menu contextual disponível ao clicar em RMB. Essas operações quase todas têm um atalho de teclado (entre parênteses abaixo) organizado nas seguintes categorias:

+++ Adição e remoção de formas

| Ação | Atalho | Descrição |
| :-- | :-- | :-- |
| **Copiar seleção** | Ctrl + C | Copiar as formas selecionadas para a área de transferência |
| **Recortar seleção** | Ctrl + X | Copiar as formas selecionadas para a área de transferência e *remover* as formas |
| **Colar** | Ctrl + V | Criar a forma copiada atualmente na área de transferência, no *local do cursor* |
| **Colar no local** | Ctrl + Shift + V | Criar a forma copiada atualmente na área de transferência, no *local da forma copiada* |
| **Excluir seleção** | Excluir | Remover as formas selecionadas |

+++

+++ Organização de formas

As formas são organizadas em uma *pilha*, que define a *ordem* das formas na tela, ou seja, que está sobre a qual. Novas formas são criadas *na parte superior* da tela por padrão, e os seguintes controles permitem alterar essa organização:

| Ação | Atalho | Descrição |
| :-- | :-- | :-- |
| **Trazer para frente** | Início | *Eleva* as formas selecionadas para o *topo* da pilha de formas |
| **Avançar** | Page up | *Aumenta* as formas selecionadas em *um nível* na pilha de formas |
| **Recuar** | Page down | *Reduz* as formas selecionadas em *um nível* na pilha de formas |
| **Enviar para o plano de fundo** | Fim | *Abaixa* as formas selecionadas para a *parte inferior* da pilha de formas |

+++

+++ Enviar para nova imagem do SVG

Você pode usar formas na imagem atual para criar um *novo [recurso de SVG](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)* no [pacote](../../../before-you-start/overview/overview.md) atual. A este respeito, estão disponíveis as seguintes ações:

| Ação | Descrição |
| :-- | :-- |
| **Copiar seleção para o novo SVG** | Cria um novo recurso de SVG e copia as formas selecionadas *no local* nesta nova imagem. |
| **Recortar seleção para novo SVG** | Cria um novo recurso SVG, copia as formas selecionadas *no local* nesta nova imagem e *remove* delas da *imagem atual*. |

+++
