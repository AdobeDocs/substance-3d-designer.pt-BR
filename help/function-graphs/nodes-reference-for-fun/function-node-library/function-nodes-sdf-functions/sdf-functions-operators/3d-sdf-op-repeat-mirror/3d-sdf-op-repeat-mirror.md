---
title: Repetir intervalo espelhado
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Operador > Intervalo de espelhamento de repetição
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '248'
ht-degree: 1%
---

# Repetir intervalo espelhado

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de repetição de intervalo espelhado](./3d-sdf-op-repeat-mirror.png "Repetição de intervalo espelhado")

**Entrada:** Função SDF > Operador

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Reflete e duplica uma forma SDF várias vezes em um espaçamento regular nos eixos X, Y e Z positivos ou negativos.<br>Sempre que este operador repete uma forma, ele também a espelha. Isso resulta visualmente em uma alternância entre a orientação original da forma e uma cópia invertida.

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
| **Valor +** *Inteiro3* | A quantidade de duplicações nos eixos X, Y, Z positivos.<br><br><i>Padrão: (2, 0, 0)</i> |
| **Valor -** *Inteiro3* | A quantidade de duplicações nos eixos X, Y, Z negativos.<br><br><i>Padrão: (2, 0, 0)</i> |
| **Espaçamento</b> *Precisão decimal 3* | O espaço de mundo entre cada duplicata.<br><br>O espaçamento é visualizado por um auxiliar cúbico, que é o tamanho do espaço entre as duplicatas nas direções X, Y e Z. O espaçamento começa na <b>Posição de origem** e é aumentado simetricamente a partir dela.<br><br><i>Padrão: (2, 2, 2)</i> |
| **Posição de origem** *Precisão decimal 3* | Define o centro da forma SDF que será duplicada.<br><br>A posição de origem é visualizada pela posição central do auxiliar cúbico.<br><br><i>Padrão: (0, 0, 0)</i> |
| **P** *Precisão decimal 3* | A posição transformada do espaço mundial. Use esta entrada para aplicar transformações adicionais usando os nós <b>Deslocamento P</b> e <b>Girar P</b>.<br><br><i>Padrão: a posição do espaço mundial não transformado.</i> |
