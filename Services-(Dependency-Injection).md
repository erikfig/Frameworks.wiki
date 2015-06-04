Para facilitar as configurações estou usando o conceito de Dependency Injection, para tal usei o ServiceManager do Zend Framework, para criar serviço acesse src/App/Config/ServiceManager/ e crie uma classe com a estrutura a seguir:

	<?php

	namespace App\Config\ServiceManager;

	use Zend\ServiceManager\FactoryInterface;
	use Zend\ServiceManager\ServiceLocatorInterface;

	class SeuService implements FactoryInterface
	{
		public function createService(ServiceLocatorInterface $serviceLocator)
		{
			/**
			 * Carregamento e configurações aqui
			 */
			
			$class = new Class(new OutraClasse);

			return $class;
		}
	}

dentro de createService() você faz todas as configurações necessárias para a sua classe funcionar e depois basta registrar em src/App/Config/ServiceManager.php

	<?php

	namespace App\Config;

	use App\Config\ServiceManager\Core\ModelService;
	use App\Config\ServiceManager\Core\LoaderService;
	use App\Config\ServiceManager\RepositoryService;
	use Zend\ServiceManager\ServiceManager as Sm;
	use App\Config\ServiceManager\SeuService //adicione o namespace da classe (segundo PSR-4)

	class ServiceManager
	{
		private static $service_manager;

		public static function init(Sm $service_manager)
		{
			/**
			 * Outros services aqui, não remova!
			 */
			
			$service_manager->setFactory('seu-service', new SeuService); // aqui o service é registrado

			self::$service_manager = $service_manager;
		}

		public static function getServiceManager()
		{
			return self::$service_manager;
		}
	}

Para usar o seu serviço basta carregar utilizando o nome registrado

	use App\Config\ServiceManager;

	$seu_service = ServiceManager::getServiceManager()->get('seu-service');

A classe Class() retornada por SeuService::createService() é então instanciada na variável $seu_service para ser usada.

Para mais informações consulte a documentação do [ServiceManager](http://framework.zend.com/manual/2.3/en/modules/zend.service-manager.intro.html)