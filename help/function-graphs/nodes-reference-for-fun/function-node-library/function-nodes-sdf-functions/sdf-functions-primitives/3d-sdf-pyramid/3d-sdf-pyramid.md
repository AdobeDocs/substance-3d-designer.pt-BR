---
title: Pirâmide
description: Designer > Gráficos de composição de Substance > Referência dos nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Primitiva > Pirâmide
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '131'
ht-degree: 4%
---

# Pirâmide

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de pirâmide](./3d-sdf-pyramid.png "Pirâmide")

**Entrada:** Função SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Uma Função SDF para uma pirâmide de height ajustável, tamanho base e posição base.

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
| **Tamanho base** *Precisão decimal 2* | O tamanho da base da pirâmide em X e Y.<br><br><i>Padrão: (1, 1)</i> |
| **Posição base** *Precisão decimal 3* | A posição do espaço global da base da pirâmide.<br><br><i>Padrão: (0, 0, 0)</i> |
| **P** *Precisão decimal 3* | A posição transformada do espaço mundial. Use esta entrada para aplicar transformações adicionais usando os nós <b>Deslocamento P</b> e <b>Girar P</b>.<br><br><i>Padrão: a posição do espaço mundial não transformado.</i> |
