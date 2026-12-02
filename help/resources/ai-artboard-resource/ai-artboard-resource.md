---
hold: true
title: Importação de arquivos do Illustrator
description: Designer > Recursos > Importação de arquivos do Illustrator
source-git-commit: 2b17a030b82d3a96f02aa4c0c1bef76c6526df65
workflow-type: tm+mt
source-wordcount: '604'
ht-degree: 0%
---

# Importação de arquivos do Illustrator

<table style="border: 0;">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

<img src="ai-artboard-resource.resources/ai-filetype-icon.png" alt="Ícone de arquivo do Adobe Illustrator">

</td>
<td width="85%" style="border: 0;" valign="top">

O Designer oferece suporte à extração de pranchetas de arquivos do Adobe Illustrator (`.ai`) em [recursos de bitmap](../../resources/bitmap-resource/bitmap-resource.md).

[Pranchetas](https://helpx.adobe.com/br/illustrator/desktop/create-manage-artboards/add-edit-artboards/introduction-to-artboards.html) são as telas individuais em um arquivo do Illustrator. Cada prancheta é extraída em um recurso de bitmap separado.

</td>
</tr>
</table>

>[!NOTE]
>
> Este recurso não está disponível no Linux.\
> Nessa plataforma, os arquivos `.ai` são importados como recursos genéricos e os pacotes existentes que fazem referência a pranchetas serão carregados com recursos de bitmap, gerando `Linked file not found` avisos.

## Importação de pranchetas

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

A extração da prancheta pode ser acionada por uma das seguintes maneiras:
* Soltando o arquivo `.ai` em um pacote ou pasta no Explorer
* Soltando o arquivo `.ai` em um gráfico de Substance
* Usando a ação **Link > arquivo do Illustrator** no menu contextual de um pacote ou pasta no Explorer

A caixa de diálogo **Selecionar imagens** será aberta, permitindo selecionar quais pranchetas serão extraídas em recursos de bitmap.

>[!INFO]
> 
> A extração da prancheta é feita por uma ferramenta dedicada chamada `aiserver`. É chamado ao carregar um arquivo `.ai` pela primeira vez em uma sessão e será listado nos processos em execução no sistema.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="ai-artboard-resource.resources/ai-artboard-import-dialog.png" alt="Extração de prancheta na caixa de diálogo “Selecionar imagens”">

</td>
</tr>
</table>

<table style="border: 0;">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Prancheta para recurso de bitmap

Os recursos de bitmap serão criados em uma pasta nomeada após o arquivo `.ai` com um ícone dedicado e serão nomeados após as pranchetas no arquivo do Illustrator.

Cada recurso de bitmap é uma [rasterização](../../learning-tutorials/essentials/glossary/glossary.md#r) da prancheta correspondente, na resolução dessa prancheta. Ou seja, os vetores são renderizados em pixels.

Ao usar o recurso em um gráfico de Substance como um [nó de bitmap](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md), você pode usar o parâmetro **Modo de redimensionamento** do nó para controlar como a prancheta é mapeada para uma textura em uma resolução de potência de dois.

O nó Bitmap é criado automaticamente com a menor resolução máxima que pode ser ajustada à prancheta, e seu parâmetro **Modo de redimensionamento** é definido como `Stretch` por padrão.

</td>
<td width="30%" style="border: 0;" valign="top">

<img class="modal-image" src="ai-artboard-resource.resources/ai-artboard-explorer.png" alt="Extração de prancheta na caixa de diálogo “Selecionar imagens”">

</td>
</tr>
</table>

>[!NOTE]
> 
> Se o arquivo do Illustrator usar *fontes* que não estão instaladas no sistema, as pranchetas serão rasterizadas com glifos ausentes.\
> Nesse caso, pode ser necessário instalar as fontes ou converter o texto em contornos no Illustrator antes de importar.

### Índice como identificador

O recurso de bitmap aponta para a prancheta no arquivo `.ai` por seu índice.\
Isso significa duas coisas:
* Renomear a prancheta no arquivo do Illustrator não altera o nome do recurso de bitmap no Designer.
* Reordenar ou excluir pranchetas no arquivo `.ai` resultará em recursos de bitmap apontando para diferentes pranchetas, o que pode tornar as coisas confusas, pois os nomes dos recursos de bitmap não serão alterados.

Consulte a seção [Atualização automática](#auto-refresh) abaixo para obter mais informações sobre como o Designer lida com alterações no arquivo `.ai`.

## Atualização automática

Quando o arquivo de origem `.ai` é editado e salvo no Illustrator, suas pranchetas são automaticamente extraídas novamente e os recursos de bitmap correspondentes são atualizados automaticamente.

No entanto, as alterações na quantidade ou nos nomes das pranchetas não são levadas em consideração. Mais especificamente:
* Os nomes dos recursos de bitmap são definidos durante a importação inicial e não são atualizados quando os nomes da prancheta são alterados.
* Pranchetas excluídas resultam em um aviso `Linked file not found` sendo gerado nos recursos de bitmap correspondentes. O recurso ainda pode ser excluído manualmente.
* As pranchetas adicionadas não são importadas automaticamente. Você pode reimportar o arquivo `.ai` para extrair as novas pranchetas em recursos de bitmap.

## Arquivos do Illustrator na Biblioteca

Os arquivos do Illustrator podem ser listados na Biblioteca do Designer quando presentes em um local que é [adicionado à Biblioteca](../../interface/preferences-window/project-settings/project-settings.md#library) e um filtro da Biblioteca está [configurado para torná-los detectáveis](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md).

As pranchetas do arquivo do Illustrator também serão listadas se a configuração **Mostrar camadas em documentos do Photoshop** acima da lista de locais adicionados nas configurações do projeto.
