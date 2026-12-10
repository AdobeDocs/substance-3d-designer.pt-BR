---
title: Toro limitado
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Primitiva > Toro limitado
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '236'
ht-degree: 1%
---

# Toro limitado

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de toro limitado](./3d-sdf-capped-torus.png "Toro limitado")

**Entrada:** Função SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Uma Função SDF para um toro arremate, onde a varredura do círculo menor ao longo de um círculo maior pode ser arrematada em um ângulo.<br>Ambos os círculos têm raios ajustáveis.

</td>
</tr>
</table>

>[!INFO]
> 
> Para saber mais sobre conceitos e fluxos de trabalho que envolvem Funções SDF, acesse a página dedicada: [Trabalhando com Funções SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nome | Descrição |
| :--- | :--- |
| **Raio principal** *Precisão decimal* | O raio do círculo principal ao longo do qual o círculo secundário é varrido para formar a superfície do toro.<br><br><i>Padrão: 0,5</i> |
| **Raio menor** *Precisão decimal* | O raio do círculo secundário sendo varrido ao longo do círculo principal para formar a superfície do toro.<br><br><i>Padrão: 0.2</i> |
| **Ângulo** *Precisão decimal* | O ângulo central, por sua vez, que define o arco de recorte do círculo principal ao longo do qual o círculo secundário não será varrido.<br><br><i>Padrão: 0,75</i> |
| **Deslocamento do ângulo** *Precisão decimal* | O deslocamento, ao longo do raio principal, do arco de aparagem ao longo do qual o círculo secundário não será varrido.<br><br><i>Padrão: 0</i> |
| **Simétrico** *Booleano* | Controla se o arco de aparo deve ser desenhado em uma ou duas direções.<br><br><i>Padrão: Verdadeiro</i> |
| **Posição central** *Precisão decimal 3* | A posição do espaço global da tabela dinâmica do toro limitado.<br><br><i>Padrão: (0, 0, 0,5)</i> |
| **P** *Precisão decimal 3* | A posição transformada do espaço mundial. Use esta entrada para aplicar transformações adicionais usando os nós <b>Deslocamento P</b> e <b>Girar P</b>.<br><br><i>Padrão: a posição do espaço mundial não transformado.</i> |
