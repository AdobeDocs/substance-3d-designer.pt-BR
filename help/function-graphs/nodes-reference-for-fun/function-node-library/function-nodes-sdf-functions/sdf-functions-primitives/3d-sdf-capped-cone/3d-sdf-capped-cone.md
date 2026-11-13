---
title: Cone limitado
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Primitiva > Cone arrematado
source-git-commit: 3f5ca55e459e04f5b81755565c6f674dbc3c845c
workflow-type: tm+mt
source-wordcount: '143'
ht-degree: 1%
---

# Cone limitado

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![Ícone de cone limitado](./3d-sdf-capped-cone.png "Cone limitado")

<b>Entrada:</b> Função SDF > Primitiva

</td>
<td width="100.00%" style="border: 0;" valign="top">

## Descrição

Uma Função SDF para um cone com tampa de raios de base e superiores ajustáveis.

</td>
</tr>
</table>

<a name='inputs'></a>

>[!INFO]
> 
> Para saber mais sobre conceitos e fluxos de trabalho que envolvem Funções SDF, acesse a página dedicada: [Trabalhando com Funções SDF](../../../../../../learning-tutorials/nodes/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

|  |  |
| :--- | :--- |
| <b>Base do raio</b> *Precisão decimal* | O raio da base do cone limitado.<br><br><i>Padrão: 0,5</i> |
| <b>Raio superior</b> *Precisão decimal* | O raio da parte superior do cone limitado.<br><br><i>Padrão: 0,2</i> |
| <b>Height</b> *Precisão decimal* | O height Z-up do cone limitado de sua base.<br><br><i>Padrão: 1</i> |
| <b>Posição central</b> *Precisão decimal 3* | A posição do espaço global da tabela dinâmica do cone limitado.<br><br><i>Padrão: (0, 0, 0)</i> |
| <b>P</b> *Precisão decimal 3* | A posição transformada do espaço mundial. Use esta entrada para aplicar transformações adicionais usando os nós <b>Deslocamento P</b> e <b>Girar P</b>.<br><br><i>Padrão: a posição do espaço mundial não transformado.</i> |
