---
title: Prismo hexagonal
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Primitivo > Prisma hexagonal
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '159'
ht-degree: 2%
---

# Prismo hexagonal

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de prisma hexagonal](./3d-sdf-hexagonal-prism.png "Prisma hexagonal")

**Entrada:** Função SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Uma Função SDF para um prisma de 6 lados de height ajustável, raio e arredondamento de bordas.

</td>
</tr>
</table>

>[!INFO]
> 
> Para saber mais sobre conceitos e fluxos de trabalho que envolvem Funções SDF, acesse a página dedicada: [Trabalhando com Funções SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nome | Descrição |
| :--- | :--- |
| **Height** *Precisão decimal* | O height Z-up do prisma hexagonal de sua base.<br><br><i>Padrão: 1</i> |
| **Raio** *Precisão decimal* | O raio do prisma hexagonal.<br><br><i>Padrão: 0,5</i> |
| **Arredondamento** *Precisão decimal* | O raio dos arcos arredondados aplicados às bordas do prisma hexagonal.<br><br><i>Observação:</i> bordas sólidas podem aparecer onde os raios de arredondamento se cruzam.<br><br><i>Padrão: 0</i> |
| **Posição central** *Precisão decimal 3* | A posição do espaço global da tabela dinâmica do prisma hexagonal.<br><br><i>Padrão: (0, 0, 0)</i> |
| **P** *Precisão decimal 3* | A posição transformada do espaço mundial. Use esta entrada para aplicar transformações adicionais usando os nós <b>Deslocamento P</b> e <b>Girar P</b>.<br><br><i>Padrão: a posição do espaço mundial não transformado.</i> |
