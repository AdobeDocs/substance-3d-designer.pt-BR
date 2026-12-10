---
title: Elongate
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Transformo > Elongar
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '134'
ht-degree: 2%
---

# Elongate

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de alongamento](./3d-sdf-transform-elongate.png "Alongar")

**Em:** Função SDF > Transformar

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Alongar uma forma SDF de uma posição ajustável.<br>De forma linear e eficaz, estende o volume de uma forma SDF começando com uma fatia ajustável.

</td>
</tr>
</table>

>[!INFO]
> 
> Para saber mais sobre conceitos e fluxos de trabalho que envolvem Funções SDF, acesse a página dedicada: [Trabalhando com Funções SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nome | Descrição |
| :--- | :--- |
| **SDF** *Precisão decimal* | A forma SDF de entrada. |
| **Alongamento** *Precisão decimal 3* | O comprimento do alongamento nos eixos X, Y, Z. |
| **Posição central** *Precisão decimal 3* | A posição do espaço global a partir do qual a forma será alongada.<br>Ou seja, a posição da fatia que está sendo alongada. |
| **P** *Precisão decimal 3* | A posição transformada do espaço mundial. Use esta entrada para aplicar transformações adicionais usando os nós <b>Deslocamento P</b> e <b>Girar P</b>.<br><br><i>Padrão: a posição do espaço mundial não transformado.</i> |
