---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/resources/importing-linking-and-new-resources.html"
breadcrumb-title: ""
description: Saiba como importar, vincular e criar novos recursos no Substance 3D Designer para seus projetos de material.
helpx_creative_field: ""
helpx_description: Designer > Resources > Importing, linking and new resources
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Importação, vinculação e novos recursos
user-guide-description: ""
user-guide-title: ""
source-git-commit: 69c74526c4f4c672e998f67d950ec2a63ada08ae
workflow-type: tm+mt
source-wordcount: '643'
ht-degree: 1%
---

# Importação, vinculação e novos recursos

O Designer oferece suporte a três modos de adicionar ou criar recursos para uso em seus projetos.

Todos os métodos podem ser acessados no menu contextual de um pacote ou item de pasta no Explorer.

[Os recursos com suporte](../resources.md#resource-types) também podem ser soltos em um pacote para disparar o processo de importação.
Se o recurso puder ser importado, você será solicitado a selecionar o modo de importação. Caso contrário, o recurso será vinculado.

Os arquivos que não são recursos suportados ou não suportam a [extração](#extracted-resources) estão vinculados como [recursos genéricos](../resources.md#resource-types).


## Novos recursos

Criar um novo recurso significa que um recurso no pacote será criado do zero.

Isso inclui bitmaps, gráficos vetoriais e recursos de cena 3D. O novo recurso é criado no pacote e pode ser editado no Designer.

Os bitmaps e gráficos vetoriais criados funcionam de maneira idêntica aos recursos importados. Para bitmaps, o Designer cria um arquivo em um `<package_name>.resources` ao lado do pacote.

Recursos de cena 3D podem ser criados a partir da Visualização 3D usando a ação `Scene > Create 3D resource from current scene`.\
Esse recurso reside apenas nos dados do pacote como uma descrição de cena, que pode fazer referência a arquivos externos, como cenas e texturas 3D.


## Recursos importados

Importar um recurso significa que o arquivo de origem é copiado ao lado do arquivo SBS em uma pasta `<package_name>.resources` (bitmaps) ou serializado diretamente nos dados do pacote (gráficos vetoriais).
A cópia é então usada como o recurso no pacote.

Um bitmap importado pode ser editado no Designer usando as [ferramentas de pintura de bitmap](../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md) do Visualização 2D. O mesmo vale para o arquivo SVG importado usando as [ferramentas de edição de vetores](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md).

Os recursos importados **não estão mais vinculados** aos seus arquivos de origem originais: as alterações no arquivo de origem não são transportadas para a cópia importada.

No caso de [arquivos AxF](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md), o processo é um pouco mais complicado; gráficos de Substance e recursos de bitmap são criados a partir do pacote AxF. No entanto, todos eles ainda podem ser editados em seus respectivos editores: Exibição de gráfico ou Visualização 2D.

>[!WARNING]
>
> Para novos pacotes, os recursos importados e novos não são salvos em disco até que você salve o pacote. Até lá, tudo fica temporariamente em um local temporário e é perdido quando o Designer é fechado.


## Recursos vinculados

Vincular um recurso significa que o Designer fará referência ao arquivo de origem em seu local original no disco. Esse arquivo de origem é **somente leitura**, que é indicado por um ícone de cadeado no recurso.

Os recursos vinculados são **mantidos em sincronia** com seus arquivos de origem: se o arquivo de origem for modificado, o Designer recarregará e atualizará automaticamente o recurso em seu pacote.

Portanto, um bitmap sendo edited in Photoshop, gráficos vetoriais sendo editados no Illustrator ou uma cena 3D sendo editada em um aplicativo 3D podem ser vinculados ao pacote e serão atualizados automaticamente no Designer à medida que o arquivo de origem for salvo.


## Recursos extraídos

Alguns arquivos podem ser importados para o Designer e seus conteúdos extraídos em recursos que podem ser usados em seu pacote.

São eles:

* [Arquivos do Photoshop (PSD)](../../resources/psd-resource/psd-resource.md): recursos de bitmap de camadas.
* [Arquivos do Illustrator (AI)](../../resources/ai-artboard-resource/ai-artboard-resource.md): recursos de bitmap de pranchetas.
* [Arquivos AxF](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md): recursos de bitmap e gráfico(s) de Substance a partir de dados de material e texturas.


## Excluindo recursos

Ao excluir um recurso de um pacote, a caixa de diálogo **Confirmar remoção do item** é exibida. Se algum item no processo de remoção for *referenciado por outros recursos* - como [instâncias de gráfico](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) e [recursos de bitmap](../../resources/bitmap-resource/bitmap-resource.md) usados em [gráficos de Substance](../../compositing-graphs/substance-compositing-graphs.md) - a caixa de diálogo incluirá um *aviso e uma lista* desses itens.

>[!WARNING]
>
> O Designer não pode rastrear referências a recursos em outros pacotes que *não estão carregados no momento*.
>
> Portanto, recomendamos ter cuidado com a exclusão de recursos e tomar medidas para evitar a quebra de dependências em outros pacotes.
> Essas ações incluem *remoção de todos os usos* desses recursos antes da exclusão.

![&#39;Recurso excluído em uso&#39; aviso](importing-linking-and-new-resources.resources/confirm-item-removal.png "&#39;Recurso excluído em uso&#39; aviso"){width="512px" align="center" zoomable="yes"}
