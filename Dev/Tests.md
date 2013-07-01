HMS includes a number of tests to help you check that the code you are writing is not introducing errors into the system.  To run the test your will need to install PHPUnit.

## Installation

First install PEAR.  On Ubuntu, this is as easy as installing the `php-pear` package.  Then at the command line, run:

1. `pear upgrade PEAR`
2. `pear config-set auto_discover 1`
3. `pear install pear.phpunit.de/PHPUnit` (this may take a minute or two)

You may need to `sudo` each of those commands.

Now you need to check that PHPUnit is in the PHP include_path.  Browse to your info.php file, and check that your PHPUnit path is in the include_path.  If not, you will need to edit your php.ini

### Check your installation

Navigate to [[http://localhost/hms/test.php]], you should see a list of test-suites.

## Running the Tests

Each item in the list represents a suite of tests, (as-in, each item represents one file in the app/Test/Case folder) clicking on any one of them will run all the tests that file specifies and report the results, on that results screen it should also give you the option to run the tests again whilst checking for code coverage.

The special case test is the 'AllTests' one, which runs everything (and will take a while) it's a good idea to run this before you commit to make sure you've not broken anything else with your changes.

## Making New Tests

There's a pretty good run-down of how to make new tests in the [http://book.cakephp.org/2.0/en/development/testing.html](CakePHP docs), follow that guide and try to make sure that your tests are named sensibly, and that they pass reliably (flaky tests are the worst), if you have any questions e-mail pyroka@gmail.com and I'll give you a hand, I'll also update this guide with any questions I get to help future devs.

## Testing Guidelines

Generally I like the mantra of 'Test smart, not hard', by all means check your code coverage but take the results with a grain of salt, unless it's very important code that could be used in lots of things then anything around 70% is fine, write tests around the fragile bits (you should know what they are) or around the bits you think might change in the future (if someone changes that, it'll break everything, so I'll put in a test) and if you want your tests checking over give one of the other devs an e-mail.