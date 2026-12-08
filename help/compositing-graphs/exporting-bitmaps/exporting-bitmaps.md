---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/substance-compositing-graphs/exporting-bitmaps.html"
breadcrumb-title: ""
description: Saiba mais sobre como exportar texturas e bitmaps do gráfico de composição de Substance para uso em aplicativos e fluxos de trabalho externos.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Exporting Bitmaps
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Exportação de bitmaps
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '601'
ht-degree: 2%
---

# Exportação de bitmaps

<table style="table-layout: fixed; border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

Esta página explica como o Substance 3D Designer pode exportar para muitos formatos de arquivo Bitmap diferentes e como exportar vários blocos UV em lotes.Se você deseja [exportar para arquivos de PSD](../exporting-psd-files/exporting-psd-files.md), há uma página dedicada separada para isso.

</td>
<td width="70%" style="border: 0;" valign="top">

![Exportando simplificado](exporting-bitmaps.resources/exportflow.png "Exportando simplificado")

</td>
</tr>
</table>


## Exportação de conceitos

É bom ter em mente o seguinte ao exportar um bitmap:

* Você **exporta de um gráfico**, não de um pacote. Um pacote não gera conteúdo de imagem por si só.
* O número (e a resolução) de bitmaps exportados é determinado pelas **Saídas** de um gráfico.
* O tipo de arquivo é definido para todas as saídas/bitmaps.
* Exportar é diferente de [publicar](../publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md). Certifique-se de entender bem a diferença!

## Exibição da caixa de diálogo “Exportar saídas”

Quando estiver pronto para exportar, há duas maneiras de acessar a caixa de diálogo Exportar:

<table style="table-layout: fixed; border: 0;">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Na janela do [Explorer](../../interface/the-explorer-window/the-explorer-window.md), clique com o botão direito do mouse no gráfico para exportar e escolha **”Exportar saídas como bitmaps”**

![](exporting-bitmaps.resources/export-explorer.gif){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

Na [Exibição de Gráfico](../../interface/the-graph-view/the-graph-view.md), clicando no botão Ferramentas ![](exporting-bitmaps.resources/tools-button.png) e escolhendo **”Exportar Saídas...”**

![](exporting-bitmaps.resources/export-graph.gif){zoomable="yes"}

</td>
</tr>
</table>

## Exportar texturas

A caixa de diálogo “Exportar saídas” abre na guia “Textura” por padrão, que permite exportar a saída do textura pelo gráfico.
Ela oferece opções para personalizar a exportação.

1. **Destino:** local para todos os arquivos a serem salvos.
2. **Formato:** tipo de arquivo usado para todos os arquivos exportados.
3. **Padrão:** método genérico para gerar tipos de arquivo com base em palavras-chave de metadados. Um nome de arquivo de exemplo baseado na primeira saída é mostrado abaixo para verificação.\
   Todas as opções disponíveis estão listadas abaixo:
   * `$(graph)` - nome do gráfico atual
   * `$(identifier)` - identificador da saída atual
   * `$(description)` - descrição da saída atual
   * `$(label)` - rótulo da saída atual
   * `$(user\_data)` - dados de usuário personalizados da saída atual
   * `$(group)` - grupo de saída da saída atual
   * `$(colorspace)` - espaço de cores da saída atual (disponível somente para os modos *OCIO* e *ACE de Adobe* [gerenciamento de cores](../../color-management/color-management.md))
4. **Saídas:** ative ou desative Saídas e Grupos de Saída específicos do seu gráfico. Os botões ativam ou desativam tudo. Útil quando apenas um bitmap foi alterado.
5. **Exportação automática:** botão de alternância para habilitar a reexportação automática de saídas de gráfico assim que uma alteração for feita. Somente para o gráfico atual. Pode ser pesado e lento, dependendo das configurações.
6. **Exportar:** exporta com as configurações atuais ou fecha a caixa de diálogo.

![Caixa de diálogo Exportar saídas](exporting-bitmaps.resources/fromgraph-1.png "Caixa de diálogo Exportar saídas"){align="center"}

>[!INFO]
> 
> As texturas são exportadas na resolução calculada no gráfico, que muitas vezes será herdada da resolução pai do gráfico. Vá para a página [Tamanho da saída](../../compositing-graphs/output-size/output-size.md) para saber mais sobre como a resolução da imagem é calculada em gráficos de Substance.

## Texturas em lote

Ao trabalhar com malhas UV-Tile no Designer, a caixa de diálogo Exportar pode ser usada de uma maneira ligeiramente diferente que permite a exportação em lote de vários UV-Tiles de uma só vez. Certifique-se de que você entende este fluxo de trabalho e atribuiu corretamente um [Substance gráfico](../../compositing-graphs/substance-compositing-graphs.md) a um ou mais UV-Tiles.\
A guia Lote também é uma maneira mais rápida de exportar o gráfico com uma resolução diferente da resolução de trabalho (principal).

Inicie a caixa de diálogo com os mesmos métodos detalhados acima, apenas verificando se você clicou com o botão direito do mouse *no gráfico atribuído por UV-Tile no Explorer* ou se você *abriu o gráfico atribuído por UV-Tile específico* na exibição do gráfico ao usar o botão Ferramentas.

1. **texturas em lote:** selecione esta guia em vez da guia padrão **Texturas**. Caso contrário, as opções 2 a 3 não estarão disponíveis.
2. **Blocos UV:** assim como com Saídas, permite ativar ou desativar a exportação de Blocos UV específicos.
3. **[Tamanho de saída](../../compositing-graphs/output-size/output-size.md):** substitua a resolução de exportação, permitindo que você trabalhe de forma menor e mais eficiente ao exportar no tamanho máximo.

![Caixa de diálogo de saídas de exportação em lote](exporting-bitmaps.resources/batch.png "Caixa de diálogo de saídas de exportação em lote"){align="center"}

## MaterialX

Vá para a [página dedicada](../export-materialx/export-materialx.md) para saber mais sobre a exportação de saídas de gráfico para o [MaterialX](../../learning-tutorials/essentials/glossary/glossary.md#m).
