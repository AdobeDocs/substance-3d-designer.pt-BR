---
title: Esfera
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Primitiva > Esfera
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '105'
ht-degree: 5%
---

# Esfera

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de esfera](./3d-sdf-sphere.png "Esfera")

**Entrada:** Função SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Uma Função SDF por uma esfera simples.

</td>
</tr>
</table>

>[!INFO]
> 
> Para saber mais sobre conceitos e fluxos de trabalho que envolvem Funções SDF, acesse a página dedicada: [Trabalhando com Funções SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nome | Descrição |
| :--- | :--- |
| **Raio** *Precisão decimal* | O raio da esfera.<br><br><i>Padrão: 0,5</i> |
| **Posição central** *Precisão decimal 3* | A posição do espaço global da tabela dinâmica da esfera.<br><br><i>Padrão: (0, 0, 0)</i> |
| **P** *Precisão decimal 3* | A posição transformada do espaço mundial. Use esta entrada para aplicar transformações adicionais usando os nós <b>Deslocamento P</b> e <b>Girar P</b>.<br><br><i>Padrão: a posição do espaço mundial não transformado.</i> |
