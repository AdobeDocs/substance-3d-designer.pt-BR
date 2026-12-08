---
title: 'Subtração suave '
description: 'Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Operador > Suavização de subtração '
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '118'
ht-degree: 3%
---

# Subtração suave

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone suave de subtração](./3d-sdf-op-subtraction-smooth.png "Subtração suave ")

**Entrada:** Função SDF > Operador

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Subtrai o volume da forma SDF 1 da forma SDF 2, com suavização ajustável aplicada na interseção dos dois.

</td>
</tr>
</table>

>[!INFO]
> 
> Para saber mais sobre conceitos e fluxos de trabalho que envolvem Funções SDF, acesse a página dedicada: [Trabalhando com Funções SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nome | Descrição |
| :--- | :--- |
| <b>SDF 1</b> *Precisão decimal* | A forma SDF sendo subtraída de. |
| <b>SDF 2</b> *Precisão decimal* | A forma SDF que está sendo subtraída da forma SDF 1. |
| **Smoothness** *Precisão decimal* | A suavização aplicada na interseção das duas formas.<br><br><i>Observação:</i> bordas sólidas podem aparecer onde os raios de suavização se cruzam. |
