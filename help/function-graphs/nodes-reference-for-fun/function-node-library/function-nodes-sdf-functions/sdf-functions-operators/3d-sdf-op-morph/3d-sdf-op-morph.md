---
title: Morph
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Operador > Morph
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '104'
ht-degree: 3%
---

# Morph

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de metamorfose](./3d-sdf-op-morph.png "Metamorfose")

**Entrada:** Função SDF > Operador

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Retorna a interpolação linear entre uma forma SDF de base e uma forma SDF de destino de acordo com um fator de mistura ajustável.

</td>
</tr>
</table>

>[!INFO]
> 
> Para saber mais sobre conceitos e fluxos de trabalho que envolvem Funções SDF, acesse a página dedicada: [Trabalhando com Funções SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nome | Descrição |
| :--- | :--- |
| **SDF Base** *Precisão decimal* | A forma SDF base. |
| **SDF de Destino** *Precisão decimal* | A forma SDF de destino. |
| **Fator de combinação** *Precisão decimal* | O fator de mistura usado para combinar as formas de entrada, onde 0 é a forma de base e 1 a forma de destino. |
