---
title: Exportar para MaterialX
description: Designer > Gráficos de composição de Substance > Exportar para MaterialX
source-git-commit: 9df21860b983579a237f73a2de3cf3cec43f02e5
workflow-type: tm+mt
source-wordcount: '1243'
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

O material é definido usando um &#39;Material&#39; `surfacematerial` com uma &#39;Superfície&#39; `surfaceshader` como entrada.\
Esse sombreador tem um `SurfaceGraph` dedicado como entrada, que contém as saídas exportadas.

### Texturas e valores

Para cada saída de gráfico, um `input` é adicionado ao `surfaceshader` e digitado de acordo com a propriedade material.

Se a saída do gráfico for fornecida com uma *textura*, essa entrada será conectada a um nó `UsdUVTexture` em um subgrafo `SurfaceShader_ND_open_pbr_surface_surfaceshader` que faça referência a essa textura.

+++ Exemplo de entrada de textura

```
<open_pbr_surface name="Surface" type="surfaceshader">
    <input name="base_color" type="color3" output="base_color_rgb" nodegraph="SurfaceShader_ND_open_pbr_surface_surfaceshader" />
</open_pbr_surface>
<nodegraph name="SurfaceShader_ND_open_pbr_surface_surfaceshader">
<UsdUVTexture name="base_color_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
    <input name="file" type="filename" value="openpbr_coat/baseColor.png" />
    <input name="st" type="vector2" nodename="base_color_PrimvarReader" />
</UsdUVTexture>
<geompropvalue name="base_color_PrimvarReader" type="vector2" nodedef="ND_geompropvalue_vector2">
    <input name="geomprop" type="string" value="st" />
</geompropvalue>
<output name="base_color_rgb" type="color3" output="rgb" nodename="base_color_ImageTexture" />
```

+++

Se a saída do gráfico for fornecida com um *valor bruto*, essa entrada será fornecida diretamente com uma constante.

+++ Exemplo de entrada de valor

```
<open_pbr_surface name="Surface" type="surfaceshader">
    <input name="base_metalness" type="float" value="0.65" />
</open_pbr_surface>
```

+++

### Deslocamento

Se um gráfico tiver uma saída com o uso `height` e seu valor for uma *textura*, o &#39;Material&#39; `surfacematerial` terá uma entrada adicional de &#39;Geometria&#39; `displacementshader`.\
Esse sombreador tem um `DisplacementGraph` dedicado como entrada, que contém as saídas exportadas com o uso `height`.

+++ Exemplo de DisplacementGraph

```
  <displacement name="Geometry" type="displacementshader" nodedef="ND_displacement_float">
    <input name="displacement" type="float" output="displacement_out" nodegraph="DisplacementGraph" />
  </displacement>
  <nodegraph name="DisplacementGraph">
    <subtract name="geometry_height_subtract" type="float" nodedef="ND_subtract_float">
      <input name="in2" type="float" value="0.5" />
      <input name="in1" type="float" output="r" nodename="geometry_height_ImageTexture" />
    </subtract>
    <UsdUVTexture name="geometry_height_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
      <input name="file" type="filename" value="openpbr_coat/height.png" />
      <input name="st" type="vector2" nodename="geometry_height_Place2d" />
    </UsdUVTexture>
    <place2d name="geometry_height_Place2d" type="vector2" nodedef="ND_place2d_vector2">
      <input name="offset" type="vector2" value="0, 0" />
      <input name="pivot" type="vector2" value="0, 0" />
      <input name="rotate" type="float" value="0" />
      <input name="scale" type="vector2" value="1, 1" />
      <input name="texcoord" type="vector2" nodename="geometry_height_PrimvarReader" />
    </place2d>
    <texcoord name="geometry_height_PrimvarReader" type="vector2" nodedef="ND_texcoord_vector2" />
    <output name="displacement_out" type="float" nodename="geometry_height_subtract" />
  </nodegraph>
```

+++

>[!NOTE]
>
>A propriedade `Height scale` do material, usada para controlar a força do efeito deslocamento, não é exportada atualmente para MaterialX, consulte [Limitações](#limitations) abaixo.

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


### Limitações

**Escala de Height**

Se um gráfico definir uma saída com o uso de `heightScale`, o Designer não poderá exportar esse valor para a entrada `scale` de &#39;Geometry&#39; `displacementshader`.\
Portanto, por enquanto, esse valor deve ser definido manualmente no arquivo ou no editor de gráfico MaterialX que consome o arquivo.
