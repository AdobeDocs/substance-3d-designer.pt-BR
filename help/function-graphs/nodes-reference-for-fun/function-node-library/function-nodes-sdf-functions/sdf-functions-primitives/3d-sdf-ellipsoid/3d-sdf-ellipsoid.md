---
title: Elipsoide
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Primitiva > Elipsoide
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '120'
ht-degree: 3%
---

# Elipsoide

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de elipsoide](./3d-sdf-ellipsoid.png "elipsoide")

**Entrada:** Função SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Uma Função SDF para um elipsoide, que é uma forma arredondada de raio tridimensional ajustável.

</td>
</tr>
</table>

>[!INFO]
> 
> Para saber mais sobre conceitos e fluxos de trabalho que envolvem Funções SDF, acesse a página dedicada: [Trabalhando com Funções SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nome | Descrição |
| :--- | :--- |
| **Raio** *Precisão decimal 3* | O raio do elipsoide em X, Y e Z.<br><br><i>Padrão: (0,35, 0,35, 0,5)</i> |
| **Posição central** *Precisão decimal 3* | A posição do espaço global da tabela dinâmica do elipsoide.<br><br><i>Padrão: (0, 0, 0)</i> |
| **P** *Precisão decimal 3* | A posição transformada do espaço mundial. Use esta entrada para aplicar transformações adicionais usando os nós <b>Deslocamento P</b> e <b>Girar P</b>.<br><br><i>Padrão: a posição do espaço mundial não transformado.</i> |
