# How to Set Up the Developement Environment

## Framework configuration

_TODO_

## Database set up

_TODO_

## Set up & running Behat

Create new behat.yml file that contains:

```yml
imports:
    - behat.dist.yml

dev:
    extensions:
        Behat\MinkExtension:
            base_url: 'http://mypage.com'
```

Where `http://mypage.com/` is your developement host.
After that, just run

`bin/behat --config behat.yml --profile dev`


or for Windows


`\bin\behat.bat --config behat.yml --profile dev`

## Set up & running phpSpec

PhpSpec does not need any setup, just run:

`bin/phpspec run --config phpspec.dist.yml`


or for Windows


`\bin\phpspec.bat run --config phpspec.dist.yml`