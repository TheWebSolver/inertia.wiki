Use this InertiaJS library in your own PHP project and create a Single-Page Application hassle-free.

To be able to use InertiaJS, create Response Factory that returns appropriate response based on whether Inertia is being loaded or not. Abstract protected methods accepts a response interface that is provided by the last middleware as part of request/response cycle.

> If you're using _[Pipeline](https://github.com/TheWebSolver/pipeline)_ (which you should by the way _[see wiki](https://github.com/TheWebSolver/pipeline#psr-7--psr-15-bridge)_), then register Request attribute name for setting/getting Response as below and let Pipeline handle the rest.

In your project's root file:

```php
use TheWebSolver\Codegarage\Lib\PipelineBridge;
use TheWebSolver\Codegarage\Lib\Inertia\Adapter;

InertiaAdapter::setMiddlewareResponseKey( PipelineBridge::MIDDLEWARE_RESPONSE );
```

> If you're not using _[Pipeline](https://github.com/TheWebSolver/pipeline)_, the Request Handler must pass Middleware's Response as Request attribute. Register the same Request attribute's name you used (for eg: _**`middlewareResponse`**_ when adding response as attribute value. This must be done to have Response headers added by the [Inertia Middleware](/Src/Middleware.php) intact. The exact implementation is up to you. Add it like so:

```php
use TheWebSolver\Codegarage\Lib\Inertia\Adapter;

InertiaAdapter::setMiddlewareResponseKey( 'middlewareResponse' );
```

## Create Factory
Eg: In PHP file named **`InertiaResponseFactory.php`** that contains InertiaResponseFactory class:

```php
use Psr\Http\Message\ResponseInterface;
use TheWebSolver\Codegarage\Lib\Inertia\ResponseFactory;

class InertiaResponseFactory extends ResponseFactory {
	/**
	 * Ensures that first request will paint the Browser DOM with full HTML page.
	 *
	 * Response should follow these implementations.
	 * - The header may have Content-Type as `text/html` or similar.
	 */
	protected function html( ResponseInterface $previous ): ResponseInterface {
		return new class( $previous ) implements ResponseInterface {
			// ...implement your logic to render full HTML page string as response body.
		};
	}

	/**
	 * Ensures subsequent request will only need to provide client-side props and no more server-side reloads.
	 *
	 * Response should follow these implementations.
	 * - The header must have Content-Type as `application/json`.
	 * - The response must return a JSON encoded string when
	 *   `$response->getBody()->getContents()` is called.
	 */
	protected function json( ResponseInterface $previous ): ResponseInterface {
		return new class( $previous ) implements ResponseInterface {
			// ...implement logic to pass JSON encoded data as response body.
		};
	}
}
```

## DI and Auto-wiring

In your project's root file:

### Option 1: Using App Container
If your project has app Container that implements _`Psr\Container\ContainerInterface`_, set binding using it. We'll assume that app container supports singleton design pattern. If it does not, use [Option 2](#option-2-using-inertia-api).

```php
use TheWebSolver\Codegarage\Lib\Inertia\Adapter;
use TheWebSolver\Codegarage\Lib\Inertia\ResponseFactory;

// Inject container to Inertia app. Here "$appContainer" is your project container.
Adapter::setApp( app: $appContainer );

// Bind your custom InertiaResponseFactory to the abstract ResponseFactory as a singleton.
$appContainer->singleton(
	abstract: ResponseFactory::class,
	concrete: InertiaResponseFactory::class
);
```

### Option 2: Using Inertia API
Inject factory directly to the Inertia app.

```php
use TheWebSolver\Codegarage\Lib\Inertia\Inertia;

Inertia::setFactory( classname: InertiaResponseFactory::class );
```

## Inertia-Specific Setup
If any external task needs to be handled when middleware is processed, you can pass a subscriber. Most use case would be to add bundled script so InertiaJS works as intended.

```php
use TheWebSolver\Codegarage\Lib\Inertia\Inertia;

Inertia::subscribe(
	subscriber: static fn() => '<script src="path/to/bundled/inertia.js">'
);
```

## Your Project-Specific Setup
Once everything is setup, we're ready to perform HTTP request/response. We'll assume your project has routes that takes middleware. Following codes are assumed and these implementations may/may not be applied to your project. The default root view name is set to "inertia". You can update it when passing the middleware.

```php
use Psr\Http\Message\ServerRequestInterface;
use TheWebSolver\Codegarage\Lib\Inertia\Middleware;

// Optional. Custom path to default root view. If not provided, it will search for php file named "inertia".
$view = 'path/to/first/loaded/by/server/templateFile.php';

Route::get( '/posts/', function( ServerRequestInterface $request ) {
	// Required. Props computed from API.
	$posts = array();

	return Inertia::render( $request, component: 'posts', props: compact( 'posts' ) );
} )->middleware( new Middleware()->set( version: 'usuallyScriptVersion', rootView: $view ) );
```