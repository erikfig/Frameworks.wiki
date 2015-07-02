Para a camada de view estou utilizando o Twig por padrão e/ou Response do symfony/HttpFoundation, é realmente muito simples renderizar algo.

O framework está preparado para trabalhar com

 - Twig
 - Mustache

## Renderizando

Para renderizar uma view basta chamar o método render('arquivo.html', $dados) aonde $dados seria um array com as variáveis da View, veja um exemplo:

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

## Escolher outro template enginer

Para usar o Mustache você precisa editar 3 arquivos.

1. composer.json - adicione o Mustache dentro do require

	"mustache/mustache": "~2.5"

2. src/App/Config/ServiceManager.php - Adicione a classe ao use e registre o service.

	use App\Config\ServiceManager\Core\MustacheService;
	class ServiceManager
	{
		private static $service_manager;

		public static function init(Sm $service_manager)
		{
			$service_manager->setFactory('mustache', new MustacheService);

3. src/App/Config/Config.php - Troque o template enginer editando a linha 10 com o nome do service

	const TEMPLATE_ENGINER = 'mustache';

Outro detalhe é que ao chamar o *$this->render()* no controller você seta o arquivo sem extensão e cria com a extensão *.mustache*.

	$this->render('index', ['eu'=>'Erik Figueiredo']);

O bloco acima carrega o arquivo *view/index.mustache*.

Para mais informações consulte a documentação do [Mustache](https://github.com/bobthecow/mustache.php/wiki/Mustache-Tags)

## Response (symfony/HttpFoundation)

É bem simples na verdade, em qualquer ponto da aplicação:

	use Symfony\Component\HttpFoundation\Response;

	$response = new Response(
	    'Content',
	    Response::HTTP_OK,
	    array('content-type' => 'text/html')
	);

Para mais informações consulte a documentação do [symfony/HttpFoundation](http://symfony.com/doc/current/components/http_foundation/introduction.html#response)