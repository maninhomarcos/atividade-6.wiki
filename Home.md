## O objetivo desse tutorial é fazer um efeito de acender e apagar lâmpada usando alteração de source pelo Java Script

1. etapa
criar um documento html
<html lang="pt-br">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<link rel="stylesheet" href="style.css">

<title>Acendendo Led</title>

</head>

<body>

<h1>Acendendo uma lampada com JavaSript</h1>

<h2>O que o JavaScript pode fazer?</h2>

<p>JavaScript pode mudar um atributo HTML.</p>

<p>Nesse caso JavaScript muda o valor de src (source) atributo de uma imagem.</p>

<button onclick="mudaIMG('acesa.png')">Acender</button>

<img id="myImage" src="apagada.png">

<button onclick="mudaIMG('apagada.png')">Apagar</button>

<script src="script.js"></script>

</body>

</html>`

_não esquecer de linkar o java_
<script src="script.js"></script>

2. etapa
Adicionar os arquivos de imagens a pasta dos arquivos que esta aberta em seu vscode

3. etapa
Criar o arquivo Java Script com o seguinte código : function mudaIMG(img){ document.getElementById('myImage').src=img; }
