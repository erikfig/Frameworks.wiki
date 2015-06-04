Para a camada de view estou utilizando o Twig e/ou Response do symfony/HttpFoundation, é realmente muito simples renderizar algo.

## Twig

Para renderizar utilizando o Twig basta chamar o método render('arquivo.html', $dados) aonde $dados seria um array com as variáveis da View, veja um exemplo:

	<?php

	namespace App\Controllers;

	use WebDevBr\Mvc\ControllerAbstract;

	class ErikController extends ControllerAbstract
	{
		public function figueiredoAction()
		{

			$this->render('index.html', ['eu'=>'Erik Figueiredo']);
		}
	}

O arquivo index.html deve ser salvo dentro de /view

	<p>Olá { eu }!</p>

Você pode passar o tipo de variável que quiser (arrays, objetos, integers, enfim).

Para mais informações consulte a documentação do [Twig](http://twig.sensiolabs.org/)

## Response (symfony/HttpFoundation)

É bem simples na verdade, em qualquer ponto da aplicação:

	use Symfony\Component\HttpFoundation\Response;

	$response = new Response(
	    'Content',
	    Response::HTTP_OK,
	    array('content-type' => 'text/html')
	);

Para mais informações consulte a documentação do [symfony/HttpFoundation](http://symfony.com/doc/current/components/http_foundation/introduction.html#response)