---
title: Exportar para MaterialX
description: Designer > Gráficos de composição de Substance > Exportar para MaterialX
source-git-commit: 6f3e9950e0e1c167d959d40cd07d9994c03c0f8a
workflow-type: tm+mt
source-wordcount: '1372'
ht-degree: 1%
---

# Exportar para MaterialX


<table style="border: 0;">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

O Designer pode exportar as saídas dos gráficos de Substance para arquivos MaterialX.

MaterialX é um padrão para descrever a aparência de uma superfície ou volume em um formato portátil e intercambiável, para ser consumido por renderizadores 3D para sombreamento.\
A aparência é definida por um gráfico com uma biblioteca padrão de nós que pode ser expandida.

Ele usa o formato [XML](../../learning-tutorials/essentials/glossary/glossary.md#x) e é compatível com vários aplicativos e renderizadores, incluindo Autodesk Maya, Pixar RenderMan e NVIDIA Omniverse.

Saiba mais: [Site oficial](https://materialx.org/)

</td>
<td width="25%" style="border: 0;" valign="top">

![Logotipo do MaterialX](export-materialx.resources/materialx-logo.png){width="256"}

</td>
</tr>
</table>


## Como exportar para o MaterialX

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

A exportação para o MaterialX é feita a partir da caixa de diálogo [Exportar saídas](../exporting-bitmaps/exporting-bitmaps.md#displaying-the-export-outputs-dialog).\
A guia `MaterialX` pode ser acessada diretamente de uma ação dedicada no Explorer.

As saídas de gráfico selecionadas serão incluídas no arquivo MaterialX exportado, desde que atendam a *todos* destes requisitos:

1. A saída está ativada
2. A saída é conectada a um nó no gráfico
3. A saída tem pelo menos um uso definido que está incluído na definição de material de destino
4. A saída fornece um valor para o qual o tipo tem suporte pelo seu uso na definição de material de destino

Os avisos são emitidos para saídas habilitadas que não atendem a esses requisitos. Passe o mouse sobre um aviso para saber mais sobre o problema.

Os requisitos 3 e 4 são explicados em mais pormenor na seção seguinte.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-export-explorer.png" alt="Opção de exportação de MaterialX no Explorer" />

</td>
</tr>
</table>

### Caixa de diálogo Exportar

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

A guia `MaterialX` da caixa de diálogo **Exportar saídas** permite configurar a exportação das saídas de gráfico selecionadas para um arquivo MaterialX.

As opções de exportação estão listadas abaixo.

A seção `Outputs` lista as saídas de gráfico, aninhadas em seu grupo.\
Cada saída é listada por seu identificador e qualquer saída que não atenda aos requisitos listados acima terá um ícone de aviso ao lado. Passe o mouse sobre o ícone para saber mais sobre o problema.

Se nenhuma saída estiver marcada ou se nenhuma saída atender aos requisitos, o botão `Export MaterialX` será desabilitado.

Da mesma forma que as guias `Textures` e `Batch textures`, as configurações são salvas no arquivo SBS que hospeda o gráfico, portanto, as opções de exportação são preservadas entre sessões e sistemas.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-export-dialog.png" alt="Caixa de diálogo de exportação do MaterialX" />

</td>
</tr>
</table>

| Opção | Descrição |
|:--|:--|
| **Arquivo MaterialX** | O caminho para o arquivo MaterialX a ser exportado.<br><br>O campo pode ser editado manualmente e gera um erro se o caminho for inválido e desabilitar o botão `Export MaterialX`.<br>A extensão `.mtlx` é adicionada automaticamente ao nome de arquivo. |
| **Pasta de mapas** | O nome da pasta para a qual os mapas de textura serão exportados.<br>Se for deixado em branco, ele receberá o nome do arquivo MaterialX por padrão.<br><br>Este caminho é *relativo* e oferece suporte aos seguintes operadores:<br>`/` para descer a hierarquia de pastas,<br>`../` para subir a hierarquia de pastas,<br>`.` para especificar o local atual.<br><br>Se o local especificado não existir, ele será criado automaticamente.<br>Um caminho inválido gera um erro e desabilita o botão `Export MaterialX`. |
| **Formato** | O formato de arquivo dos mapas de textura exportados. Selecione um formato que suporte a precisão necessária para a textura. |
| **Padrão** | O padrão usado para nomear os mapas de textura exportados.<br><br>As macros estão disponíveis clicando no botão de seta do campo.<br><br>O conjunto de macros `{usages}` anexa por padrão todos os usos de saída, separados por um sublinhado `_`.<br><br>O campo **Padrão** abaixo fornece uma visualização do nome de textura exportado sem extensão. Selecione uma saída para exibir a visualização do nome do arquivo. |

## Aderência à definição de material de destino

Para garantir a compatibilidade com o renderizador de destino, o arquivo MaterialX exportado deve definir as propriedades do material que seguem uma definição de material especificada.

Isso é aplicado verificando o seguinte para cada saída:

>[!INFO]
>
>Atualmente, o Designer *somente* oferece suporte a [OpenPBR](../../learning-tutorials/essentials/glossary/glossary.md#o) como uma definição de material para exportação de MaterialX.

### Usos

<table style="border: 0;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

[Os nós de saída](../nodes-reference-for-com/atomic-nodes/output/output.md) têm um atributo `Usages` que define a quais propriedades de material a saída deve ser conectada.

Para OpenPBR, os identificadores de uso dessas propriedades estão listados [aqui](../../interface/3d-view/material-properties/material-properties.md#openpbr).

Por exemplo, para uma saída ser conectada à propriedade &#39;anisotropia de aspereza de Specular&#39; de um material de OpenPBR, ela deve ter o uso `specularRoughnessAnisotropy`.

</td>
<td width="50%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-output-usages.png" alt="Usos de saída na caixa de diálogo de exportação de MaterialX" />

</td>
</tr>
</table>

Se uma saída tiver *vários* usos suportados, ela será conectada a todas as propriedades correspondentes no arquivo MaterialX exportado, desde que o tipo de seu valor seja compatível. (Veja abaixo)\
Se uma saída tiver *não* usos suportados, a saída estará totalmente ausente no arquivo MaterialX exportado.

Se várias saídas tiverem o uso *igual*, somente a *primeira* será conectada à propriedade correspondente no arquivo MaterialX exportado.\
A ordem das saídas é definida nas [propriedades do gráfico](../graph-parameters/graph-parameters.md#outputs).

### Tipos de valor

<table style="border: 0;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

O valor de uma saída é definido pelo nó ao qual ela está conectada.

O tipo deste valor deve ser *compatível* com o tipo de propriedades de material ao qual a saída está conectada.\
Para OpenPBR, esses tipos estão listados [aqui](../../interface/3d-view/material-properties/material-properties.md#openpbr).

Para imagens, os valores podem ser mapeados para estes tipos:
* Cor: `float3`, `vector3`
* Tons de Cinza: `float`

Para valores brutos (por exemplo, de um nó [Constante](../nodes-reference-for-com/node-library/values/constant.md)), o tipo é estritamente aplicado como está.

</td>
<td width="50%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-output-value-type.png" alt="Tipos de valor de saída na exportação de MaterialX" />
<i>Tipos de valores de saída na exportação de MaterialX: <code>Color</code> é mapeável para o tipo de Cor de base, <code>float</code> corresponde ao tipo de Metalidade, <code>Color</code> não pode ser mapeado para o tipo de aspereza do Specular e gera um aviso.</i>

</td>
</tr>
</table>


## Especificações técnicas

O Designer usa o MaterialX **versão 1.38**.

O material está definido na ramificação `surfaceshader` de um elemento raiz `surfacematerial`.

Essa ramificação usa um nó `SurfaceShader_ND_open_pbr_surface_surfaceshader` para descrever um material de OpenPBR.\
O deslocamento está definido em uma ramificação `displacementshader` dedicada do mesmo elemento raiz `surfacematerial`, [veja abaixo](#displacement).

+++ Exemplo de raiz de material de superfície

```
<surfacematerial name="Material" type="material">
  <input name="surfaceshader" type="surfaceshader" nodename="SurfaceShader_ND_open_pbr_surface_surfaceshader" />
  <input name="displacementshader" type="displacementshader" nodename="geometry_height_displacement" />
</surfacematerial>
```

+++

### Texturas e valores

As saídas do gráfico estão conectadas às entradas desse nó de acordo com seu [uso](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md#attributes). (Consulte [esta página](../../interface/3d-view/material-properties/material-properties.md#openpbr) para obter a lista de mapeamento entre usos e propriedades do material de OpenPBR.)

Se a saída do gráfico for fornecida com uma *textura*, essa entrada será conectada a um nó `UsdUVTexture` em um subgrafo `SurfaceShader_ND_open_pbr_surface_surfaceshader` que faça referência a essa textura.

+++ Exemplo de entrada de textura

```
<open_pbr_surface name="SurfaceShader_ND_open_pbr_surface_surfaceshader" type="surfaceshader" nodedef="ND_open_pbr_surface_surfaceshader">
  <input name="base_color" type="color3" output="rgb" nodename="base_color_ImageTexture" />
  <input name="base_metalness" type="float" output="r" nodename="base_metalness_ImageTexture" />
  <input name="geometry_coat_tangent" type="vector3" nodename="geometry_coat_tangent_tangentmap" />
  <input name="geometry_normal" type="vector3" nodename="geometry_normal_normalmap" />
  <input name="geometry_tangent" type="vector3" nodename="geometry_tangent_tangentmap" />
  <input name="specular_roughness" type="float" output="r" nodename="specular_roughness_ImageTexture" />
</open_pbr_surface>
```

+++

Se a saída do gráfico for fornecida com um *valor bruto*, essa entrada será fornecida diretamente com uma constante.

+++ Exemplo de entrada de valor

```
<open_pbr_surface name="SurfaceShader_ND_open_pbr_surface_surfaceshader" type="surfaceshader" nodedef="ND_open_pbr_surface_surfaceshader">
  <input name="base_metalness" type="float" value="0.65" />
  <input name="geometry_coat_normal" type="vector3" value="0.5, 0.5, 1" />
</open_pbr_surface>
```

+++

### Deslocamento

Se um gráfico tiver uma saída com o uso `height` e seu valor for uma *textura*, o &#39;Material&#39; `surfacematerial` usará sua entrada `displacementshader` para descrever o deslocamento.

Essa entrada está conectada a um nó `geometry_height_displacement` (definição: `ND_displacement_float`), que fornece as saídas **Height** (uso:`height`) e **escala de Height** (uso: `heightScale`) dos gráficos.
Essas saídas estão conectadas às entradas `displacement` e `scale` do nó, respectivamente.

+++ exemplo de entradas de deslocamento

```
<displacement name="geometry_height_displacement" type="displacementshader" nodedef="ND_displacement_float">
  <input name="displacement" type="float" nodename="geometry_height_subtract" />
  <input name="scale" type="float" value="2.5" />
</displacement>
```

+++

A entrada `displacement` (textura de height) está conectada a um nó `geometry_height_subtract` (definição: `ND_subtract_float`), que subtrai a saída do gráfico **nível de Height** (uso:`heightLevel`) para a textura de height.
Se uma saída com esse uso não estiver presente no gráfico, o valor padrão de 0,5 será usado.

+++ Exemplo de subtração de height

```
<subtract name="geometry_height_subtract" type="float" nodedef="ND_subtract_float">
  <input name="in1" type="float" output="r" nodename="geometry_height_ImageTexture" />
  <input name="in2" type="float" value="0.5" />
</subtract>
```

+++

>[!INFO]
> 
> Desde que o gráfico apresente uma saída &#39;Height&#39;, a ramificação `displacementshader` estará presente no arquivo MaterialX.
> 
> Entretanto, as saídas &#39;escala do Height&#39; e &#39;nível do Height&#39; são *desnecessárias* para o deslocamento ser exportado.\
> Os valores padrão de 1.0 e 0.5, respectivamente, serão usados nesses casos:
>
> * O gráfico não tem saídas com um uso de `heightScale` / `heightLevel`.
> * O gráfico tem saídas com os usos esperados, mas seu valor é uma *textura*, que não tem suporte no momento.

Aqui está um exemplo de saídas de gráfico que definem explicitamente as configurações de deslocamento pelos usos `height`, `heightScale` e `heightLevel`:

![materialx-export-height-outputs.png](export-materialx.resources/materialx-export-height-outputs.png){align="center" width="80%" zoomable="yes"}\
*Observe que o uso de `heightScale` está configurado na saída &#39;Escala de Heights&#39;.*

### Gerenciamento de cores

Para garantir a consistência visual entre os renderizadores, os arquivos MaterialX exportados pelo Designer definem espaços de cores para texturas e valores.

#### Espaço de cores de trabalho

É definido no cabeçalho e é usado para todas as entradas que não especificam um espaço de cores explícito.

```
<materialx version="1.38" colorspace="lin_rec709_scene">
```

#### Espaços de cores para texturas e valores

Na maioria dos casos, as entradas definirão um atributo `colorspace` para especificar o espaço de cores do valor ou da textura.\
Este atributo substitui o espaço de cores de trabalho definido no cabeçalho.

No **textura**, ele é definido no nível de entrada `UsdUVTexture` ao lado do caminho do arquivo.

```
# Base color
<UsdUVTexture name="base_color_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
  <input name="file" type="filename" value="openPBRCoat/baseColor.tif" colorspace="srgb_rec709_scene" />
  <input name="st" type="vector2" nodename="base_color_PrimvarReader" />
(...)
# Metalness
<UsdUVTexture name="base_metalness_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
      <input name="file" type="filename" value="openPBRCoat/metalness_metallic.tif" colorspace="raw" />
      <input name="st" type="vector2" nodename="base_metalness_PrimvarReader" />
    </UsdUVTexture>
```

Para **valores**, ele é definido no nível de entrada `surfaceshader` ao lado do valor constante e somente para *cores renderizadas*. (Ou seja, o espaço de cores `raw` foi omitido.)

```
<open_pbr_surface name="Surface" type="surfaceshader">
  <input name="base_color" type="color3" value="0.2, 0.35, 0.6" colorspace="srgb_rec709_scene" />
  <input name="base_metalness" type="float" value="0.65" />
```

#### Espaços de cores e sistemas de gerenciamento de cores

Há dois espaços de cores principais usados para texturas e valores, dependendo se eles representam *dados brutos* (por exemplo, normal, rugosidade, metalidade) ou *cores renderizadas* (por exemplo, cor de base, cor de emissão).\
Embora `raw` seja sempre usado para dados brutos, o espaço de cores para cores renderizadas depende do sistema de gerenciamento de cores (CMS) usado no Designer.

Resumo dos espaços de cores usados nos arquivos MaterialX exportados:

| CMS | Espaço de cores de trabalho | Entradas de dados | Entradas de cor |
|:--|:--|:--|:--|
| **Herdado** | `lin_rec709_scene` | `raw` | `srgb_rec709_scene` |
| **OCIO** | Do arquivo de configuração | `raw` | Do arquivo de configuração |
