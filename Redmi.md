index.html
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
        <title>Editor 2D de Arquitetura</title>
            <style>
                    body { margin: 0; overflow: hidden; font-family: sans-serif; }
                            #canvas-container { width: 100vw; height: 100vh; background: #f0f0f0; }
                                </style>
                                </head>
                                <body>
                                    <div id="canvas-container"></div>
                                        <script src="https://cdnjs.cloudflare.com/ajax/libs/konva/9.3.6/konva.min.js"></script>
                                            <script>
                                                    // Inicializa o palco Konva
                                                            const stage = new Konva.Stage({
                                                                        container: 'canvas-container',
                                                                                    width: window.innerWidth,
                                                                                                height: window.innerHeight
                                                                                                        });

                                                                                                                const layer = new Konva.Layer();
                                                                                                                        stage.add(layer);

                                                                                                                                // Desenha uma parede de teste
                                                                                                                                        const wall = new Konva.Line({
                                                                                                                                                    points: [100, 100, 400, 100],
                                                                                                                                                                stroke: '#333',
                                                                                                                                                                            strokeWidth: 12,
                                                                                                                                                                                        lineCap: 'round'
                                                                                                                                                                                                });
                                                                                                                                                                                                        layer.add(wall);
                                                                                                                                                                                                                layer.batchDraw();

                                                                                                                                                                                                                        // Ajusta o tamanho se a tela mudar
                                                                                                                                                                                                                                window.addEventListener('resize', () => {
                                                                                                                                                                                                                                            stage.width(window.innerWidth);
                                                                                                                                                                                                                                                        stage.height(window.innerHeight);
                                                                                                                                                                                                                                                                });
                                                                                                                                                                                                                                                                    </script>
                                                                                                                                                                                                                                                                    </body>
                                                                                                                                                                                                                                                                    </html>

                                                                                                                                                                                                                                                                    



