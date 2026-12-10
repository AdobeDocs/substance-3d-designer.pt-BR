---
title: Cilindro 2 pontos
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Primitiva > Cilindro 2 pontos
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '135'
ht-degree: 2%
---

# Cilindro 2 pontos

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de 2 pontos do cilindro](./3d-sdf-cylinder-2-points.png "Cilindro 2 pontos")

**Entrada:** Função SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Uma Função SDF para um cilindro de raio ajustável definido pelas posições de seus discos inicial e final.

</td>
</tr>
</table>

>[!INFO]
> 
> Para saber mais sobre conceitos e fluxos de trabalho que envolvem Funções SDF, acesse a página dedicada: [Trabalhando com Funções SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nome | Descrição |
| :--- | :--- |
| **Iniciar** *Precisão decimal 3* | A posição do disco de início do cilindro.<br><br><i>Padrão: (0, 0, 0)</i> |
| **Fim** *Precisão decimal 3* | A posição do disco final do cilindro.<br><br><i>Padrão: (0, 0, 1)</i> |
| **Raio** *Precisão decimal* | O raio do cilindro.<br><br><i>Padrão: 0,25</i> |
| **P** *Precisão decimal 3* | A posição transformada do espaço mundial. Use esta entrada para aplicar transformações adicionais usando os nós <b>Deslocamento P</b> e <b>Girar P</b>.<br><br><i>Padrão: a posição do espaço mundial não transformado.</i> |
