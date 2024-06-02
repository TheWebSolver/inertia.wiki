This library is an **[InertiaJS](https://inertiajs.com/)** Adapter for PHP projects that uses implementation of **[PSR7 (HTTP Message Interface)](https://www.php-fig.org/psr/psr-7/)**, **[PSR15 (Server Request Handlers)](https://www.php-fig.org/psr/psr-11/)**, and optionally **[PSR11 (Container Interface)](https://www.php-fig.org/psr/psr-11/)**.

## Installation

### Library
Install library using composer command:
```sh
$ composer require thewebsolver/inertia
```

### Optional (but recommended Library)
This adapter comes with its own middleware that prepares the response header needed to convert the current Server request to an Inertia request. To do this, you need to follow the approach where middleware response headers are kept and sent to the next middleware.

This requirement is mandatory because when the `::handle()` method of the Request Handler returns a response, it must include the headers of the Inertia Middleware's response. To achieve this, you may need to utilize the _[Pipeline library](https://github.com/TheWebSolver/pipeline)_  in your request handler. For more details, refer to the _[Pipeline Wiki Page](https://github.com/TheWebSolver/pipeline/wiki/PSR%E2%80%907-&-PSR%E2%80%9015-Bridge)_.


```sh
$ composer require thewebsolver/pipeline
```