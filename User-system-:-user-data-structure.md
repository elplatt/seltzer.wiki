The user_data() function returns an array of user data structures.  The format of a user data structure is:

    $user = array(
        'cid' => _The user's contact id_
        , 'username' => _The user's login name_
        , 'salt' => _A random string for added password security_
        , 'hash' => _The sha1 hash of the user's salt and password_
    );