This project acts as an **[InertiaJS](https://inertiajs.com/)** Adapter for PHP projects that uses implementation of **[PSR7 (HTTP Message Interface)](https://www.php-fig.org/psr/psr-7/)**, **[PSR15 (Server Request Handlers)](https://www.php-fig.org/psr/psr-11/)**, and optionally **[PSR11 (Container Interface)](https://www.php-fig.org/psr/psr-11/)**.

## Installation (via Composer)
Install library using composer command:
```sh
$ composer require thewebsolver/inertia
```

For seamless handling of Middlewares and storing each middleware response, require _[Pipeline](https://github.com/TheWebSolver/pipeline)_ library and use it in your request handler. For more details see _[pipeline Wiki Page](https://github.com/TheWebSolver/pipeline/wiki/PSR%E2%80%907-&-PSR%E2%80%9015-Bridge)_.

```sh
$ composer require thewebsolver/pipeline
```