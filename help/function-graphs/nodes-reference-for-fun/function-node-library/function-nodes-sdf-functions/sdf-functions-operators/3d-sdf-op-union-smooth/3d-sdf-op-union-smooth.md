---
title: União suave
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Operador > União suave
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '103'
ht-degree: 3%
---

# União suave

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de união suave](./3d-sdf-op-union-smooth.png "União suave")

**Entrada:** Função SDF > Operador

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Retorna os volumes adicionados de duas formas SDF, com suavização ajustável das bordas de sua interseção.

</td>
</tr>
</table>

>[!INFO]
> 
> Para saber mais sobre conceitos e fluxos de trabalho que envolvem Funções SDF, acesse a página dedicada: [Trabalhando com Funções SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nome | Descrição |
| :--- | :--- |
| <b>SDF 1</b> *Precisão decimal* | A primeira forma SDF. |
| <b>SDF 2</b> *Precisão decimal* | A segunda forma SDF. |
| **Smoothness** *Precisão decimal* | O raio de suavização, começando pelas bordas da interseção.<br><br><i>Padrão: 0</i><br><br><i>Observação:</i> bordas sólidas podem aparecer onde os raios de suavização se cruzam. |
