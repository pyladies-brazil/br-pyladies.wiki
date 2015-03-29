# PyLadies Brasil Blog

Ficamos felizes por disponibilizar o blog para posts de convidadas. Para criar o seu post, primeiro você precisa fazer um *fork* deste repositórios, depois siga as orientações descritas abaixo. Se tiver alguma dúvida, entre em contato que ficaremos felizes em ajudar.


## Tópicos

Estamos procurando posts sobre Python e sobre o que as coisas interessantes que as mulheres da comunidade de TI estão fazendo com essa linguagem. Nosso blog é lido tanto por desenvolvedores exprientes como por iniciantes. Se o seu post contém um assunto muito avançado, considere colocar alguns links para que os iniciantes possam acessar fontes de por onde começar.

Obs: reservamo-nos o direito de rejeitar os posts, ou dar feedback para que seja melhorado.


## Imagens  
  
Se você quer inserir imagens no seu post, elas devem ter no máximo 500 pixels. As imagens devem ser suas ou devem estar disponíveis sob a lincença *Creative Commons*.
As imagens devem ser colocadas em uma pasta específica para o seu post, dentro de */images*.

Exemplo: *images/post-helloworld-flask/minha_imagem01.jpg*
 

## Formatando o post


* Escreva o seu post em *Markdown*. 

(Sugestão: se o Mou.app para Mac - te mostra uma prévia de como está ficando o post enquanto você escreve)
(Sugestão #2: http://dillinger.io/  app online que te mostra uma prévia no markdown).

Alguns comandos do Markdown estão disponíveis aqui: [http://daringfireball.net/projects/markdown/syntax][1]

* No início do arquivo do seu post deve ter exatamente as linhas abaixo:

```
---
layout: post
title: "Titulo do seu post"
description: uma frase que descreve o assunto do seu post
modified: 2015-MM-DD
author: Seu nome
author_url: Url para seu site pessoal/twitter/facebook (opcional)
comments: true (se você quiser permitir comentários)
---
```

* Para inserir suas imagens no post:

```
img style="width: 40%;" src="{{site.url}}/images/post-titulo/minha_imagem01.jpg">
```
Você pode controlar o tamanho da imagem para que fique adequado ao post.

* Para inserir youtube vídeos no post:

```
<embed width="300" height="215" src="//www.youtube.com/embed/KGt1hUxMPZY">
```


## Como enviar o seu post?

Para enviar o post para o Blog:

* Salve o arquivo na pasta *_posts*.

* Teste as suas mudanças localmente. Para rodar o nosso site localmente execute os comandos:

``
bundle install
``

``
jekyll serve -w
`` 

E acesse http://localhost:400 para verificar o seu post.
(você precisa ter o [bundler][2] instalado)

* Verifique que o seu post está bem formatado e seu erros de digitação e submeta um *pull request*.

Quando você submeter o pull request, todas com acesso de commit no Blog Pyladies Brasil vão vê-lo e podem revisar o seu post.


<br>
Qualquer dúvida ou problema que você encontre ao tentar seguir esses passos, por favor, entre em contato :)

[1]: http://daringfireball.net/projects/markdown/syntax
[2]: http://bundler.io/