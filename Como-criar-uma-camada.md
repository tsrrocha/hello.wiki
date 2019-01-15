# Como criar uma camada de receita no Yocto Project

Uma camada de receitas do Yocto Project, precisa conter o arquivo ***layer.conf*** dentro da pasta ***conf*** da camada.

Em nossos exemplos, criaremos a camada ***meta-cursolinux***, e ela terá todas as receitas utilizadas em nosso curso de ***Introdução ao Desenvolvimento para Linux embarcado com Yocto Project***.

---

## A estrutura inicial da nossa camada será:

+ **meta-cursolinux**
  + **conf**
    - *layer.conf*
  + **recipes-curso**


---

## Estrutura para o software **hello**

+ **meta-cursolinux**
  + **conf**
    - *layer.conf*
  + **recipes-curso**
    + **hello**
      - *hello_1.0.bb*
      + **hello-1.0**
        - *hello.c*
        - *hello.h*
        - *helloprint.c*
        - *helloprint.h*
        - *hello-1.0.tar.gz*

