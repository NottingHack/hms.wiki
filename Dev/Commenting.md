# Commenting

We use Doxygen to parse comments within the system.

Comments should follow these rules:

Any comments in a function use // (none of this silly # stuff that also works in PHP) these will not be parsed by doxygen.

Functions should have header comments, these comments should take the form:

    //! Brief description of the function.
    /*!
        @param type $paramName Description of the param.
        @param type $param2Name Description of the param.
        @retval type What it returns in different situations.
    */

e.g.

    //! Validation function to see if the user-supplied username is already taken.
    /*!
        @param array $check The username to check.
        @retval bool True if the supplied username exists in the database (case-insensitive) registered to a different user, otherwise false.
    */
    public function checkUniqueUsername($check)

    //! Attempt to register a new member record.
    /*!
        @param array $data Information to use to create the new member record.
        @retval mixed Array of details if the member record was created or didn't need to be, or null if member record could not be created.
    */
    public function registerMember($data)
