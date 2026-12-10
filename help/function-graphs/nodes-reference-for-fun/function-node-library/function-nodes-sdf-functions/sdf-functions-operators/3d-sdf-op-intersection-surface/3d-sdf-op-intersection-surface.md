---
title: Superfície de interseção
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Operador > Superfície de interseção
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '106'
ht-degree: 3%
---

# Superfície de interseção

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de superfície de interseção](./3d-sdf-op-intersection-surface.png "Superfície de interseção")

**Entrada:** Função SDF > Operador

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Retorna a superfície da parte de uma forma SDF base que é cruzada por outra forma SDF, com thickness ajustável.

</td>
</tr>
</table>

>[!INFO]
> 
> Para saber mais sobre conceitos e fluxos de trabalho que envolvem Funções SDF, acesse a página dedicada: [Trabalhando com Funções SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nome | Descrição |
| :--- | :--- |
| **SDF Base** *Precisão decimal* | A forma SDF na qual a superfície resultante se baseia. |
| **SDF de interseção** *Precisão decimal* | A forma SDF que faz interseção com a forma SDF base. |
| **Thickness** *Precisão decimal* | O thickness da superfície resultante.<br><br><i>Padrão: 0,02</i> |
