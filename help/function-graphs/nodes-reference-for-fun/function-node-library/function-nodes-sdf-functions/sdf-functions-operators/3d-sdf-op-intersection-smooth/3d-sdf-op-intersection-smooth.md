---
title: Interseção suave
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Operador > Suavização de interseção
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '116'
ht-degree: 3%
---

# Interseção suave

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de interseção suave](./3d-sdf-op-intersection-smooth.png "Interseção suave")

**Entrada:** Função SDF > Operador

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Retorna o volume comum a duas formas SDF, ou seja, o volume criado onde duas formas se sobrepõem, com a suavização ajustável das bordas de sua interseção.

</td>
</tr>
</table>

>[!INFO]
> 
> Para saber mais sobre conceitos e fluxos de trabalho que envolvem Funções SDF, acesse a página dedicada: [Trabalhando com Funções SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nome | Descrição |
| :--- | :--- |
| **SDF 1** *Precisão decimal* | A primeira forma SDF. |
| **SDF 2** *Precisão decimal* | A segunda forma SDF. |
| **Smoothness** *Precisão decimal* | O smoothness das bordas na interseção das duas formas SDF.<br><br><i>Observação:</i> bordas sólidas podem aparecer onde os raios de suavização se cruzam.<br><br><i>Padrão: 0</i> |
