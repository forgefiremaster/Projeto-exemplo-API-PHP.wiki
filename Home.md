Welcome to the Projeto-exemplo-API-PHP wiki!

Configuration:

1- Instale o XAMMP
2- Instale o composer
	O composer é um gerenciador de depnedencia, ele realizao o autoload
	que inclui as classes que vc vai utilizar pelo namesspace

3- Veja tutorial de como usar o composer do windows: https://www.youtube.com/watch?v=X3MPiUoOfrk

4- Veja como istalar as dempendecias no composer: https://www.youtube.com/watch?v=Ejr4Xqs9V2I

Obs.: Se vc quiser um gerador de classes PHP baixe o projeto:https://github.com/ivanknow/eleve-class-generator
Anotation para o doctrine - ORM: http://doctrine-orm.readthedocs.io/projects/doctrine-orm/en/latest/reference/annotations-reference.html#annref-jointable

Tutrial completo de criar api rest php: https://www.youtube.com/watch?v=o1wqpi6zHbU&list=PLtyhsgWPAJs1oXwLgQY8dGUQctCBYdUCE&index=5

projeto exemplo: https://github.com/ivanknow/venda-agua

Como usar o dcotrine:
Gerar tabelas 

Start mysql
Criar banco vendaagua

Anotações :http://doctrine-orm.readthedocs.org/p...
/**
* @Entity
* @Table(name="usuario")
*/

/**
* @var integer @Id
* @Column(name="id", type="integer")
* @GeneratedValue(strategy="AUTO")
*/
/**
*
* @var string @Column(type="string", length=255)
*/


criar arquivos de acordo com a documentação
https://doctrine-orm.readthedocs.org/...

bootstrap.php
cli-config.php

comando de criação
vendor/bin/doctrine orm:schema-tool:create 
vendor/bin/doctrine orm:schema-tool:update -f