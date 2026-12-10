---
title: Virar
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Transformo > Virar
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '121'
ht-degree: 4%
---

# Virar

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Inverter ícone](./3d-sdf-transform-flip.png "Inverter")

**Em:** Função SDF > Transformar

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Aplica um transformo espelhado à forma SDF de entrada.<br>Basicamente, executa uma escala negativa nos eixos selecionados.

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
| **Eixo do espelho** *Inteiro3* | Use um Integer3 para definir o eixo do espelho desejado.<br>Por exemplo: (1, 0, 0) espelhará o eixo X.<br><br><i>Padrão: (1, 0, 0)</i> |
| **P** *Precisão decimal 3* | A posição transformada do espaço mundial. Use esta entrada para aplicar transformações adicionais usando os nós <b>Deslocamento P</b> e <b>Girar P</b>.<br><br><i>Padrão: a posição do espaço mundial não transformado.</i> |
