---
title: Deslocamento P
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Transformo > Deslocamento P
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '144'
ht-degree: 2%
---

# Deslocamento P

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de deslocamento P](./3d-sdf-transform-offset-p.png "Deslocamento P")

**Em:** Função SDF > Transformar

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Desloca o espaço mundial ao longo de um vetor.<br>A posição mundial de saída transformada pode ser conectada à entrada <b>P</b> da maioria das Funções SDF para defini-las neste espaço mundial transformado.<br><br><i>Dica:</i> as transformas P podem ser encadeadas, mas lembre-se de que os resultados dependem da ordem das operações.

</td>
</tr>
</table>

>[!INFO]
> 
> Para saber mais sobre conceitos e fluxos de trabalho que envolvem Funções SDF, acesse a página dedicada: [Trabalhando com Funções SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nome | Descrição |
| :--- | :--- |
| **Deslocamento** *Precisão decimal 3* | A distância em que o espaço do mundo será deslocado nas direções X, Y e Z. |
| **P** *Precisão decimal 3* | A posição transformada do espaço mundial. Use esta entrada para aplicar transformações adicionais usando os nós <b>Deslocamento P</b> e <b>Girar P</b>.<br><br><i>Padrão: a posição do espaço mundial não transformado.</i> |
