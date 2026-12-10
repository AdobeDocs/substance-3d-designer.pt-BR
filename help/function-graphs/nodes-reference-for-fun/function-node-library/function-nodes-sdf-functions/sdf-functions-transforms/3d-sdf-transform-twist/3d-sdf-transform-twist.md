---
title: Torção (inexata)
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Transformo > Torção (inexato)
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '175'
ht-degree: 2%
---

# Torção (inexata)

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de torção (inexato)](./3d-sdf-transform-twist.png "Torção (inexato)")

**Em:** Função SDF > Transformar

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Gire uma forma SDF ao redor de seu eixo Z local entre um ponto inicial e final, em um ângulo ajustável.<br><br><i>Observação:</i>como esta função de transformação é inexata, artefatos podem aparecer ao renderizá-la.

</td>
</tr>
</table>

>[!INFO]
> 
> Para saber mais sobre conceitos e fluxos de trabalho que envolvem Funções SDF, acesse a página dedicada: [Trabalhando com Funções SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nome | Descrição |
| :--- | :--- |
| **SDF** *Precisão decimal* | A forma SDF de entrada. |
| **Ângulo** *Precisão decimal* | Ângulo, em rotações, da rotação aplicada no fim da torção. |
| **Iniciar** *Precisão decimal* | A posição mundial no eixo Z onde a torção começa. Todo o volume embaixo não está torcido. |
| **Fim** *Precisão decimal* | A posição mundial no eixo Z onde a torção termina. Todo o volume acima é girado uniformemente no ângulo especificado. |
| **P** *Precisão decimal 3* | A posição transformada do espaço mundial. Use esta entrada para aplicar transformações adicionais usando os nós <b>Deslocamento P</b> e <b>Girar P</b>.<br><br><i>Padrão: a posição do espaço mundial não transformado.</i> |
