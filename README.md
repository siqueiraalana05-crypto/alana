# alana

## 1.construção de textos e parágrafos com HTMl

### A. criação de parágrafos ou 

### Exemplos:

<p id ="p1" onclick ="mudar_cor()"> qualquer coisa</p>

### B. Adicionando CSS aos parágrafos 

### Exemplo adicionando cores:

#p1{

    color: blue;
}

### C.Adicionando JavaScript aos parágrafos 

### Exemplo mudando cores:

function mudar_cor(){
    
  
  document.getElementById("p1").style.color = "brown";
}

### Observe que o mesmo p1 está sendo repetido no HTML, CSS e javaScript!!!

<br>

##2. Construção de títulos e subtítulos  
 
### A. Toda página posssui um único tema.Para isso,use h1.

<h1 id ="h1" onclick ="mudar_h1()">Tema da minha página </h1>

<br>

### B.Adicionando CSS ao tema 

### Exemplo adicionando um tipo de capitalização:

#h1{

 text-transform: lowercase;

}

<br>

### C.Adicionando JavaScript ao tema

### Exemplo mudando a capitalização padão do CSS:

function mudar_h1(){

  document.getElementById("h1").style.texTransform = "uppercase";
}

### D.Toda página pode ter subtítulos para cada pedaço de conteúdo,assim como um mercado possui um nome para cada corretor. Para isso,use h2.

<h2 id ="h2" onclick ="mudar_h2()">subtítulo da seção frutas</h2

<h2 id ="h_2" onmousseenter="mudar_h_2()">subtítulo da seção de frios</h2

<br>

### E.Adicionando CSS aos subtítulos 

### Exemplos adicionando cor de fundo e alterando alinhamento:

#h2{

 background-color: cyan;

}

#h_2{

  text-align: right;

}

<br

### F.Adicionando JavaScript ao subtítulo 

### Exemplo mudando a cor de fundo e o alinhamento padrão do CSS.

function mudar_h2(){

  document.getElementById("h2").style.backgroundColor ="yellow";

}

function mudar_h_2(){

  document.getElementById("h_2").style.textAlign = "left";

}

<br>      

### 3.contrução listas desordenadas 

<br

### A)Listas Organizadas:agrupar itens que possuem uma relação de ordem crescente ou decrescente entre si.

### Exemplo

<h1>Seleções nacionais mais vencedores da copa mundo FIFA:</h1>

<oI id ="oI1" onclick ="mudar_oI1()">
 <li>Brasil - 5</li>
 <li>Alemanha - 4</li
 <li>Itália - 4</li
 <li>Argentina - 3</li>
 <li>Uruguai> -2</li>
 <li>França - 2</li>
 <li>Espanha - 2</li
 <li>Inglaterra - 1</li
</oI

<br>

### B)Customizando com o CSS

### Exemplo alterando o tipo de ordenamento e sua cor:

#oI1{

  list-style-type: lower alpha;

}

#oI1 > li::marker{

  color: red;

}

 <br>
 
 ### C)Adicionando interação com o JS.

 ### Exemplo modificando o tipo de ordenamento:

 function mudar_oI1(){

  document.getElementById("oI1").style.listStyleTyle = "decimal";
 }

 <br>
 
 ### D)Listas Não Ordenadas:agrupar itens que não possuem uma relação de ordem crescente ou decrescente entr si.

 ### Exemplo

 <h1>0s assuntos mais comuns em Estatísticas</h1>

<ul id =" onclick ="mudar_ul1()">
 <li>Média</li>
 <li>Moda</li>
 <li>Mediana</li>
 <li>Variancia</li>
 <li>Amostragem</li>
 <li>Desvio Padrão</li>
 <li>intervalo de confiança</li>
</uI>

<br>

### E)Customizando com o CSS 

### Exemplo alterando o símbolo de destaque ao lado do nome e sus cor:

#uI1{

  list-styke-type: square;

}

#uI1 > li::marker{

  color: coral;

}

<br>

### F)Adicionando interação com JS.

### Exemplo modificando o símbolo de destaque 

fincition mudar_uI1(){

  document.getElementByIs("uI1").style.listStyleType = "circle";

}

<br>

### 4.imagens

<br>

### A)imagens por padrão em um site:

### Exemplo: 

<figure>

 <img id> ="gif0" onmouseenter ="mudar_gif0()" src="./imagens/html-css-js.gif" alt="GIF com a diferença entre HTMl,CSS e Javascript" width="480">

 </figure>
 
<br>

### B)Customizando com o CSS

### Exemplo adicionhando arredondamento da borda, opacidade, borrão, brilho e sombreado de uma imagem:

<br>

 #gif0{

  border-radius: 30px;
  opacity: 0.8;
  filter: blur(2px) brightness(150%) drop-shadow(10px 10px 1px red);

 }

<br>

### C)Adicionando interação com o JS.

### Exemplo modificando a imagem:

function mudar_gif0(){

  document.getElementById("gif0").style.borderRadius = "15px";
  document.getElementById("gif0").style.opactiy = "0.7";
  document.getElementById("gif0").style.filter = "blur(3px)";
  document.getElementById("gif0").style.filter = "brightness(70%);
  document.getElementById("gif0").style.filter = "deop-shadow(6ox 7px 2px coral)";
}
<br>

### 5.Vídeos

<br>

### A)Vídeos por padrão em um site 

### Exemplo:

<video id="video_0"> width ="640" height="360" controls>

  <source src="./videos/movie.mp4" type="video/mp4">

</video>

<br>

### B)Vídeos vindo do youtube com iframe 

### Exemplo:

<iframe width="640" height="360" src="https://www.youtube.com/embed/LXb3EKWsInQ" title="COSTA RICA IN 4K 60fps HDR (ULTRA HD)" allowfullscreen></iframe>

<br>

### C)Customizando com o CSS

### Exemplo adicionando arredondamento da borda e sombreado no vídeo:

<br>

#video_0{

  border-radius: 10px;
  filter: drop-shadow(2px 2px 5px gray);

}

<br>

### 6.Hiperlinks

<br>

### A)Hiperlinks para outros sites 

### Exemplo abrindo o link em outra aba do navegador:

<nav>

  <a id="link_0" href ="https://www.google.com" target ="_blank">Google</a>

</nav>

### Exemplo abrindo o link na mesma aba do navegador:

<nav>

  <a id"link_1" href ="https://www.youtube.com">youtube</a>

</nav>

<br>

### C)Customizando cm o CSS

### Exemplo com os 4 estados de um link: 

<br>

/* a aparencia padrão do link */
#link_0:link {

  color: magenta;
  transition: font-size 2s;

}

/* segundos após o link ser clicado a aparencia do link é alterada*/
#link_0:visited {

  color: none;

}

/* altera a aparencia quando o mause passa por cima (hover) do link */
#linl_0hover {

  color: hotpink;
  font-size: 2em;
  transsition: font-size 2s;

}

/* altera a cor no exato momento que o link é clicado com o mouse */
#link_0:active {

  color: none;

}



