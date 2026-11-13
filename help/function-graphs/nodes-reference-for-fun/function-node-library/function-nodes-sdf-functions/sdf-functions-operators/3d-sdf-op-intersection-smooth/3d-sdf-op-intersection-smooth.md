---
title: Interseção suave
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Operador > Suavização de interseção
source-git-commit: 3f5ca55e459e04f5b81755565c6f674dbc3c845c
workflow-type: tm+mt
source-wordcount: '114'
ht-degree: 1%
---

# Interseção suave

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![Ícone de interseção suave](./3d-sdf-op-intersection-smooth.png "Interseção suave")

<b>Entrada:</b> Função SDF > Operador

</td>
<td width="100.00%" style="border: 0;" valign="top">

## Descrição

Retorna o volume comum a duas formas SDF, ou seja, o volume criado onde duas formas se sobrepõem, com a suavização ajustável das bordas de sua interseção.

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
| <b>SDF 1</b> *Precisão decimal* | A primeira forma SDF. |
| <b>SDF 2</b> *Precisão decimal* | A segunda forma SDF. |
| <b>Smoothness</b> *Precisão decimal* | O smoothness das bordas na interseção das duas formas SDF.<br><br><i>Observação:</i> bordas sólidas podem aparecer onde os raios de suavização se cruzam.<br><br><i>Padrão: 0</i> |
