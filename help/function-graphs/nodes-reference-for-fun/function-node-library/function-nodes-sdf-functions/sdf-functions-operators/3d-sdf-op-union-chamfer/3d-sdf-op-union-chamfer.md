---
title: Camiseta da União
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Operador > chanfro de união
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '103'
ht-degree: 3%
---

# Camiseta da União

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de chanfro de união](./3d-sdf-op-union-chamfer.png "chanfro de união")

**Entrada:** Função SDF > Operador

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Retorna os volumes adicionados de duas formas SDF, com um volume adicional de raio ajustável ao longo das bordas de sua interseção.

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
| **Raio** *Precisão decimal* | O raio do volume adicionado ao longo das bordas da interseção de formas.<br><br><i>Padrão: 0</i> |
