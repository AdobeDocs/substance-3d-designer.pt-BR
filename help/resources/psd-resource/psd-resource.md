---
hold: true
title: Importação de arquivos do Photoshop
description: Designer > Recursos > Importação de arquivos do Photoshop
source-git-commit: 2b17a030b82d3a96f02aa4c0c1bef76c6526df65
workflow-type: tm+mt
source-wordcount: '641'
ht-degree: 0%
---

# Importação de arquivos do Photoshop

<table style="border: 0;">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

<img src="psd-resource.resources/psd-filetype-icon.png" alt="Ícone de arquivo do Adobe Illustrator">

</td>
<td width="85%" style="border: 0;" valign="top">

O Designer oferece suporte à extração de tela e camadas de arquivos Adobe Photoshop (`.psd`) em [recursos de bitmap](../../resources/bitmap-resource/bitmap-resource.md).

[As camadas](https://helpx.adobe.com/br/photoshop/desktop/create-manage-layers/get-started-layers/layers-overview.html) são o componente individual de uma ilustração em um arquivo do Photoshop. Cada camada é extraída em um recurso de bitmap separado.

</td>
</tr>
</table>


## Importação de camadas

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

A extração de camada pode ser acionada por uma das seguintes maneiras:
* Soltando o arquivo `.psd` em um pacote ou pasta no Explorer
* Soltando o arquivo `.psd` em um gráfico de Substance
* Usando a ação **Link > Bitmap** no menu contextual de um pacote ou pasta no Explorer

A caixa de diálogo **Selecionar imagens** será aberta, permitindo selecionar quais camadas extrair em recursos de bitmap.\
O item superior do arquivo do Photoshop é a tela, que é a versão achatada da ilustração. Os outros itens são as camadas individuais.

A opção **quadro completo** permite extrair as camadas dentro dos limites da tela cheia, em vez da caixa delimitadora distinta.\
Isso é útil para preservar as posições relativas das camadas que atingem os limites da tela.

>[!INFO]
> 
> A extração da camada é feita por uma ferramenta dedicada chamada `psdparse`. É chamado durante o carregamento de um arquivo `.psd` e será listado nos processos em execução no sistema.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="psd-resource.resources/psd-layer-import-dialog.png" alt="Extração de camada na caixa de diálogo “Selecionar imagens”">

</td>
</tr>
</table>

<table style="border: 0;">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Camada para recurso de bitmap

Os recursos de bitmap serão criados em uma pasta nomeada após o arquivo `.psd` com um ícone dedicado e serão nomeados após as camadas no arquivo Photoshop.

Cada recurso de bitmap é uma [rasterização](../../learning-tutorials/essentials/glossary/glossary.md#r) da camada correspondente, na resolução dessa camada. Ou seja, vetores e texto são renderizados em pixels.\
Isso também se aplica à tela achatada, que é nomeada em homenagem ao arquivo `.psd`.

Ao usar os recursos de bitmaps em um gráfico de Substance como [nós de bitmap](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md), você pode usar o parâmetro **Modo de redimensionamento** dos nós para controlar como as camadas são mapeadas para o textura em resoluções de potência de dois.

O nó Bitmap é criado automaticamente com a menor resolução de potência de dois que pode ser ajustada à camada, e seu parâmetro **Modo de redimensionamento** é definido como `Stretch` por padrão.

</td>
<td width="30%" style="border: 0;" valign="top">

<img class="modal-image" src="psd-resource.resources/psd-layer-explorer.png" alt="extração de camadas na caixa de diálogo “Selecionar imagens”">

</td>
</tr>
</table>

>[!NOTE]
> 
> Se o arquivo do Photoshop usar *fontes* que não estão instaladas no sistema, as camadas serão rasterizadas com glifos ausentes.\
> Nesse caso, pode ser necessário instalar as fontes ou rasterizar o texto em pixels no Photoshop antes de importar.

### Arquivo de camada como identificador

O recurso de bitmap aponta para a versão rasterizada da camada por seu nome de arquivo. E.g. uma camada `my_layer` é referenciada pelo recurso de bitmap com o caminho `<psd_file_path>/my_layer.png`.

Isso significa que esses recursos funcionam da mesma forma que os recursos de bitmap regulares, e a reordenação de camadas no arquivo `.psd` não quebra o vínculo com seus recursos de bitmap correspondentes.

Consulte a seção [Atualização automática](#auto-refresh) abaixo para obter mais informações sobre como o Designer lida com alterações no arquivo `.psd`.


## Atualização automática

Quando o arquivo de origem `.psd` é editado e salvo no Photoshop, suas camadas são automaticamente reextraídas e os recursos de bitmap correspondentes são atualizados automaticamente.

No entanto, não são tidas em conta as alterações na quantidade ou nos nomes das camadas. Mais especificamente:
* Os nomes dos recursos de bitmap são definidos durante a importação inicial e não são atualizados quando os nomes de camada são alterados.
* As camadas excluídas ou renomeadas resultam em um aviso `Linked file not found` gerado nos recursos de bitmap correspondentes. O recurso ainda pode ser excluído manualmente.
* As camadas adicionadas não são importadas automaticamente. Você pode reimportar o arquivo `.psd` para extrair as novas camadas em recursos de bitmap.

## Arquivos do Photoshop na Biblioteca

Os arquivos do Photoshop podem ser listados na Biblioteca do Designer quando presentes em um local que é [adicionado à Biblioteca](../../interface/preferences-window/project-settings/project-settings.md#library) e um filtro da Biblioteca está [configurado para torná-los detectáveis](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md).

As camadas do arquivo do Photoshop também serão listadas se a configuração **Mostrar camadas em documentos do Photoshop** acima da lista de locais adicionados nas configurações do projeto.
