Usamos o Doctrine para model, simplifiquei um pouco o acesso utilizando o ServiceManager do Zend Framework 2.

Para configurar os dados de acesso ao banco utilize o arquivo src/App/Config/Database.php.

Para ter acesso ao Entity Manager:

	$productRepository = ServiceManager::getServiceManager()->get('model');

Para ir direto a um repository você precisa de dois passos, primeiramente configurar o Service Manager, e em seguida carregar o serviço

Para configurar o service manager, vá ao arquivo src/App/Config/ServiceManager.php e edite:

	<?php

	namespace App\Config;

	use App\Config\ServiceManager\Core\ModelService;
	use App\Config\ServiceManager\Core\LoaderService;
	use App\Config\ServiceManager\RepositoryService;
	use Zend\ServiceManager\ServiceManager as Sm;

	class ServiceManager
	{
		private static $service_manager;

		public static function init(Sm $service_manager)
		{
			$service_manager->setFactory('model', new ModelService);
			$service_manager->setFactory('loader', new LoaderService);

			$repository_service = new RepositoryService;

			/**
			 * Simplesmente duplique estas duas linhas
			 * alterando o namespace (App\Entities\Products, no exemplo)
			 * e o nome do serviço ('products', no exemplo)
			 */
			$repository_service->setEntity('App\Entities\Products');
			$service_manager->setFactory('products', $repository_service);

			self::$service_manager = $service_manager;
		}

		public static function getServiceManager()
		{
			return self::$service_manager;
		}
	}


E para carregar apengas fala como abaixo (trocando o products pelo nome que você deu):

	$productRepository = ServiceManager::getServiceManager()->get('products');

Com o entity manager você tem acesso ao conexão e consequentemente ao Doctrine::DBAL.

Para mais informações consulte a [documentação do Doctrine](http://www.doctrine-project.org/)