<img width="80px" src="https://raw.githubusercontent.com/JokeNetwork/vegancheck.me/main/img/hero_icon.png" align="right" alt="VeganCheck Logo">

# VeganCheck.me Installation Guide
Installing VeganCheck.me on your own server or hosting your own mirror is straight forward. 

Here you can find out how it works and what to note.

## Requirements 
- PHP >=7.4 installed (We recommend 8.1 or higher)
- [Composer](https://getcomposer.org/download/) and [npm](https://docs.npmjs.com/cli/v8/commands/npm-install) installed 

## Get started
Download the [latest release](https://github.com/JokeNetwork/vegancheck.me/releases) and upload it to your server or just use the following command:
````bash
$ git clone git@github.com:JokeNetwork/vegancheck.me.git
````

## Install dependencies
The components `rmccue/requests`, `vlucas/phpdotenv`, `philipp15b/php-i18n`, `barcode-reader` and `jquery` are required.

Use the following commands to install all at once: 

  ````bash
  $ composer install
  $ npm install
  ````

## Configure environment-variables
To get VeganCheck.me working as expected, you will need to enter your own API-Keys into the `.env`-file.

- First of all, find the `.env.example` file and rename it to `.env` 
- Change the path to the `.env`-file in [`script.php:16`](https://github.com/JokeNetwork/vegancheck.me/blob/main/script.php#L16) and [`ingredients_script.php:18`](https://github.com/JokeNetwork/vegancheck.me/blob/main/ingredients_script.php#L18):
  ````php
  $dotenv = Dotenv\Dotenv::createImmutable('/var/www/virtual/jake/'); // Change to your path or to '__DIR__'
  ````

### Where to get the API-Keys
#### Open EAN Database
**This is optional**:
Get an API-Key for Open EAN Database by donating to Coast against plastic (Küsten gegen Plastik) - [Learn more here](https://opengtindb-org.translate.goog/userid.php?_x_tr_sl=de&_x_tr_tl=en&_x_tr_hl=de&_x_tr_pto=wapp), insert it in the [`.env:3`](https://github.com/JokeNetwork/vegancheck.me/blob/main/.env.example#L3).

If you do not want to donate for the key, you can also use the already defined, publicly available test-key `400000000`. However, this key has limited usability, as the access limit of this key is more limited and others are abled to use it in their application. It is good for test purposes. 

You can also rewrite the `script.php` and use our [API](https://github.com/JokeNetwork/vegancheck.me/wiki/Home/#api-documentation) to avoid access limits.

**What this is used for:** Open EAN Database is a database that contains information about many EAN-codes such as ingredients.

#### DeepL
Get an API Token on [DeepL.com](https://www.deepl.com/pro#developer) and insert it in the [`.env:5`](https://github.com/JokeNetwork/vegancheck.me/blob/main/.env.example#L5).

There is a free option available, however, if you use the free option you have to declare that no personal data is transferred to the API and let users know (we do so in our terms of service and privacy policy), because the data transferred will be processed and used to improve the DeepL AI.

**What this is used for:** DeepL is a translation service. It translates ingredients entered into the ingredients-checker to english and back to the original language, to make the best use of the Ingredients API.

## Reconfigure paths
- To make localizations with `php-i18n` work, you need to change the paths to the language-files in [`includes/header.php:3`](https://github.com/JokeNetwork/vegancheck.me/blob/main/includes/header.php#L3), [`ingredients_script.php:16`](https://github.com/JokeNetwork/vegancheck.me/blob/main/ingredients_script.php#L16), [`script.php:21`](https://github.com/JokeNetwork/vegancheck.me/blob/main/script.php#L21): 

  ````php
  $i18n = new i18n('/var/www/virtual/jake/vegancheck.me/l10n/{LANGUAGE}.json', '/var/www/virtual/jake/vegancheck.me/langcache/', 'en');
  ````
  Change `/var/www/virtual/jake/vegancheck.me/` to your absolute path.

- To make the language recognition work, you need to change the following lines ([`9`](https://github.com/JokeNetwork/vegancheck.me/blob/main/index.php#L9) & [`13`](https://github.com/JokeNetwork/vegancheck.me/blob/main/index.php#L13)) in [`index.php`](https://github.com/JokeNetwork/vegancheck.me/blob/main/index.php) to your url:
  ````php
  header("Location: https://vegancheck.me/en");
  ...
  header("Location: https://vegancheck.me/$lang");
  ````
  
  Change `https://vegancheck.me` to your url.

- To make cache-control work, you need to change the following line in [`header.php:15`](https://github.com/JokeNetwork/vegancheck.me/blob/main/includes/header.php#L15) to your corresponding absolute path:
  ````php
  $string = file_get_contents('/var/www/virtual/jake/vegancheck.me/includes/versions.json');
  ````

  Change `/var/www/virtual/jake/vegancheck.me/` to your absolute path.

## Use of icons
- The VeganCheck.me Logo and the app icons are free to use under the terms of the [MIT License](https://github.com/JokeNetwork/vegancheck.me/blob/main/LICENSE).
- The Open-Source logo is free to use, as long as you publish your fork of the repository openly.
- The Green Hosted logo is free to use under the terms of the [MIT License](https://github.com/JokeNetwork/vegancheck.me/blob/main/LICENSE), but only to be used if your fork is actually hosted green as of the criteria of [The Green Web Foundation](https://www.thegreenwebfoundation.org).
- The We plant trees. logo is free to use under the terms of the [MIT License](https://github.com/JokeNetwork/vegancheck.me/blob/main/LICENSE), but only to be used if your fork of VeganCheck.me plants trees in the tree planting team "WE PLANT TREES." on [I Plant A Tree](https://iplantatree.org/user/VeganCheck.me).
- The icons used in our iconfonts are free to use under the terms of the [MIT License](https://github.com/JokeNetwork/vegancheck.me/blob/main/LICENSE).
- **Important!** All other icons used in the VeganCheck.me repo are exclusively licensed to VeganCheck.me and the VeganCheck.me domain by [Noun Project](https://thenounproject.com). If you want to use those icons, you will need to get a paid membership at Noun Project: [NounPro Unlimited](https://thenounproject.com/pricing/). Otherwise, please replace those icons.

## API documentation
The API documentation was relocated and can now be found at one of the following locations:
* [VeganCheck.me API at JokeNetwork](https://jokenetwork.de/vegancheck-api)
* [VeganCheck.me Ingredients API at JokeNetwork](https://jokenetwork.de/vegancheck-ingredients-api)
* [VeganCheck.me PETA API at JokeNetwork](https://jokenetwork.de/vegancheck-peta-api)
