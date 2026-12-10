---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/bakers.html"
breadcrumb-title: ""
description: Saiba como usar o Substance 3D Designer baker para calcular informações baseadas em malha em arquivos de textura.
helpx_creative_field: ""
helpx_description: Designer > Bakers
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Baking
user-guide-description: ""
user-guide-title: ""
source-git-commit: d570940b578528008f7924aa66dc339fb468e76a
workflow-type: tm+mt
source-wordcount: '597'
ht-degree: 0%
---

# Baking

Fazendo bake refere-se à ação de **transferência de informações baseadas em malha para o textura**. Essas informações são lidas por sombreadores e/ou filtros de Substance para gerar efeitos ou texturas mais avançados.

>[!NOTE]
>
> Para saber mais sobre como fazer bake, confira a [Documentação de Faz bake](https://experienceleague.adobe.com/pt-br/docs/substance-3d/bakers/home).

<table>
<tr style="border: 0;">
<td width="70.00%" style="border: 0;" valign="top">

A janela de fça bake pode ser acessada pelo arquivo de malha na janela do [Explorer](../interface/the-explorer-window/the-explorer-window.md). Clique com o botão direito do mouse no nome da malha e escolha “**Fazer bake Informações do Modelo**” para abrir a janela de fça bake.

</td>
<td width="30.00%" style="border: 0;" valign="top">

![&#x200B; opção&#39;Informações do modo de Faço bake&#39; no menu contextual do recurso de cena 3D](bakers.resources/sd-mesh-right-click.png " opção&#39;Informações do modo de Faço bake&#39; no menu contextual do recurso de cena 3D")

</td>
</tr>
</table>

![Fazendo bake janela](bakers.resources/sd-window-overview.png "Fazendo bake janela")

## Visão geral

A janela de fça bake do é dividida em vários painéis que são descritos abaixo.

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### Elementos a serem feitos bake

Esse painel controla qual parte da malha de baixo polígono será usada para executar o fça bake.

Ela lista a geometria encontrada dentro do arquivo de malha de baixo polígono. Por padrão, a lista é baseada nos materiais individuais encontrados no arquivo, mas pode ser alterada para submalhas quando relevante. Você pode desmarcar os elementos que devem ser ignorados durante o processo de fça bake.

</td>
<td style="border: 0;" valign="top">

![](bakers.resources/sd-mesh-selection.png)

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### Saída

Esse painel controla onde a textura feita bake será localizada.

</td>
<td style="border: 0;" valign="top">

![](bakers.resources/sd-output.png)

</td>
</tr>
</table>

| *Parâmetro* | *Descrição* |
| --- | --- |
| **Método** | Controla como as texturas feitas bake serão armazenadas com o pacote Substance.Valores possíveis:<ul data-preserve-html="true"><li data-preserve-html="true"><strong>Incorporada</strong>: a textura feita bake é armazenada em uma subpasta ao lado do pacote de Substance com nome específico.</li><li data-preserve-html="true"><strong>Vinculado</strong> (padrão): a textura feita bake é armazenada na pasta definida e referenciada no Substance empacotado.</li></ul> |
| **Pasta** | Local das texturas feitas bake quando salvas. Clique no botão de três pontos para abrir uma caixa de diálogo de arquivo e escolher a pasta de exportação. Uma marca de seleção estará visível à direita para indicar se a pasta realmente existe ou não. |
| **Nome** | Convenção de nomenclatura das texturas feitas bake. Clique no botão de três pontos para abrir um menu suspenso e inserir outros espaços reservados (nome do banco, personalizado, material, malha). |
| **Amostra** | Simule um nome de arquivo para testar a convenção de nomenclatura. |
| **Colocar Recurso em uma Pasta Específica do Mesh** | Se ativado, o textura feito bake será salvo dentro de uma pasta nomeada como arquivo de malha. |

### Malhas de alta definição

Este painel controla a lista de malha de alto polígono e as configurações relacionadas. Consulte os [parâmetros comuns](https://experienceleague.adobe.com/pt-br/docs/substance-3d/bakers/bakers-settings/common-parameters) para obter mais informações.

![Malhas de alta definição](bakers.resources/sd-high.png "Malhas de alta definição")

### Valores padrão

Consulte os [parâmetros comuns](https://experienceleague.adobe.com/pt-br/docs/substance-3d/bakers/bakers-settings/common-parameters) para obter mais informações.

![Valores padrão](bakers.resources/sd-default-values.png "Valores padrão")

### Lista de renderização e configurações de baker

A **lista de renderização de Baker** é onde você pode escolher qual textura feita bake deseja gerar. Por padrão, a lista está vazia.

* **Adicionando um novo baker:** Clique no botão “Adicionar Baker”.
* **Removendo um baker:** selecione o baker na lista e clique no botão “Excluir baker”.
* **Movendo um baker para o topo:** selecione o baker na lista e clique no botão “Puxar para o topo”.
* **Movendo um baker para baixo:** selecione o baker na lista e clique no botão “Empurrar para baixo”.

Cada baker no herda por padrão os Valores padrão (veja acima). O tamanho (resolução), por exemplo, pode ser substituído clicando-se na célula na linha da baker. Isso é verdadeiro para as outras configurações na linha.

Ao clicar em um baker na lista, a visualização Parâmetros do Baker será atualizada com seus parâmetros específicos.

Para saber mais sobre os parâmetros específicos, consulte: [Configurações de Baker](https://experienceleague.adobe.com/pt-br/docs/substance-3d/bakers/bakers-settings/bakers-settings).

![lista de renderização de Baker](bakers.resources/sd-baker-list.png "lista de renderização de Baker")
