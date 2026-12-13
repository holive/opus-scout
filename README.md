# Opus Scout

[Abra o visualizador](https://holive.github.io/opus-scout/)

Explore um modelo 3D em clay, ajuste a câmera e exporte os enquadramentos. A página abre vazia.

1. Escolha um arquivo GLB 2.0 de até 100 MB, com a geometria incorporada e sem compressão de malha. No Blender, use **Arquivo → Exportar → glTF 2.0 → glTF Binary (.glb)**.
2. Arraste para orbitar. Clique duas vezes em uma superfície para focar. Ajuste lente, altura e proporção.
3. Salve os ângulos desejados e use **Exportar câmeras** antes de fechar a página.
4. Para retomar, abra o mesmo GLB e importe o JSON das câmeras.

A geometria é lida no navegador. O aplicativo não envia o modelo a um servidor nem guarda a seleção entre sessões. O carregamento da página é servido pelo GitHub Pages. Use um navegador moderno com WebGL 2 e aceleração gráfica.

Este repositório contém a versão estática e os avisos de licença das bibliotecas estão incluídos no HTML.
