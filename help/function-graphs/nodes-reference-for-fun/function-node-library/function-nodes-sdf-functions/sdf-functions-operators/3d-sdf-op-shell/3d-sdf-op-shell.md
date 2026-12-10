---
title: Concha
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Operador > Shell
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '86'
ht-degree: 6%
---

# Concha

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de shell](./3d-sdf-op-shell.png "Shell")

**Entrada:** Função SDF > Operador

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Torna uma forma SDF oca, com thickness ajustável para o envelope resultante.

</td>
</tr>
</table>

>[!INFO]
> 
> Para saber mais sobre conceitos e fluxos de trabalho que envolvem Funções SDF, acesse a página dedicada: [Trabalhando com Funções SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nome | Descrição |
| :-- | :-- |
| **SDF** *Precisão decimal* | A forma SDF de entrada. |
| **Thickness** *Precisão decimal* | O thickness da concha, aplicado para dentro e para fora.<br>O shell é arredondado quando o thickness é aumentado.<br><br><i>Padrão: 0.02</i> |
