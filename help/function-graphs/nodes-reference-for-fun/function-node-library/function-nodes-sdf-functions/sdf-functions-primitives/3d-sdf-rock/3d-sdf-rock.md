---
title: Rock
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Primitiva > Rock
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 2%
---

# Rock

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de pedra](./3d-sdf-rock.png "Rock")

**Entrada:** Função SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Uma Função SDF para uma forma de rocha paramétrica e aleatória, construída com Funções SDF.

</td>
</tr>
</table>

>[!INFO]
> 
> Para saber mais sobre conceitos e fluxos de trabalho que envolvem Funções SDF, acesse a página dedicada: [Trabalhando com Funções SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nome | Descrição |
| :--- | :--- |
| <b>Máx. facetas</b> *Inteiro* | O número máximo de facetas da rocha (até 32).<br><br><i>Padrão: 8</i> |
| **Smoothness** *Precisão decimal* | O raio dos arcos arredondados aplicados às bordas da rocha.<br><br><i>Padrão: 0</i> |
| **Aleatoriedade** *Precisão decimal* | Treme a orientação e a distância das faces em relação ao centro.<br>Como resultado, valores maiores resultam em uma rocha menor.<br><br><i>Padrão: 0</i> |
| **Semente** *Precisão decimal* | Propagação do parâmetro <b>Aleatoriedade</b>.<br><br><i>Padrão: 0</i> |
| **Escala** *Precisão decimal* | Escala global da forma rochosa.<br>Aplicado após <b>Aleatoriedade</b> e antes de <b>Smoothness</b>.<br><br><i>Padrão: 0,5</i> |
| **Posição central** *Precisão decimal 3* | A posição do espaço global do pivô da rocha.<br><br><i>Padrão: (0, 0, 0,5)</i> |
| **P** *Precisão decimal 3* | A posição transformada do espaço mundial. Use esta entrada para aplicar transformações adicionais usando os nós <b>Deslocamento P</b> e <b>Girar P</b>.<br><i>Padrão: a posição do espaço mundial não transformado.</i> |
