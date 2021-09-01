# panther

## docs

- [Panther](https://github.com/symfony/panther)
  - [Client](https://symfony.com/doc/current/components/browser_kit.html)
  - [Crawler](https://symfony.com/doc/current/components/dom_crawler.html)


# basic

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