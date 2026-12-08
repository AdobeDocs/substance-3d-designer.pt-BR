---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/resources/bitmap-resource.html"
breadcrumb-title: ""
description: Saiba como importar, criar e usar recursos de bitmap no Substance 3D Designer para a criação de materiais com base em textura.
helpx_creative_field: ""
helpx_description: Designer > Resources > Bitmap resource
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Recurso de bitmap
user-guide-description: ""
user-guide-title: ""
source-git-commit: 321f200d947104d22d1df19522750b4cb060bbf0
workflow-type: tm+mt
source-wordcount: '545'
ht-degree: 1%
---

# Recurso de bitmap

Um recurso de bitmap é um recurso em um [pacote](../../learning-tutorials/essentials/glossary/glossary.md#p).

Pode ser usado em gráficos de Substance através do [nó de bitmap](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md), alimentado como uma entrada nos [baker](../../bakers/bakers.md), diretamente aplicado como uma textura no [Visualização 3D](../../interface/3d-view/3d-view.md), ...


## Armazenamento

Os bitmaps são geralmente o maior recurso com o qual o Designer lida. É bom que você entenda como o Designer lida com esses arquivos com seus dois tipos principais de arquivo.

### Em arquivos do Substance 3D (SBS)

A forma como os bitmaps são armazenados no SBS depende se você [vinculá-los ou importá-los](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md). Confirme se você está familiarizado com o conceito primeiro.\
Os bitmaps criados ou importados podem ser editados usando as [ferramentas de pintura de bitmaps](../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md).

Diferentemente dos recursos de SVG (gráficos vetoriais), os bitmaps são sempre armazenados externamente:
* Os bitmaps **vinculados** são referenciados no local em seu local atual no disco, e o Designer mantém uma referência a esse local nos dados do pacote.
* Os bitmaps **criados ou importados** em novos pacotes são mantidos em um local temporário até que o arquivo do pacote seja salvo no disco. Depois de salvos em disco, os bitmaps são armazenados em uma pasta `<package_name>.resources` ao lado do pacote.

### Em ativos do Substance 3D (SBSAR)

Em [arquivos SBSAR](../../compositing-graphs/publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md), os bitmaps ativamente envolvidos no resultado dos gráficos são *incorporados* no arquivo. Isso significa que eles têm um grande impacto no tamanho de arquivo final SBSAR.

>[!TIP]
>
> Você pode ler mais sobre esse impacto na página [Diretrizes de redução de tamanho de arquivo](../../learning-tutorials/essentials/best-practices/filesize-reduction-gui/filesize-reduction-guidelines.md) na seção [Práticas recomendadas](../../learning-tutorials/essentials/best-practices/best-practices.md).\
> A página oferece recomendações para minimizar o tamanho dos bitmaps incorporados em arquivos SBSAR.


## Tipo de arquivo, modo de cores e resolução

Embora muitos tipos de arquivo de imagem sejam compatíveis, escolha um que seja melhor para seu caso de uso.\
Os critérios relevantes incluem:
* **Compactação:** sem perdas vs com perdas, e o efeito no tamanho do arquivo.
* **Profundidade de bits:** suporte para gradientes suaves, precisão de ponto flutuante e imagens HDR.
* **Modo de cores:** RGB, RGBA, tons de cinza.


## Atributos

Os recursos de bitmap em um pacote têm vários atributos que podem ser personalizados.\
A maioria dos atributos não tem um objetivo principal e é usada para filtros de biblioteca, embora uma minoria afete o tamanho do arquivo.

| Nome | Descrição |
| :-- | :-- |
| **Identificador** | Usado para referenciar o recurso de bitmap em um pacote, deve ser exclusivo. |
| **Caminho do arquivo** | O caminho no disco do bitmap referenciado pelo recurso. |
| **Descrição** | A descrição exibida nas dicas de ferramentas do [Explorer](../../interface/the-explorer-window/the-explorer-window.md) e da [Biblioteca](../../interface/the-library/the-library.md) para este recurso. |
| **Categoria** | Usado para [classificar e organizar o recurso](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) na [Biblioteca](../../interface/the-library/the-library.md). |
| **Rótulo** | Usado para [classificar e organizar o recurso](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) na [Biblioteca](../../interface/the-library/the-library.md). |
| **Autor** | Usado para [classificar e organizar o recurso](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) na [Biblioteca](../../interface/the-library/the-library.md). |
| **URL do autor** | Usado para [classificar e organizar o recurso](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) na [Biblioteca](../../interface/the-library/the-library.md). |
| **Marcas** | Usado para [classificar e organizar o recurso](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) na [Biblioteca](../../interface/the-library/the-library.md). |
| **Dados do usuário** | Dados extras opcionais, não usados em bitmaps. |
| **Mostrar na Biblioteca** | Determina se o bitmap deve ficar oculto na [exibição Biblioteca.](../../interface/the-library/the-library.md) |
| **Formato de bitmap** | Raw ou Jpeg, tem um grande efeito no tamanho de arquivo SBSAR. Consulte nossas [diretrizes de redução de tamanho de arquivo](../../learning-tutorials/essentials/best-practices/filesize-reduction-gui/filesize-reduction-guidelines.md) para saber mais. |
| **Qualidade de compactação do bitmap** | Afeta somente a compactação Jpeg, determina o equilíbrio qualidade/tamanho do arquivo. |


## Recursos de bitmap de arquivos Photoshop e Illustrator

<table style="border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![psd-filetype-icon.png](bitmap-resource.resources/psd-filetype-icon.png){width="64"}
![ai-filetype-icon.png](bitmap-resource.resources/ai-filetype-icon.png){width="64"}

</td>
<td width="70%" style="border: 0;" valign="top">

Arquivos do Adobe Photoshop (`.psd`) e do Adobe Illustrator (`.ai`) podem ser importados para o Designer. As camadas e pranchetas incluídas nesses arquivos são extraídas e convertidas em recursos de bitmap.

Saiba mais nas páginas dedicadas:
* [Importação de arquivos do Photoshop](../psd-resource/psd-resource.md)
* [Importação de arquivos do Illustrator](../ai-artboard-resource/ai-artboard-resource.md)

</td>
</tr>
</table>
