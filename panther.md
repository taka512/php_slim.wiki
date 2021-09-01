# panther

## docs

- [Panther](https://github.com/symfony/panther)
  - [Client](https://symfony.com/doc/current/components/browser_kit.html)
  - [Crawler](https://symfony.com/doc/current/components/dom_crawler.html)


# basic usecase

```php
<?php

use Symfony\Component\Panther\Client;

require __DIR__.'/vendor/autoload.php'; // Composer's autoloader

$client = Client::createChromeClient();
$client->request('GET', 'https://api-platform.com'); // Yes, this website is 100% written in JavaScript
$client->clickLink('Get started');

// Wait for an element to be present in the DOM (even if hidden)
$crawler = $client->waitFor('#installing-the-framework');
// Alternatively, wait for an element to be visible
$crawler = $client->waitForVisibility('#installing-the-framework');

echo $crawler->filter('#installing-the-framework')->text();
$client->takeScreenshot('screen.png'); // Yeah, screenshot!
```

## Operate Page

### Click Link

```php
$client->request('GET', '/product/123');
$crawler = $client->clickLink('Go elsewhere...');

$crawler = $client->request('GET', '/product/123');
$link = $crawler->selectLink('Go elsewhere...')->link();
$client->click($link);

// go back to home page
$crawler = $client->back();

// go forward to documentation page
$crawler = $client->forward();

// reset the client (history and cookies are cleared too)
$client->restart();
```

### Submit Form

```php
$crawler = $client->request('GET', 'https://github.com/login');

$client->submitForm('Log in');

// the second optional argument lets you override the default form field values
$client->submitForm('Log in', [
    'login' => 'my_user',
    'password' => 'my_pass',
    // to upload a file, the value must be the absolute file path
    'file' => __FILE__,
]);

$client->submitForm(
    'Log in',
    ['login' => 'my_user', 'password' => 'my_pass'],
    // override the default form HTTP method
    'PUT',
    // override some $_SERVER parameters (e.g. HTTP headers)
    ['HTTP_ACCEPT_LANGUAGE' => 'es']
);

$form = $crawler->selectButton('Log in')->form();
$form['login'] = 'symfonyfan';
$form['password'] = 'anypass';
$crawler = $client->submit($form);
```


## Client Cookie

```php
$cookieJar = $client->getCookieJar();

// Get a cookie by name
$cookie = $cookieJar->get('name_of_the_cookie');

// Get cookie data
$name       = $cookie->getName();
$value      = $cookie->getValue();
$rawValue   = $cookie->getRawValue();
$isSecure   = $cookie->isSecure();
$isHttpOnly = $cookie->isHttpOnly();
$isExpired  = $cookie->isExpired();
$expires    = $cookie->getExpiresTime();
$path       = $cookie->getPath();
$domain     = $cookie->getDomain();
$sameSite   = $cookie->getSameSite();

// Get array with all cookies
$cookies = $cookieJar->all();
foreach ($cookies as $cookie) {
    // ...
}

// Get all values
$values = $cookieJar->allValues('http://symfony.com');
foreach ($values as $value) {
    // ...
}

// Get all raw values
$rawValues = $cookieJar->allRawValues('http://symfony.com');
foreach ($rawValues as $rawValue) {
    // ...
}
```

set cookie

```php
// create cookies and add to cookie jar
$cookie = new Cookie('flavor', 'chocolate', strtotime('+1 day'));
$cookieJar = new CookieJar();
$cookieJar->set($cookie);

// create a client and set the cookies
$client = new Client([], null, $cookieJar);
```

## DomCrawler

$crawler is [Crawler](https://github.com/symfony/dom-crawler/blob/5.3/Crawler.php) class

### basic

$domElement is [DOMElement](https://www.php.net/manual/ja/class.domelement.php) class

```php
$crawler = new Crawler($html);
foreach ($crawler as $domElement) {
}
```

### filter

```php
$crawler->html();
$crawler = $crawler->filter('body > p');
$link = $crawler->filter('#sign-up')->link();
$uri = $link->getUri();
```

### filterXPath

```
$nodeValues = $crawler->filterXPath('//div[contains(@class, "rc")]')->each(function ($node, $i) {
    return $node->text();
});
```



## debug


```php
$client = Client::createChromeClient(
    [],
    [],
    [
        'capabilities' => [
            'goog:loggingPrefs' => [
                'browser' => 'ALL', // calls to console.* methods
                'performance' => 'ALL', // performance data
            ],
        ],
    ]
);
$client->request('GET', '/');
$consoleLogs = $client->getWebDriver()->manage()->getLog('browser'); // console logs 
$performanceLogs = $client->getWebDriver()->manage()->getLog('performance');
```