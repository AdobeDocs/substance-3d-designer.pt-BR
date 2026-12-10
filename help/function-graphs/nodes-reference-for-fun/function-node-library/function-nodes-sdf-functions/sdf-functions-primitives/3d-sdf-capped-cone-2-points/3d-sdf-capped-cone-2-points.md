---
title: Cone de arremate 2 pontos
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Primitiva > Cone limitado de 2 pontos
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '160'
ht-degree: 2%
---

# Cone de arremate 2 pontos

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de cone de 2 pontos com arremate](./3d-sdf-capped-cone-2-points.png "Cone de 2 pontos com arremate")

**Entrada:** Função SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Uma Função SDF para um cone limitado definido pelas posições de sua base e topo.<br>A base e o topo têm raios ajustáveis.

</td>
</tr>
</table>

>[!INFO]
> 
> Para saber mais sobre conceitos e fluxos de trabalho que envolvem Funções SDF, acesse a página dedicada: [Trabalhando com Funções SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nome | Descrição |
| :--- | :--- |
| **Posição base** *Precisão decimal 3* | A posição da base do cone limitado.<br><br><i>Padrão: (0, 0, 0)</i> |
| **Posição superior** *Precisão decimal 3* | A posição da parte superior do cone limitado.<br><br><i>Padrão: (0, 0, 1)</i> |
| **Base do raio** *Precisão decimal* | O raio da base do cone limitado.<br><br><i>Padrão: 0,5</i> |
| **Raio superior** *Precisão decimal* | O raio da parte superior do cone limitado.<br><br><i>Padrão: 0,2</i> |
| **P** *Precisão decimal 3* | A posição transformada do espaço mundial. Use esta entrada para aplicar transformações adicionais usando os nós <b>Deslocamento P</b> e <b>Girar P</b>.<br><br><i>Padrão: a posição do espaço mundial não transformado.</i> |
