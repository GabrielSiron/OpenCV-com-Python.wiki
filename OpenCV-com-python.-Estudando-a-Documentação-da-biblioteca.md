# Lendo uma imagem

O objetivo aqui é aprender a usar as ferramentas iniciais da biblioteca OpenCV (biblioteca utilizada para desenvolver códigos com Visão Computacional). Vamos começar do básico, ler uma imagem estática. E, para isso, utilizaremos a função `imread()`.

## cv2.imread()

Essa função é usada para ler imagens. Ela recebe dois argumentos:

1. o diretório onde a imagem se encontra, que é o endereço onde sua imagem está alocada (algo como C:\Users\Downloads...).
2. o modo de leitura da imagem.

O segundo argumento é o mais complexo. Basicamente, existem três formas de ler uma imagem com `imread()`, e elas são:

* cv2.IMREAD_COLOR. Quando passado como argumento, qualquer transparência que sua imagem possua será perdida. A imagem é carregada em BGR (padrão de cor da biblioteca OpenCV). 
* cv2.IMREAD_GRAYSCALE. Carrega a imagem em escala de cinza.
* cv2.IMREAD_UNCHANGED. Carrega a imagem em BGR, mas conserva a transparência dos pixels (a imagem é carregada com um canal alfa, ou 'Alpha Channel').
