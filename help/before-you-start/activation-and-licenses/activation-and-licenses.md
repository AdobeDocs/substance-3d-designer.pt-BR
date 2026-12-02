---
helpx_url: "https://helpx.adobe.com/br/substance-3d-designer/getting-started/activation-and-licenses.html"
breadcrumb-title: ""
description: Saiba como ativar e gerenciar licenças do Substance 3D Designer para acessar todos os recursos e capacidades.
helpx_creative_field: ""
helpx_description: Designer > Getting started > Activation and licenses
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Ativação e licenças
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: 9463bc7f8ff0056e1c1b958251f69a70873b2885
workflow-type: tm+mt
source-wordcount: '375'
ht-degree: 0%
---

# Processo de ativação por tipo de aplicativo

O processo de ativação depende de onde você adquiriu ou tem acesso ao Designer:

| Edição | Processo de ativação |
|:-----------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Creative Cloud para desktop (CCD) | Instale o produto pelo aplicativo da CCD e inicie-o. Acesse estas páginas se você tiver problemas com sua licença: [Os aplicativos não serão iniciados devido a um erro de assinatura](https://helpx.adobe.com/br/creative-cloud/apps/troubleshoot/launch-issues/apps-wont-launch-due-to-subscription-error.html) / [Ajuda para conta, planos e faturamento](https://helpx.adobe.com/br/account/individual.html) |
| Vapor | Inicie o produto diretamente da biblioteca do Steam. |
| Substance (autônomo) | Consulte o processo de ativação descrito abaixo. |

## Etapas de ativação (edição Substance)

### Usando o assistente de ativação

Ao iniciar o Designer pela primeira vez, o Assistente de ativação será aberto para guiá-lo pelo processo de ativação.

Há três opções disponíveis:

* <b>Avalie este produto</b>: as versões de avaliação herdadas não estão mais disponíveis. Em vez disso, você pode iniciar uma avaliação de 30 dias para cada aplicativo da Substance 3D [aqui](https://www.adobe.com/creativecloud/3d-augmented-reality.html) ou com o Creative Cloud Desktop. Cada versão de avaliação é independente dos outros aplicativos da Substance 3D, portanto você pode experimentá-los um de cada vez ou todos de uma vez.
* <b>Ativar usando um arquivo de licença</b>: ative o produto com um arquivo de licença (<b>\*.key</b>) baixado da página da sua conta no [site da Substance 3D](https://store.substance3d.com/user) antes de 30 de setembro de 2022.
* <b>Ative usando sua conta</b>: contas do substance herdadas não podem mais ser usadas para ativação.

>[!IMPORTANT]
>
> Para instalar o arquivo de licença com o Assistente de ativação, certifique-se de executar o Designer como administrador e desativar temporariamente o antivírus.

![Assistente de ativação](activation-and-licenses.resources/activation-wizard.png "Assistente de ativação")

### Ativação manual

Você pode ativar manualmente o Designer colocando o arquivo license.key na seguinte pasta:

<table data-preserve-html="true" style="table-layout:auto">
    <tbody>
        <tr>
            <th style="text-align: left;">Plataforma</th>
            <th style="text-align: left;">Versão</th>
            <th colspan="2" style="text-align: left;">Caminho</th>
        </tr>
        <tr>
            <td rowspan="4" style="text-align: left;"><b>Windows</b></td>
            <td rowspan="2" style="text-align: left;"><b>11.2</b> ou posterior</td>
            <td style="text-align: left;"><code>AppData&#92;Local</code></td>
            <td style="text-align: left;"><code>C:&#92;Users&#92;&#91;username&#93;&#92;AppData&#92;Local&#92;Adobe&#92;Adobe Substance 3D Designer</code></td>
        </tr>
        <tr>
            <td style="text-align: left;"><code>AppData&#92;Roaming</code></td>
            <td style="text-align: left;"><code>C:&#92;Users&#92;&#91;username&#93;&#92;AppData&#92;Roaming&#92;Adobe&#92;Adobe Substance 3D Designer</code></td>
        </tr>
        <tr>
            <td rowspan="2" style="text-align: left;"><b>11.1</b> ou inferior</td>
            <td style="text-align: left;"><code>AppData&#92;Local</code></td>
            <td style="text-align: left;"><code>C:&#92;Users&#92;&#91;username&#93;&#92;AppData&#92;Local&#92;Allegorithmic&#92;Substance Designer</code></td>
        </tr>
        <tr>
            <td style="text-align: left;"><code>AppData&#92;Roaming</code></td>
            <td style="text-align: left;"><code>C:&#92;Users&#92;&#91;username&#93;&#92;AppData&#92;Roaming&#92;Allegorithmic&#92;Substance Designer</code></td>
        </tr>
        <tr>
            <td rowspan="2" style="text-align: left;"><b>macOS</b></td>
            <td style="text-align: left;"><b>11.2</b> ou posterior<br/></td>
            <td colspan="2" style="text-align: left;"><code>/Users/&#91;username&#93;/Library/Application Support/Adobe/Adobe Substance 3D Designer</code></td>
        </tr>
        <tr>
            <td style="text-align: left;"><b>11.1</b> ou inferior<br/></td>
            <td colspan="2" style="text-align: left;"><code>/Users/&#91;username&#93;/Library/Application Support/Allegorithmic/Substance Designer</code></td>
        </tr>
        <tr>
            <td rowspan="2" style="text-align: left;"><b>Linux</b></td>
            <td style="text-align: left;"><b>11.2</b> ou posterior</td>
            <td colspan="2" style="text-align: left;"><code>/home/&#91;username&#93;/.local/share/Adobe/Adobe Substance 3D Designer</code></td>
        </tr>
        <tr>
            <td style="text-align: left;"><b>11.1</b> ou inferior<br/></td>
            <td colspan="2" style="text-align: left;"><code>/home/&#91;username&#93;/.local/share/Allegorithmic/Substance Designer</code></td>
        </tr>
    </tbody>
</table>

>[!NOTE]
>
> Alguns dos diretórios nos caminhos mencionados acima podem estar ocultos por padrão. Digite o caminho manualmente no explorador de arquivos ou exiba arquivos ocultos para exibi-los.

>[!IMPORTANT]
>
> Verifique se o arquivo é chamado de `license.key` caso contrário, o aplicativo não poderá localizá-lo.

### Variável de ambiente

Você pode substituir o local que o Designer verifica para o arquivo `license.key` por uma [variável de ambiente](../../pipeline-and-project-con/environment-variables/environment-variables.md).
