Para trabalhar com requisições HTTP estou usando o HttpFoundation do Symfony.

## Requests

Se você estiver em um Controller, os detalhes da requisição podem ser acessados diretamente pelo método getRequest().

	<?php

	namespace App\Controllers;

	use WebDevBr\Mvc\ControllerAbstract;

	class ErikController extends ControllerAbstract
	{
		public function figueiredoAction()
		{

			var_dump($this->getRequest()->attributes->all());
		}
	}

O attributes retorna os dados da requisição enviados pelo Router como o id da requisição e outro parametros, por exemplo, ao acessar a url /erik/figueiredo teriamos:

	array (size=4)
	  'controller' => string 'erik' (length=4)
	  'action' => string 'figueiredo' (length=10)
	  'id' => null
	  'params' => 
	    array (size=0)
	      empty


## Response

É bem simples na verdade, em qualquer ponto da aplicação:

	use Symfony\Component\HttpFoundation\Response;

	$response = new Response(
	    'Content',
	    Response::HTTP_OK,
	    array('content-type' => 'text/html')
	);

## Cookies, Redirects, Http Cache, Session e outros

Para mais informações consulte a documentação do [symfony/HttpFoundation](http://symfony.com/doc/current/components/http_foundation/introduction.html#response)