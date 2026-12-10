---
title: Quadrado de pirâmide
description: Designer > Gráficos de composição de Substance > Referência dos nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Primitiva > Quadrado de pirâmide
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '140'
ht-degree: 2%
---

# Quadrado de pirâmide

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de quadrado da pirâmide](./3d-sdf-pyramid-square.png "Quadrado da pirâmide")

**Entrada:** Função SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Uma Função SDF para uma pirâmide com uma base quadrada, com height ajustável e posição base.

</td>
</tr>
</table>

>[!INFO]
> 
> Para saber mais sobre conceitos e fluxos de trabalho que envolvem Funções SDF, acesse a página dedicada: [Trabalhando com Funções SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nome | Descrição |
| :--- | :--- |
| **Height** *Precisão decimal* | O height Z-up do ápice da pirâmide a partir de sua base.<br><br><i>Padrão: 1</i> |
| **Tamanho base** *Precisão decimal* | O comprimento das bordas de base da pirâmide.<br>Todas as bordas têm o mesmo comprimento.<br><br><i>Padrão: 1</i> |
| **Posição base** *Precisão decimal 3* | A posição do espaço global da base da pirâmide.<br><br><i>Padrão: (0, 0, 0)</i> |
| **P** *Precisão decimal 3* | A posição transformada do espaço mundial. Use esta entrada para aplicar transformações adicionais usando os nós <b>Deslocamento P</b> e <b>Girar P</b>.<br><br><i>Padrão: a posição do espaço mundial não transformado.</i> |
