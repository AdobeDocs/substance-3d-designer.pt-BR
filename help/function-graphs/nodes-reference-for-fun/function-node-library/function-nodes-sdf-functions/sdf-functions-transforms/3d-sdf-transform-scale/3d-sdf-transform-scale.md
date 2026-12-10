---
title: Escala
description: Designer > Gráficos de composição de Substance > Referência dos nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Transformo > Escala
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '130'
ht-degree: 4%
---

# Dimensionar

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de escala](./3d-sdf-transform-scale.png "Escala")

**Em:** Função SDF > Transformar

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Dimensione uniformemente uma forma SDF.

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
| **Escala** *Precisão decimal* | O fator de escala uniforme.<br><br><i>Padrão: 1</i> |
| **Posição de pivô** *Precisão decimal 3* | A posição do espaço global da tabela dinâmica local da forma SDF, onde (0, 0, 0) coloca a tabela dinâmica no centro da forma SDF. <br>Define a origem do dimensionamento.<br><br><i>Padrão: (0, 0, 0)</i> |
| **P** *Precisão decimal 3* | A posição transformada do espaço mundial. Use esta entrada para aplicar transformações adicionais usando os nós <b>Deslocamento P</b> e <b>Girar P</b>.<br><br><i>Padrão: a posição do espaço mundial não transformado.</i> |
