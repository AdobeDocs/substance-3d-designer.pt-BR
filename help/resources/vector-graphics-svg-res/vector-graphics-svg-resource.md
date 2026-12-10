---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/resources/vector-graphics-svg-resource.html"
breadcrumb-title: ""
description: Importe e use gráficos vetoriais de SVG como recursos no Substance 3D Designer para a criação de materiais processuais.
helpx_creative_field: ""
helpx_description: Designer > Resources > Vector graphics (SVG) resource
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Recurso de gráficos vetoriais (SVG)
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '792'
ht-degree: 1%
---

# Recurso de gráficos vetoriais (SVG)

O Substance 3D Designer oferece suporte a um conjunto limitado de tipos e recursos de gráficos vetoriais, por meio do formato SVG (Scalable Vetor Graphics). Os arquivos de SVG podem ser trazidos como recursos externos ou criados diretamente no Designer.

Quando importados ou criados, os dados são serializados diretamente nos dados do pacote, portanto, nenhum arquivo externo é necessário. Eles podem ser editados no Visualização 2D usando as [ferramentas de edição de vetor](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md).

Gráficos vetoriais podem ser usados em gráficos de Substance por meio do [nó de SVG](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md) que [rasteriza](../../learning-tutorials/essentials/glossary/glossary.md#r) em pixels.

>[!TIP]
>
> **Arquivos do Adobe Illustrator** (`.ai`) podem ser importados para o Designer. Consulte os [recursos de bitmap de arquivos do Illustrator](#bitmap-resources-from-illustrator-files) abaixo.


## Atributos

Os recursos de SVG em um pacote têm vários atributos que você pode personalizar. A maioria dos atributos não tem uma finalidade principal e é usada para filtros de biblioteca, mas uma minoria afeta a qualidade da renderização.

| Nome do atributo | Finalidade |
| :-- | :-- |
| **Identificador** | Usado para fazer referência ao recurso SVG em um pacote, deve ser exclusivo. |
| **Caminho do arquivo** | O caminho no disco do arquivo de SVG referenciado pelo recurso. |
| **Descrição** | A descrição exibida nas dicas de ferramentas do [Explorer](../../interface/the-explorer-window/the-explorer-window.md) e da [Biblioteca](../../interface/the-library/the-library.md) para este recurso. |
| **Categoria** | Usado para [classificar e organizar o recurso](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) na [Biblioteca](../../interface/the-library/the-library.md). |
| **Rótulo** | Usado para [classificar e organizar o recurso](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) na [Biblioteca](../../interface/the-library/the-library.md). |
| **Autor** | Usado para [classificar e organizar o recurso](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) na [Biblioteca](../../interface/the-library/the-library.md). |
| **URL do autor** | Usado para [classificar e organizar o recurso](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) na [Biblioteca](../../interface/the-library/the-library.md). |
| **Marcas** | Usado para [classificar e organizar o recurso](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) na [Biblioteca](../../interface/the-library/the-library.md). |
| **Dados do usuário** | Dados extras opcionais, não usados em gráficos vetoriais. |
| **Mostrar na Biblioteca** | Determina se o recurso SVG deve estar oculto em [modo de exibição Biblioteca.](../../interface/the-library/the-library.md) |
| **Qualidade dos gráficos vetoriais** | Afeta a qualidade da renderização. O intervalo não é linear e a melhor qualidade é obtida em 0,5. |


## criação de SVG

Como o Designer oferece suporte apenas a um conjunto limitado de funcionalidades, você precisa ter cuidado com os recursos visuais que estão sendo usados.

Em geral, o seguinte é verdadeiro:

* Apenas formas e caminhos primitivos simples podem desenhar corretamente
* Traçados são compatíveis, mas resultam apenas em um traçado com largura de 1 pixel e o estilo do traçado é ignorado
* Os estilos de linha tracejada serão definitivamente quebrados
* O texto precisa ser convertido em caminhos/contorno para ser renderizado
* Os seguintes recursos não são compatíveis:
  * [Caminhos compostos](https://helpx.adobe.com/ie/illustrator/desktop/manage-objects/reshape-transform-objects/create-compound-paths.html)
  * Recursos avançados, como degradês
  * Elementos de estilo para propriedades CSS


## Opções de exportação recomendadas

As opções de exportação são um pouco diferentes para cada aplicativo:

<table style="border: 0">
<tr style="border: 0">
<td width="70%" style="border: 0" valign="top">

### Adobe Illustrator

O [Adobe Illustrator](https://www.adobe.com/br/products/illustrator.html) permite ter mais controle sobre as exportações de SVG se você prestar atenção às opções a seguir.

* **Salvar como**, *não* &#39;Exportar como&#39;!
* **Traços** não são bem suportados; use `Object > Path > Outline Stroke` para exibi-los de forma confiável.
* O **Perfil de SVG** não importa muito, embora o perfil `Tiny` seja (em sua maioria) padrão para configurações que estão definitivamente corretas
* **Fontes**: converter em estrutura
* **Propriedades de CSS:** Qualquer opção *diferente de* &#39;Elementos de estilo&#39;
* **Preservar Recursos De Edição Do Illustrator**: Desmarcado
* **Responsivo**: Desmarcado

A imagem à direita demonstra as opções de exportação recomendadas.

>[!IMPORTANT]
>
> As pranchetas podem afetar o resultado do arquivo de SVG gerado. Alguns modelos de arquivo do Illustrator apresentam várias pranchetas.\
> Tente ter apenas uma prancheta cortada corretamente e tenha-a selecionado na janela da prancheta ao salvar como SVG.

</td>
<td width="30%" style="border: 0" valign="top">

![Opções de exportação para o Illustrator SVG](vector-graphics-svg-resource.resources/svg-export-options-ai.jpg "Opções de exportação para o Illustrator SVG"){zoomable="yes" align="center"}
*Clique para ampliar*

</td>
</tr>
</table>

### Inkscape

O Inkscape salva nativamente como SVG, mas com menos controle sobre o formato do arquivo. Os arquivos do Inkscape funcionarão de forma nativa na aplicação, mas com algumas limitações:

* Os traçados mostram apenas 1px de largura no Substance 3D Designer. Use **Caminho > Traçado para caminho** para que funcionem,
* O texto não funcionará, use **Caminho > Objeto para o caminho** para fazer o texto funcionar.

### Adobe Photoshop

O Photoshop tem um exportador de SVG (`File > Export > Export as..`) muito limitado que atualmente não pode produzir resultados corretos para o Substance 3D Designer. É possível obter as informações de forma e caminho, mas o Estilo sempre é salvo como Elementos, o que é incompatível.

Ele pode ser usado para máscaras de forma simples em preto e branco, em que a solução é extrair o Alpha do SVG usando a [Divisão de Alpha](../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/alpha-split/alpha-split.md).

Como alternativa, um SVG exportado para Photoshop pode ser [Importado](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md), o que permite que você [edite as informações de estilo de forma nativa dentro do aplicativo.](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md)

>[!TIP]
>
> Os **arquivos do Photoshop** (`.psd`) podem ser importados no Designer e as camadas neles contidas são extraídas e convertidas em [recursos de bitmap](../bitmap-resource/bitmap-resource.md).\
> Todos os gráficos vetoriais presentes nas camadas são rasterizados.
>
> Saiba mais na página dedicada: [Importando arquivos do Photoshop](../psd-resource/psd-resource.md).



## Recursos de bitmap de arquivos do Illustrator

<table style="border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![ai-filetype-icon.png](vector-graphics-svg-resource.resources/ai-filetype-icon.png){width="64"}

</td>
<td width="70%" style="border: 0;" valign="top">

Arquivos do Adobe Illustrator (`.ai`) podem ser importados para o Designer. As pranchetas incluídas nesses arquivos são extraídas, rasterizadas e convertidas em recursos de bitmap.

Esse método envolve a rasterização das pranchetas com todos os recursos visuais intactos (gradientes, traçados, padrões, efeitos, ...) às custas de descartar as informações vetoriais.

Saiba mais na página dedicada: [Importando arquivos do Illustrator](../ai-artboard-resource/ai-artboard-resource.md)

</td>
</tr>
</table>
