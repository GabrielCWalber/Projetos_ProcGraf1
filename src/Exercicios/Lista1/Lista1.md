# Exercícios teóricos da lista 1

### 1\. O que é a GLSL? Quais os dois tipos de shaders são obrigatórios no pipeline programável da versão atual que trabalhamos em aula e o que eles processam?

- GLSL é a linguagem para Shaders da OpenGL (OpenGL Shading Language). Ela é similar a C, e é usada para escrever os shaders para OpenGL.
- O vertex shader e o fragment shader são os shaders necessários no pipeline gráfico da versão de OpenGL usada. O vertex shader, que processa a posição de cada vértice, e o fragment shader, que processa a cor de cada pixel de cada superfície.


### 2\. O que são primitivas gráficas? Como fazemos o armazenamento dos vértices na OpenGL?

- Primitivas gráficas são os componentes básicos para descrever a forma de um objeto, que são vértices, arestas e faces/polígonos.
- Na OpenGL os vértices são armazenados em um array de float, com suas coordenadas normalizadas, ou seja, de -1 a 1 para cada eixo.

### 3\. Explique o que é VBO, VAO e EBO, e como se relacionam (se achar mais fácil, pode fazer um gráfico representando a relação entre eles).

- VBO é objeto de buffer de vértices, utilizado para armazenar dados de vários vértices em um mesmo objeto, para a transferência desses dados da CPU para a GPU e o acesso da GPU a esses dados sejam mais eficientes.
-	VAO é objeto de array de vértices, que é um objeto usado para armazenar configurações de atributos de vértices, com informações de como interpretar o VBO para o qual aponta.
-	EBO é objeto de buffer de elemento, usado para armazenar índices de vértices para, através do VAO, encontrar esses vértices, para que possam ser reutilizados sem precisar reescrevê-los, o que é muito comum, pois sempre que um vértice é compartilhado por mais de um triângulo ele pode ser reutilizado.

### 8\. Considerando o seguinte triângulo abaixo, formado pelos vértices P1, P2 e P3, respectivamente com as cores vermelho, verde e azul.

- ### a. Descreva uma possível configuração dos buffers (VBO, VAO e EBO) para representá-lo.

  - O VBO pode ser representado como uma sequência onde, para cada vértice, há 6 números, os 3 primeiros para as coordenadas X, Y e Z, e os 3 últimos para o R, G e B para representar a cor do vértice.
  - O VAO precisa representar dois atributos para cada vértice, sendo o atributo 0 a posição, composta por 3 floats, e o atributo 1 a cor, também de 3 floats.
  - O EBO não é necessário para fazer apenas um triângulo.

- ### b. Como estes atributos seriam identificados no vertex shader?

  - Usando dois vec3, com o primeiro, da posição, com location = 0, e o segundo, da cor, com location = 1.
