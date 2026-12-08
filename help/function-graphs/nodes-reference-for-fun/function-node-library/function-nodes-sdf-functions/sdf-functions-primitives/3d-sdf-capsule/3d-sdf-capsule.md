---
title: Cápsula
description: Designer > Gráficos de composição de Substance > Referência dos nós para gráficos de composição de Substance > Biblioteca de nós > Função SDF > Primitivo > Cápsula
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 3%
---

# Cápsula

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ícone de cápsula](./3d-sdf-capsule.png "Cápsula")

**Entrada:** Função SDF > Primitiva

</td>
<td width="70%" style="border: 0;" valign="top">

## Descrição

Uma Função SDF para uma cápsula de comprimento e raio ajustáveis.<br>A cápsula é o resultado de unir duas esferas.

</td>
</tr>
</table>

>[!INFO]
> 
> Para saber mais sobre conceitos e fluxos de trabalho que envolvem Funções SDF, acesse a página dedicada: [Trabalhando com Funções SDF](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Entradas

| Nome | Descrição |
| :--- | :--- |
| **Iniciar** *Precisão decimal 3* | A posição da esfera inicial.<br><br><i>Padrão: (0, 0, 0)</i> |
| **Fim** *Precisão decimal 3* | A posição da esfera final.<br><br><i>Padrão: (0, 0, 1)</i> |
| **Raio** *Precisão decimal* | O raio das esferas inicial e final.<br><br><i>Padrão: 0,25</i> |
| <b>Iniciar/terminar na ponta</b> *Booleano* | Controla se as posições <b>Início</b> e <b>Fim</b> devem estar nas extremidades das esferas.<br>Ou seja, controla se o height da cápsula deve incluir o raio das esferas.<br><br><i>Padrão: falso</i> |
| **Posição central** *Precisão decimal 3* | A posição do espaço global da tabela dinâmica da cápsula.<br><br><i>Padrão: (0, 0, 0)</i> |
| **P** *Precisão decimal 3* | A posição transformada do espaço mundial. Use esta entrada para aplicar transformações adicionais usando os nós <b>Deslocamento P</b> e <b>Girar P</b>.<br><br><i>Padrão: a posição do espaço mundial não transformado.</i> |
