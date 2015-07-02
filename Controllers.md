Para criar controllers cria um arquivo PHP dentro de App/Controllers com o nome seguido do sufixo Controller.php no formato CamelCase, exemplo

O controller pages se chama PagesController.php,  products ficaria ProductsController.php

O conteúdo deverá ser:

	<?php

	namespace App\Controllers;

	use WebDevBr\Mvc\ControllerAbstract;

	class ProductsController extends ControllerAbstract
	{
		public function indexAction()
		{
			
		}
	}

Ou seja, você precisa criar uma classe dentro do namespace App\Controllers com o mesmo nome do arquivo, segundo a PSR-4, e extender a classe WebDevBr\Mvc\ControllerAbstract.

Cada action deve ser criada em camelCase seguida do sufixo Action (no exemplo, actionController()).