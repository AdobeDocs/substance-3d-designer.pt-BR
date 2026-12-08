---
title: Simetria
description: Designer > Gráficos de composição de Substance > Referência de nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Operador > Simetria
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '184'
ht-degree: 3%
---

# Simetria

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de Simetria](./3d-sdf-op-symmetry.png "Simetria")

**Entrada:** Função SDF > Operador

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Inverte e duplica uma forma SDF em um plano espelhado e, em seguida, retorna a união da forma SDF base e sua(s) duplicata(s).<br>A Simetria pode ser aplicada em qualquer eixo simultaneamente.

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
| **Posição do plano espelho** *Precisão decimal 3* | A posição do espaço global do centro do plano do espelho.<br>Esta posição é compartilhada por todos os planos espelhados se a simetria for aplicada em vários eixos.<br><br><i>Padrão: (0, 0, 0)</i> |
| **Eixo do espelho** *Inteiro3* | Define os eixos do espelho desejados.<br><br>Por exemplo, (1, 0, 0) aplicará simetria no eixo X.<br><br><i>Padrão: (1, 0, 0)</i> |
| **Virar eixo** *Inteiro3* | Define quais eixos devem ser invertidos.<br><br>Por exemplo, (1, 0, 0) inverterá a direção da simetria no eixo X.<br><br><i>Padrão: (0, 0, 0)</i> |
| **Pré-deslocamento** *Precisão decimal 3* | O deslocamento nos eixos X, Y, Z aplicados à forma antes da aplicação do operador de simetria. |
