
## Installing playwright with default 3 browsers (chrome , firefox, webkit (safari))

npm install playwright
install playwright version - npm init playwright@latest

F:\Project\workspace\playwright>npm init playwright@latest
Need to install the following packages:
create-playwright@1.17.139
Ok to proceed? (y) y

> playwright@1.0.0 npx
> create-playwright

Getting started with writing end-to-end tests with Playwright:
Initializing project in '.'
√ Do you want to use TypeScript or JavaScript? · TypeScript
√ Where to put your end-to-end tests? · tests
√ Add a GitHub Actions workflow? (Y/n) · true
√ Install Playwright browsers (can be done manually via 'npx playwright install')? (Y/n) · true
Installing Playwright Test (npm install --save-dev @playwright/test)…

## help 
npx playwright --help
F:\Project\workspace\playwright>npx playwright --help
Usage: npx playwright [options] [command]

Options:
  -V, --version                          output the version number
  -h, --help                             display help for command

Commands:
  open [options] [url]                   open page in browser specified via -b, --browser
  codegen [options] [url]                open page and generate code for user actions
  install [options] [browser...]         ensure browsers necessary for this version of Playwright are installed
  uninstall [options]                    Removes browsers used by this installation of Playwright from the system (chromium, firefox, webkit, ffmpeg). This does not include branded
                                         channels.
  install-deps [options] [browser...]    install dependencies necessary to run browsers (will ask for sudo permissions)
  cr [options] [url]                     open page in Chromium
  ff [options] [url]                     open page in Firefox
  wk [options] [url]                     open page in WebKit
  screenshot [options] <url> <filename>  capture a page screenshot
  pdf [options] <url> <filename>         save page as pdf
  show-trace [options] [trace]           show trace viewer
  trace                                  inspect trace files from the command line
  test [options] [test-filter...]        run tests with Playwright Test
  show-report [options] [report]         show HTML report
  merge-reports [options] [dir]          merge multiple blob reports (for sharded tests) into a single report
  clear-cache [options]                  clears build and test caches
  init-agents [options]                  Initialize repository agents
  help [command]                         display help for command

## Running the test

npx playwright test                 -> default running in headless mode
npx playwright test --headed/ui     ->  running in headed browser mode
npx playwright test --ui            ->  running in headed browser mode

Inside that directory, you can run several commands:

  npx playwright test
    Runs the end-to-end tests.

  npx playwright test --ui
    Starts the interactive UI mode.

  npx playwright test --project=chromium
    Runs the tests only on Desktop Chrome.

  npx playwright test example
    Runs the tests in a specific file.

  npx playwright test --debug
    Runs the tests in debug mode.

  npx playwright codegen
    Auto generate tests with Codegen.

We suggest that you begin by typing:

    npx playwright test

And check out the following files:
  - .\tests\example.spec.ts - Example end-to-end test
  - .\playwright.config.ts - Playwright Test configuration

Visit https://playwright.dev/docs/intro for more information. ✨


## to see the reports after running 
npx playwright show-report


## in windows some issues will come for safari browser 
to overcome the issue 
in the playwright.config.ts
in the use section add this code to fix the error
ignoreHTTPSErrors: true,

## keyboard shortcuts
to check the possible list of options / commands
ctrl + space bar


## Naming conversion (16.2 file & code Naming conversion)
folders / files - kebab-case - use lower case and - inbetween words - page-objects
page and spec files - dot seperated  - home.page.ts
class Names - Pascal case (each word capitalized) - LoginPage
variables - camelcase - loingButton , userNameInput
constants - UPPER_SNAKE_CASE - BASE_URL, API_TIMEOUT_MS

## VS code extensions
vscode-icons
prettier-code formatter
path intellisense
npm intellisense
dotenv
javascript (ES6) code snippets
gitignore generator