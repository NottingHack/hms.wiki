HMS includes a number of tests to help you check that the code you are writing is not introducing errors into the system.  To run the test your will need to install PHPUnit.

## Installation

First install PEAR.  On Ubuntu, this is as easy as installing the `php-pear` package.  Then at the command line, run

`pear upgrade PEAR`
`pear config-set auto_discover 1`
`pear install pear.phpunit.de/PHPUnit`

You may need to `sudo` each of those commands.

Now you need to check that PHPUnit is in the PHP include_path.  Browse to your info.php file, and check that your PHPUnit path is in the include_path.  If not, you will need to edit your php.ini

### Check your installation

Navigate to [[http://localhost/hms/test.php]], you should see a list of tests.

## Running the Tests