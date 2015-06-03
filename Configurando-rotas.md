Toda rota deve ser configurada no arquivo src/App/Config/Route.php, dentro do método init():

	class Route
	{
		public static function init()
		{
			/**
			 * Rota para a index
			 * Exemplo, http://localhost/
			 * Envia para IndexController::indexAction()
			 */
			Router::set()->add(null, '/');

			/**
			 * Rota para o controller expecificado
			 * Exemplo, http://localhost/products
			 * Envia para ProductsController::indexAction()
			 */
			Router::set()->add(null, '/{controller}') //rota para um controller setado na url
				->addValues(array(
			        'action'     => 'index',
			    ));

			/**
			 * Rota para o controller, action e parametros especificados
			 * Exemplo, http://localhost/products/edit ou http://localhost/products/edit/1
			 * Envia para ProductsController::editAction()
			 * Você pode ter acesso aos parametros dentro do controller
			 * id = $this->request->attributes['id'] - returna o id (int na maioria dos casos)
			 * outros = $this->request->attributes['params'] - retorna um array
			 * Exemplo de url com mais parametros
			 * http://localhost/products/edit/1/param2/param3
			 */
			Router::set()->add(null, '/{controller}/{action}{/id}') //
				->setWildcard('params');
		}
	}

Para mais detalhes sobre como configurar as urls use a documentação oficial do [auraphp/Aura.Router](https://github.com/auraphp/Aura.Router)