---
title: Plano
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Primitiva > Plano
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '156'
ht-degree: 3%
---

# Plano

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de plano](./3d-sdf-plane.png "Plano")

**Entrada:** Função SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Uma Função SDF para um plano de orientação, posição e tamanho ajustáveis.

</td>
</tr>
</table>

>[!INFO]
> 
> Para saber mais sobre conceitos e fluxos de trabalho que envolvem Funções SDF, acesse a página dedicada: [Trabalhando com Funções SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nome | Descrição |
| :--- | :--- |
| **Normal** *Precisão decimal 3* | O vetor normal do plano do espaço de mundo, que controla sua orientação.<br>O vetor está normalizado.<br><br><i>Padrão: (0, 0, 1)</i> |
| **Tamanho** *Precisão decimal 2* | O tamanho do plano em X e Y.<br><br><i>Padrão: (1, 1)</i> |
| **Thickness** *Precisão decimal* | O thickness do plano, aplicado em todas as direções.<br>O plano é arredondado quando o thickness é aumentado.<br><br><i>Padrão: 0</i> |
| **Posição central** *Precisão decimal 3* | A posição do espaço global da tabela dinâmica do plano.<br><br><i>Padrão: (0, 0, 0)</i> |
| **P** *Precisão decimal 3* | A posição transformada do espaço mundial. Use esta entrada para aplicar transformações adicionais usando os nós <b>Deslocamento P</b> e <b>Girar P</b>.<br><br><i>Padrão: a posição do espaço mundial não transformado.</i> |
