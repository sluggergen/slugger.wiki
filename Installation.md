--Run :

composer require sluggergen/slugger dev-master



-- Add service provider to /config/app.php file.

'providers' => [
     Slugger\Crud\CrudServiceProvider::class,
],


-- Publish config file & generator template files.

-- php artisan vendor:publish --provider="Slugger\Crud\CrudServiceProvider"


You're to generate your first CRUD
