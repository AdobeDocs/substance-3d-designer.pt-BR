---
title: Cone limitado
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Primitiva > Cone arrematado
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '145'
ht-degree: 2%
---

# Cone limitado

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de cone limitado](./3d-sdf-capped-cone.png "Cone limitado")

**Entrada:** Função SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Uma Função SDF para um cone com tampa de raios de base e superiores ajustáveis.

</td>
</tr>
</table>

>[!INFO]
> 
> Para saber mais sobre conceitos e fluxos de trabalho que envolvem Funções SDF, acesse a página dedicada: [Trabalhando com Funções SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nome | Descrição |
| :--- | :--- |
| **Base do raio** *Precisão decimal* | O raio da base do cone limitado.<br><br><i>Padrão: 0,5</i> |
| **Raio superior** *Precisão decimal* | O raio da parte superior do cone limitado.<br><br><i>Padrão: 0,2</i> |
| **Height** *Precisão decimal* | O height Z-up do cone limitado de sua base.<br><br><i>Padrão: 1</i> |
| **Posição central** *Precisão decimal 3* | A posição do espaço global da tabela dinâmica do cone limitado.<br><br><i>Padrão: (0, 0, 0)</i> |
| **P** *Precisão decimal 3* | A posição transformada do espaço mundial. Use esta entrada para aplicar transformações adicionais usando os nós <b>Deslocamento P</b> e <b>Girar P</b>.<br><br><i>Padrão: a posição do espaço mundial não transformado.</i> |
