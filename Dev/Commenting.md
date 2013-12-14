We use [phpDocumentor](http://www.phpdoc.org/) to parse comments within the system and generate [automatic documentation](http://nottinghack.github.io/hms/).

Comments should follow these the rules outlined on the [phpDocumentor site](http://www.phpdoc.org/docs/latest/guides/index.html)

Any comments in a function use // (none of this silly # stuff that also works in PHP) these will not be parsed by phpDocumentor.

Functions should have header comments, these comments should take the form:

    //! Brief description of the function.
    /*!
        @param type $paramName Description of the param.
        @param type $param2Name Description of the param.
        @return type What it returns in different situations.
    */

e.g.

    //! Validation function to see if the user-supplied username is already taken.
    /*!
        @param array $check The username to check.
        @return bool True if the supplied username exists in the database (case-insensitive) registered to a different user, otherwise false.
    */
    public function checkUniqueUsername($check)

    //! Attempt to register a new member record.
    /*!
        @param array $data Information to use to create the new member record.
        @return array|null Array of details if the member record was created or didn't need to be, or null if member record could not be created.
    */
    public function registerMember($data)


Additionally, all .php files should contain the following summary after the opening <?:

    /**
     *
     * PHP 5
     *
     * Copyright (C) HMS Team
     *
     * Licensed under The MIT License
     * Redistributions of files must retain the above copyright notice.
     *
     * @copyright     HMS Team
     * @package       <path.to.dir.containing.file>
     * @license       MIT License (http://www.opensource.org/licenses/mit-license.php)
     */

The @package should be the path to the directory containing the file, seperated by dots, for example the file app/Controller/Component/AuthUtilComponent.php belongs to the app.Controller.Component package.