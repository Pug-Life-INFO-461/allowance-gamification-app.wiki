<html>

<head>
    <meta content="text/html; charset=UTF-8" http-equiv="content-type">
</head>

<body class="c27">
    <p class="c22">
        <h1>Verification Process</h1>
    </p>
    <p class="c22">
        <span class="c12">Verifications will be tested before each commit and after integrating new components into our application. When a
            component is done or assistance is requested on implementation issues, the person responsible should notify the
            team by sending a message on our Facebook messenger group. Any request for assistance about certain areas in
            code, the responsible team member will tell the team where to refer in the Github repo or send a code snippet
            in our #pug_life channel to get more specific help. Team members will respond back on messenger to verify that
            components are verified. In weekly meetups, a summary of development work will be held and any additional verification
            that has not been completed will be verified here. Following this system will allow us as a team to verify that
            our requirements for this application have been completed and function as expected.</span>
    </p>
    <p class="c16 c22">
        <span class="c12"></span>
    </p>
    <p class="c22">
        <span class="c7 c24">Testing Environment </span>
    </p>
    <p class="c22">
        <span class="c12">The tests will go in the order listed. Once the steps of test are verified or have failed, the testing environment
            will be reset. The test user account and the family group created in Firebase will be removed. This is required
            to create an account with the same email and password repeatedly. When the family group is deleted, all the sub
            tasks and rewards will also be removed.</span>
    </p>
    <p class="c22 c16">
        <span class="c12"></span>
    </p>
    <p class="c14 c16">
        <span class="c4"></span>
    </p>
    <p class="c14">
        <span class="c3 c25">Terminology</span>
    </p>
    <p class="c14">
        <span class="c3">User</span>
        <span class="c4">&nbsp;- Both Child user and Parent user</span>
    </p>
    <p class="c14">
        <span class="c3">Parent</span>
        <span class="c4">&nbsp;- Parent user, has admin privileges, can create and delete tasks and rewards.</span>
    </p>
    <p class="c14">
        <span class="c3">Child</span>
        <span class="c4">&nbsp;- Child User, limited privileges, can only accept tasks and redeem rewards</span>
    </p>
    <p class="c9">
        <span class="c4"></span>
    </p>
    <p class="c17">
        <span class="c3">Sign In</span>
    </p>
    <p class="c9">
        <span class="c2"></span>
    </p>
    <a id="t.e3509f79577248750c995d90be669a35be970e2a"></a>
    <a id="t.0"></a>
    <table class="c15">
        <tbody>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c13">
                        <span class="c8 c7">Requirements</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c13">
                        <span class="c8 c7">Verification</span>
                    </p>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">User must be able to click anywhere in the input fields (email and password) and type anything.</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <ol class="c11 lst-kix_jjqhf75kcy5a-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Click on input field (email and password)</span>
                        </li>
                        <li class="c0">
                            <span>Type </span>
                            <span class="c19">
                                <a class="c26" href="mailto:user@gmail.com">user@gmail.com</a>
                            </span>
                            <span class="c2">&nbsp;for the email and type &ldquo;password&rdquo; for password.</span>
                        </li>
                        <li class="c0">
                            <span>Verify that &ldquo;</span>
                            <span class="c19">
                                <a class="c26" href="mailto:user@gmail.com">user@gmail.com</a>
                            </span>
                            <span class="c2">&rdquo; is typed in the email field and there are eight characters typed in for password hidden
                                by eight of these characters, &ldquo;&bull;&rdquo;.</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span>There will be placeholder text in all input fields when the user has not typed anything. The email
                            input field will have the placeholder: &ldquo;</span>
                        <span class="c19">
                            <a class="c26" href="mailto:user@gmail.com">user@gmail.com</a>
                        </span>
                        <span class="c2">&rdquo; and the password input field will have the placeholder: &ldquo;password&rdquo;</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <ol class="c11 lst-kix_hq168pwoyjw7-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Observe the input fields without anything typed into them.</span>
                        </li>
                        <li class="c0">
                            <span>Verify that the input fields contain the placeholder text</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">When there is text typed into the input fields, the placeholder text should disappear. The replaced
                            text should be whatever the user has typed in.</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <ol class="c11 lst-kix_mqaoloukwtp-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Type anything in the input fields.</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Observe and verify that the placeholder text disappears wherever text is typed into input fields.</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">If the input fields are emptied when the user deletes all of its contents (e.g. hitting the backspace
                            to delete all text), then the placeholder text in the input fields reappear. </span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">Case 1: Variable Backspace</span>
                    </p>
                    <ol class="c11 lst-kix_3sk5msvdcahq-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Tap on any input field</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Type in anything</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Hit the backspace N (# of characters typed)</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that the original placeholder text reappears after backspace is hit N times</span>
                        </li>
                    </ol>
                    <p class="c5">
                        <span class="c2">Case 2: Delete all characters at once</span>
                    </p>
                    <ol class="c11 lst-kix_rl9xpfwbz39n-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Tap on any input field</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Type in anything</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Select all text by holding down and highlighting all</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Hit the backspace once</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that all text disappears and the placeholder text reappears</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">When login credentials are correct, pressing the login button will start up the spinner (shows verifying
                            buffering time to authenticate) and will display the task view and the task tab will be highlighted
                            on the bottom navigation bar.</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span>*Pre Requirement : There must be an account id: &ldquo;</span>
                        <span class="c19">
                            <a class="c26" href="mailto:newuser@gmail.com">newuser@gmail.com</a>
                        </span>
                        <span class="c2">&rdquo; pw: &ldquo;123456&rdquo;</span>
                    </p>
                    <ol class="c11 lst-kix_8fvzi4ifn4sg-0 start" start="1">
                        <li class="c0">
                            <span>Sign in with username &ldquo;</span>
                            <span class="c19">
                                <a class="c26" href="mailto:newuser@gmail.com">newuser@gmail.com</a>
                            </span>
                            <span class="c2">&rdquo; and password &ldquo;123456&rdquo;</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Hit the login button and observe that the spinner is running</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that the user is redirected to the task page and the task tab is highlighted on the bottom
                                navigation bar</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">When login credentials are incorrect (properly filled email but non incorrect input), pressing the
                            login button will start up the spinner (shows verifying buffering time to authenticate) and the
                            spinner disappears which then displays red text to notify the user that the authentication has
                            failed. The user stays on the sign in page and the red text disappears.</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span>*Pre Requirement : There must be an account id: &ldquo;</span>
                        <span class="c19">
                            <a class="c26" href="mailto:newuser@gmail.com">newuser@gmail.com</a>
                        </span>
                        <span class="c2">&rdquo; pw: &ldquo;123456&rdquo;</span>
                    </p>
                    <ol class="c11 lst-kix_kmwwk8w1aqs0-0 start" start="1">
                        <li class="c0">
                            <span>Type in incorrect email or pas</span>
                            <span>sword</span>
                            <span class="c2">&nbsp;fields after signing up for an account: email: &ldquo;newuser@gmail.com&rdquo; , password:&rdquo;1234&rdquo;</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Hit the login button and observe that the spinner is running</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that spinner to disappear and red text appears &ldquo;Authentication Failed&rdquo;</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify to see that the user is still on the sign in page and the red text disappears after a
                                while</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">When login credentials are typed incorrectly (invalid filled email), pressing the login button will
                            start up the spinner (shows verifying buffering time to authenticate) and the spinner disappears
                            which then displays red text to notify the user that &ldquo;You have entered an invalid email
                            address&rdquo;. The user stays on the sign in page and the red text disappears.</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span>*Pre Requirement : There must be an account id: &ldquo;</span>
                        <span class="c19">
                            <a class="c26" href="mailto:newuser@gmail.com">newuser@gmail.com</a>
                        </span>
                        <span class="c2">&rdquo; pw: &ldquo;123456&rdquo;</span>
                    </p>
                    <ol class="c11 lst-kix_kmwwk8w1aqs0-0" start="5">
                        <li class="c0">
                            <span class="c2">Type in invalid email field after signing up for an account - email: &ldquo;newuser.gmail.com&rdquo;
                                password: &ldquo;123456&rdquo;</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Hit the login button and observe that the spinner is running</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that spinner to disappear and red text appears &ldquo;You have entered an invalid email
                                address&rdquo;</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify to see that the user is still on the sign in page and the red text disappears after a
                                while</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">If nothing is entered into the input fields and the login button is pressed, red text should appear
                            notifying users which input fields are not completed or none of them are filled out.</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">Case 1: User is missing an input to login</span>
                    </p>
                    <ol class="c11 lst-kix_8vgsznb1g299-0 start" start="1">
                        <li class="c0">
                            <span>Type in login info in either one of </span>
                            <span class="c2">the inputs leaving one of them empty</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Press the login button</span>
                        </li>
                        <li class="c0">
                            <span>Verify that red text appears speci</span>
                            <span class="c2">fying either &ldquo;Email field is missing&rdquo; or &ldquo;Password field is missing&rdquo;</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that the user remains on the sign in page</span>
                        </li>
                    </ol>
                    <p class="c5">
                        <span class="c2">Case 2: User is missing both input fields (email and password)</span>
                    </p>
                    <ol class="c11 lst-kix_wq7sea7jxjy4-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Intentionally leave out both the email and password fields</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Press the login button</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that red text appears specifying that, &ldquo;Email and password is missing&rdquo;</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that the user remains on the sign in page</span>
                        </li>
                    </ol>
                </td>
            </tr>
        </tbody>
    </table>
    <p class="c9">
        <span class="c2"></span>
    </p>
    <p class="c17">
        <span class="c3">Sign Up</span>
    </p>
    <p class="c9">
        <span class="c2"></span>
    </p>
    <a id="t.e97b7f825008f26dec2533eecebbf75e6d2d2f87"></a>
    <a id="t.1"></a>
    <table class="c15">
        <tbody>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c13">
                        <span class="c8 c7">Requirements</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c13">
                        <span class="c8 c7">Verification</span>
                    </p>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">User must be able to click anywhere in the input fields (email, password, full name, family name)
                            and type anything.</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <ol class="c11 lst-kix_sv738kau1g0p-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Click on any input field</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Type in anything for the input fields.</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that whatever typed is shown is correctly shown in the input fields and the password is
                                hidden by N amount of &ldquo;&bull;&rdquo;.</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span>There will be placeholder text in all input fields when the user has not typed anything. The full
                            name input field will have &ldquo;first and last name&rdquo;, the group name input field will
                            have &ldquo;group name&rdquo;, email input field will have the placeholder: &ldquo;</span>
                        <span
                            class="c19">
                            <a class="c26" href="mailto:user@gmail.com">user@gmail.com</a>
                            </span>
                            <span class="c2">&rdquo;, the password input field will have the placeholder: &ldquo;password&rdquo;</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <ol class="c11 lst-kix_mpldbspgibb4-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Observe the input fields without anything typed into them.</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that the input fields contain the placeholder text</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">Below the input field for full name, there will be radio buttons for selected the type of user (parent
                            or child). None of them are checked at first, but pressing on one of them will fill the radio
                            button with blue color. Only one of them can be filled in at a time.</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <ol class="c11 lst-kix_okov8nhy8hwz-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Begin the signup process</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Observe that none of the radio buttons for type of user is filled in at first</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Touch the parent radio button to fill in for the parent</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that the parent radio button is filled in with blue</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Then touch the child radio button fill in for the parent</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify the child radio button is filled in with blue</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that only one could be filled in at a time</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">When there is text typed into the input fields, the placeholder text should disappear. The replaced
                            text should be whatever the user has typed in.</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <ol class="c11 lst-kix_yzwqz9bp0l4t-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Type anything in the input fields.</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Observe and verify that the placeholder text disappears wherever text is typed into input fields.</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">If the input fields are emptied when the user deletes all of its contents (e.g. hitting the backspace
                            to delete all text), then the placeholder text in the input fields reappear. </span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">Case 1: Variable Backspace</span>
                    </p>
                    <ol class="c11 lst-kix_e8bt60isp5q4-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Tap on any input field</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Type in anything</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Hit the backspace N (# of characters typed)</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that the original placeholder text reappears after backspace is hit N times</span>
                        </li>
                    </ol>
                    <p class="c5">
                        <span class="c2">Case 2: Delete all characters at once</span>
                    </p>
                    <ol class="c11 lst-kix_ijai6q7er4-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Tap on any input field</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Type in anything</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Select all text by holding down and highlighting all</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Hit the backspace once</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that all text disappears and the placeholder text reappears</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">When all valid inputs are correct, pressing the create button will start up the spinner (shows verifying
                            buffering time) and will display the task view and the task tab will be highlighted on the bottom
                            navigation bar.</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <ol class="c11 lst-kix_kn4x2biwp9np-0 start" start="1">
                        <li class="c0">
                            <span>Type in valid field names for all input fields (full name: Info-461-user, radio-button: parent,
                                group name: &ldquo;Avengers&rdquo; email: &ldquo;</span>
                            <span class="c19">
                                <a class="c26" href="mailto:user@gmail.com">user@gmail.com</a>
                            </span>
                            <span class="c2">&rdquo;, and password: &ldquo;123456&rdquo;)</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Hit the create button and observe that the spinner is running</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that the user is redirected to the task page and the task tab is highlighted on the bottom
                                navigation bar</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">If nothing is entered into the input fields and the create button is pressed, red text should appear
                            notifying users which input fields are not completed (or invalid) or none of them are filled
                            out.</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">Case 1: User is missing an input </span>
                    </p>
                    <ol class="c11 lst-kix_pnfpqime889p-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Type in sign up info in either one of the inputs leaving one of them empty</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Press the create button</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that red text appears specifying either &ldquo;Full name field is missing&rdquo; or &ldquo;User
                                type is missing&rdquo; or &ldquo;Group name field is missing&rdquo; or &ldquo;Email field
                                is missing&rdquo; or &ldquo;Password field is missing&rdquo; or a combination of them on
                                whichever is missing.</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that the user remains on the sign up page</span>
                        </li>
                    </ol>
                    <p class="c5">
                        <span class="c2">Case 2: User is missing all input fields (Full name, family name, email, and password)</span>
                    </p>
                    <ol class="c11 lst-kix_cmh9ednw55tq-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Intentionally leave out all of the input fields</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Press the create button</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that red text appears specifying users to &ldquo;Complete sign up process to create an
                                account&rdquo;</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that the user remains on the sign in page</span>
                        </li>
                    </ol>
                    <p class="c5">
                        <span class="c2">Case 3: User has inputted invalid input field (email)</span>
                    </p>
                    <ol class="c11 lst-kix_rmrxyfgozcvm-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Fill out all input fields but type in a invalid email &ldquo;usergmail.com&rdquo;</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Press the create button</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that red text appears specifying that the &ldquo;You have entered an invalid email address&rdquo;
                                appears</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that the user remains on the sign up page</span>
                        </li>
                    </ol>
                </td>
            </tr>
        </tbody>
    </table>
    <p class="c9">
        <span class="c4"></span>
    </p>
    <p class="c17">
        <span class="c8 c7">Bottom Navigation View</span>
    </p>
    <p class="c9">
        <span class="c2"></span>
    </p>
    <a id="t.42dad2c5d5663c6fc0cad209f7812872f857b68a"></a>
    <a id="t.2"></a>
    <table class="c15">
        <tbody>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c13">
                        <span class="c7 c8">Requirements</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c13">
                        <span class="c8 c7">Verification</span>
                    </p>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">User must be able to change views by clicking on the different icons </span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <ol class="c11 lst-kix_ersvxt1a851s-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Case 1</span>
                        </li>
                    </ol>
                    <ol class="c11 lst-kix_ersvxt1a851s-1 start" start="1">
                        <li class="c5 c10">
                            <span class="c2">User is on &ldquo;Rewards&rdquo; tab</span>
                        </li>
                        <li class="c5 c10">
                            <span class="c2">Click on the &lsquo;Task&rsquo; icon to navigate</span>
                        </li>
                        <li class="c5 c10">
                            <span class="c2">Verify the view changes to &lsquo;Task list view&rsquo;</span>
                        </li>
                    </ol>
                    <ol class="c11 lst-kix_ersvxt1a851s-0" start="2">
                        <li class="c0">
                            <span class="c2">Case 2</span>
                        </li>
                    </ol>
                    <ol class="c11 lst-kix_ersvxt1a851s-1 start" start="1">
                        <li class="c5 c10">
                            <span class="c2">User is on &ldquo;Task&rdquo; tab</span>
                        </li>
                        <li class="c5 c10">
                            <span class="c2">Click on the &lsquo;Rewards&rsquo; icon to navigate</span>
                        </li>
                        <li class="c5 c10">
                            <span class="c2">Verify the view changes to &lsquo;Task list view&rsquo;</span>
                        </li>
                    </ol>
                </td>
            </tr>
        </tbody>
    </table>
    <p class="c9">
        <span class="c4"></span>
    </p>
    <p class="c9">
        <span class="c4"></span>
    </p>
    <p class="c17">
        <span class="c3 c25">TASK - Parent View</span>
    </p>
    <p class="c9">
        <span class="c8 c7"></span>
    </p>
    <a id="t.b702e98e4e900f78d3930509d06a5becbf7dc64d"></a>
    <a id="t.3"></a>
    <table class="c15">
        <tbody>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c13">
                        <span class="c8 c7">Requirements</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c13">
                        <span class="c8 c7">Verification</span>
                    </p>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span>For creating tasks </span>
                        <span class="c18 c7">parents</span>
                        <span>&nbsp;click the </span>
                        <span class="c7 c18">Add</span>
                        <span>&nbsp;sign </span>
                        <span class="c7">&lsquo;+&rsquo;</span>
                        <span class="c2">&nbsp;which takes them a form to fill out:</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c7">*Pre condition:</span>
                        <span class="c2">&nbsp;user(Parent) have to be in Task tab in the bottom navigation </span>
                    </p>
                    <ol class="c11 lst-kix_ganesnhx0aa9-0 start" start="1">
                        <li class="c0">
                            <span>Click &lsquo;</span>
                            <span class="c7">+</span>
                            <span class="c2">&rsquo; and go to create task view</span>
                        </li>
                        <li class="c0">
                            <span>Write `</span>
                            <span class="c18">Clean Room</span>
                            <span>` with 50 points and a &lsquo;</span>
                            <span class="c18">how-to</span>
                            <span class="c2">&rsquo; description that task </span>
                        </li>
                        <li class="c0">
                            <span>Click </span>
                            <span class="c8 c7">&lsquo;Save&rsquo;</span>
                        </li>
                        <li class="c0">
                            <span class="c18 c7">Verify</span>
                            <span>&nbsp;a task with title &lsquo;Clean Room&rsquo; with 50 points and description is showing in
                                the </span>
                            <span class="c7">unclaimed</span>
                            <span class="c2">&nbsp;task list </span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c17">
                        <span>Parent is able to </span>
                        <span>Click </span>
                        <span class="c7">&lsquo;delete&rsquo;</span>
                        <span>&nbsp;to delete task</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c7">*Pre Requirement </span>
                        <span class="c2">: There must be one or more tasks created.</span>
                    </p>
                    <ol class="c11 lst-kix_dh5nvul28ilm-0 start" start="1">
                        <li class="c0">
                            <span>Click on </span>
                            <span class="c7">&lsquo;task&rsquo;</span>
                            <span class="c2">&nbsp;for detailed view </span>
                        </li>
                        <li class="c0">
                            <span class="c2">Parent is redirected to detail view</span>
                        </li>
                        <li class="c0">
                            <span>From detailed view click &lsquo;</span>
                            <span class="c7">X</span>
                            <span class="c2">&rsquo; on top right</span>
                        </li>
                        <li class="c0">
                            <span>Parent is redirected to </span>
                            <span class="c18 c7">unclaimed</span>
                            <span class="c2">&nbsp;tasks list view</span>
                        </li>
                        <li class="c0">
                            <span class="c18 c7">Verify</span>
                            <span>&nbsp;the deleted task is gone from tasks list</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">View Task Details</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c7">*Pre Condition</span>
                        <span class="c2">: There must be one or more tasks that are already created </span>
                    </p>
                    <ol class="c11 lst-kix_1mztn93xd4hw-0 start" start="1">
                        <li class="c0">
                            <span>Click on </span>
                            <span>&lsquo;task&rsquo;</span>
                            <span class="c2">&nbsp;for detailed view of the task </span>
                        </li>
                        <li class="c0">
                            <span class="c7">Verify</span>
                            <span class="c2">&nbsp;that a parent can see a detailed information about selected task</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">If there are more tasks on the screen, the parent is able to scroll on the list and view more tasks</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <ol class="c11 lst-kix_g1wr14ybpj9r-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Create 4 or more tasks with names &ldquo;task 1&rdquo;, &ldquo;task 2&rdquo;, &ldquo;task 3&rdquo;,
                                &ldquo;task 4&rdquo;.</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that parent can scroll down the list and view more tasks</span>
                        </li>
                    </ol>
                </td>
            </tr>
        </tbody>
    </table>
    <p class="c9">
        <span class="c2"></span>
    </p>
    <p class="c17">
        <span class="c3">TASK - Child View</span>
    </p>
    <p class="c9">
        <span class="c2"></span>
    </p>
    <a id="t.e33ebde5052c39826a13b39caf792f2a15cec3d0"></a>
    <a id="t.4"></a>
    <table class="c15">
        <tbody>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c13">
                        <span class="c8 c7">Requirements</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c13">
                        <span class="c8 c7">Verification</span>
                    </p>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">View Task Details</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span>*</span>
                        <span class="c7">Pre Requirement</span>
                        <span class="c2">: There must be one or more tasks created.</span>
                    </p>
                    <p class="c5 c16">
                        <span class="c2"></span>
                    </p>
                    <ol class="c11 lst-kix_vj20mfmvan7v-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Click on &lsquo;task&rsquo; for detailed view of the task </span>
                        </li>
                        <li class="c0">
                            <span class="c7">Verify</span>
                            <span class="c2">&nbsp;that a child can see a detailed information about selected task</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">If there are more tasks on the screen, the user is able to scroll on the list and view more tasks</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <ol class="c11 lst-kix_d58ufohf3rt2-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Create 4 or more tasks</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that child can scroll down the list and view more tasks</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span>Child can </span>
                        <span class="c7">Accept</span>
                        <span class="c2">&nbsp;a Task</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c7">*Pre condition: </span>
                        <span class="c2">There must be one or more task created to choose from. </span>
                    </p>
                    <ol class="c11 lst-kix_aokf7na8bjqz-0 start" start="1">
                        <li class="c0">
                            <span>Click </span>
                            <span class="c7">&lsquo;Accept&rsquo;</span>
                            <span class="c2">&nbsp;to accept</span>
                        </li>
                        <li class="c0">
                            <span>Verify that task is opened in </span>
                            <span class="c7">in-progress mode&rsquo;</span>
                            <span class="c2">&nbsp;</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span>Child can only </span>
                        <span class="c7">Accept</span>
                        <span class="c2">&nbsp;one task at a time</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span>*</span>
                        <span class="c7">Pre Requirement :</span>
                        <span class="c2">&nbsp;There must be one or more tasks created.</span>
                    </p>
                    <ol class="c11 lst-kix_d8ab4gcxldl1-0 start" start="1">
                        <li class="c0">
                            <span class="c2">A child will select a task and be redirected to a detailed view</span>
                        </li>
                        <li class="c0">
                            <span>A child will click on </span>
                            <span class="c8 c7">&lsquo;accept&rsquo;</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Once a child accepts one task the rest of the available tasks are disabled for clicks for that
                                child only. </span>
                        </li>
                        <li class="c0">
                            <span class="c7">Verify</span>
                            <span class="c2">&nbsp;the rest of the tasks is disabled for clicks. </span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span>Once a child </span>
                        <span class="c7">Accepted</span>
                        <span class="c2">&nbsp;a task it will disappear from available task list view</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c7">*Pre Requirement :</span>
                        <span class="c2">&nbsp;There must be one or more tasks created with name &ldquo;task 1&rdquo;.</span>
                    </p>
                    <ol class="c11 lst-kix_uhxb7ywye844-0 start" start="1">
                        <li class="c0">
                            <span class="c2">A child will select a task and be redirected to a detailed view</span>
                        </li>
                        <li class="c0">
                            <span>Click </span>
                            <span class="c7">&lsquo;accept&rsquo;</span>
                            <span class="c2">&nbsp;</span>
                        </li>
                        <li class="c0">
                            <span>The child enters &lsquo;</span>
                            <span class="c7">In Progress</span>
                            <span class="c2">&rsquo; mode</span>
                        </li>
                        <li class="c0">
                            <span>Verify using another Child account that &lsquo;task 1&rsquo; is not visible on tasks list</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span>A child can mark task as &lsquo;</span>
                        <span class="c7">completed&rsquo;</span>
                        <span>&nbsp;while in &lsquo;</span>
                        <span class="c7">In Progress</span>
                        <span class="c2">&rsquo; mode</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c7">*Pre Requirement </span>
                        <span class="c2">: There must be one or more tasks created.</span>
                    </p>
                    <ol class="c11 lst-kix_kcft4k5o2u88-0 start" start="1">
                        <li class="c0">
                            <span class="c2">A child clicks on task for detail view</span>
                        </li>
                        <li class="c0">
                            <span>A child click </span>
                            <span class="c8 c7">&lsquo;accept&rsquo;</span>
                        </li>
                        <li class="c0">
                            <span>The child enters &lsquo;</span>
                            <span class="c7">In Progress</span>
                            <span class="c2">&rsquo; mode</span>
                        </li>
                        <li class="c0">
                            <span>Click &lsquo;</span>
                            <span class="c7">Completed</span>
                            <span class="c2">&rsquo; while in &lsquo;In Progress&rsquo; mode to notify parent that task has been completed</span>
                        </li>
                        <li class="c0">
                            <span>Verify that specific task is added to the </span>
                            <span class="c7">completed</span>
                            <span class="c2">&nbsp;tasks list that both parents and child can be able to see. </span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span>A child can </span>
                        <span class="c7">cancel</span>
                        <span>&nbsp;in progress task while in &lsquo;</span>
                        <span class="c7">In Progress&rsquo;</span>
                        <span class="c2">&nbsp;mode</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c7">*Pre condition:</span>
                        <span>&nbsp;a task has to be accepted and user has to be &lsquo;</span>
                        <span class="c7">In Progress&rdquo;</span>
                        <span class="c2">&nbsp;mode</span>
                    </p>
                    <ol class="c11 lst-kix_9d5gnr7tzztd-0 start" start="1">
                        <li class="c0">
                            <span>Click </span>
                            <span class="c7">&lsquo;Cancel&rsquo;</span>
                            <span>&nbsp;while </span>
                            <span class="c7">In-Progress</span>
                            <span>&nbsp;mode to not commit to that task and put that task back into the &lsquo;</span>
                            <span class="c7">Unclaimed&rsquo;</span>
                            <span class="c2">&nbsp;list.</span>
                        </li>
                        <li class="c0">
                            <span>Programmatically verify that task has been put back by checking the &lsquo;</span>
                            <span class="c7">Unclaimed&rsquo;</span>
                            <span class="c2">&nbsp;to-do list &nbsp;and ensure that task is unclaimed</span>
                        </li>
                        <li class="c0">
                            <span>Visually</span>
                            <span class="c7">&nbsp;</span>
                            <span>verify</span>
                            <span>&nbsp;that task is in the </span>
                            <span class="c7">&lsquo;Unclaimed&rsquo;</span>
                            <span class="c2">&nbsp;list </span>
                        </li>
                    </ol>
                </td>
            </tr>
        </tbody>
    </table>
    <p class="c9">
        <span class="c2"></span>
    </p>
    <p class="c17">
        <span class="c3">Reward - Parent View</span>
    </p>
    <p class="c9">
        <span class="c2"></span>
    </p>
    <a id="t.55dc35d2c7a3e7eedd7cbede16137c9513d17e0f"></a>
    <a id="t.5"></a>
    <table class="c15">
        <tbody>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c13">
                        <span class="c8 c7">Requirements</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c13">
                        <span class="c8 c7">Verification</span>
                    </p>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span>For creating reward </span>
                        <span class="c18 c7">parents</span>
                        <span>&nbsp;click the </span>
                        <span class="c18 c7">Add</span>
                        <span>&nbsp;sign </span>
                        <span class="c7">&lsquo;+&rsquo;</span>
                        <span class="c2">&nbsp;which takes them a form to fill out:</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c7">*Pre condition:</span>
                        <span class="c2">&nbsp;user(Parent) have to be in Reward tab in the bottom navigation </span>
                    </p>
                    <ol class="c11 lst-kix_s3mv81s6tveb-0 start" start="1">
                        <li class="c0">
                            <span>Click &lsquo;</span>
                            <span class="c7">+</span>
                            <span class="c2">&rsquo; and go to create reward view</span>
                        </li>
                        <li class="c0">
                            <span>Write `</span>
                            <span class="c18">Visit Zoo</span>
                            <span class="c2">` with 50 points </span>
                        </li>
                        <li class="c0">
                            <span>Click </span>
                            <span class="c8 c7">&lsquo;Save&rsquo;</span>
                        </li>
                        <li class="c0">
                            <span class="c18 c7">Verify</span>
                            <span>&nbsp;a task with title &lsquo;</span>
                            <span class="c18">Visit Zoo</span>
                            <span>&rsquo; with 50 points and description is showing in the </span>
                            <span class="c7">unclaimed</span>
                            <span class="c2">&nbsp;task list </span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c17">
                        <span>Parent is able to Click </span>
                        <span class="c7">&lsquo;delete&rsquo;</span>
                        <span class="c2">&nbsp;to delete reward</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c7">*Pre Requirement </span>
                        <span class="c2">: There must be one or more reward created.</span>
                    </p>
                    <ol class="c11 lst-kix_mif9v687saxn-0 start" start="1">
                        <li class="c0">
                            <span>Click on </span>
                            <span class="c7">&lsquo;reward&rsquo;</span>
                            <span class="c2">&nbsp;</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Parent is redirected to detail view</span>
                        </li>
                        <li class="c0">
                            <span>From detailed view click &lsquo;</span>
                            <span class="c7">X</span>
                            <span class="c2">&rsquo; on top right</span>
                        </li>
                        <li class="c0">
                            <span>Parent is redirected to </span>
                            <span class="c18 c7">unclaimed</span>
                            <span class="c2">&nbsp;reward list view</span>
                        </li>
                        <li class="c0">
                            <span class="c18 c7">Verify</span>
                            <span>&nbsp;the deleted reward is gone from reward list</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">View reward Details</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c7">*Pre Condition</span>
                        <span class="c2">: There must be one or more reward that are already created </span>
                    </p>
                    <ol class="c11 lst-kix_ehvokz1xmj2z-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Click on &lsquo;reward&rsquo; for detailed view of the task </span>
                        </li>
                        <li class="c0">
                            <span class="c7">Verify</span>
                            <span class="c2">&nbsp;that a parent can see a detailed information about selected reward</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">If there are more reward on the screen, the parent is able to scroll on the list and view more reward</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <ol class="c11 lst-kix_xsp09nq2g01r-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Create 4 or more reward with names &ldquo;reward 1&rdquo;, &ldquo;reward 2&rdquo;, &ldquo;reward
                                3&rdquo;, &ldquo;reward 4&rdquo;.</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that parent can scroll down the list and view more reward</span>
                        </li>
                    </ol>
                </td>
            </tr>
        </tbody>
    </table>
    <p class="c9">
        <span class="c2"></span>
    </p>
    <p class="c17">
        <span class="c3">Reward- Child View</span>
    </p>
    <p class="c9">
        <span class="c2"></span>
    </p>
    <a id="t.e1fb5eb77564c605d203337fca7d5397e5f51635"></a>
    <a id="t.6"></a>
    <table class="c15">
        <tbody>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c13">
                        <span class="c8 c7">Requirements</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c13">
                        <span class="c8 c7">Verification</span>
                    </p>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">View earned points</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <ol class="c11 lst-kix_u8uqp5nwooaw-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Case 1 - No Points</span>
                        </li>
                    </ol>
                    <ol class="c11 lst-kix_u8uqp5nwooaw-1 start" start="1">
                        <li class="c5 c10">
                            <span class="c2">Click on &lsquo;reward&rsquo; tab</span>
                        </li>
                        <li class="c5 c10">
                            <span class="c7">Verify</span>
                            <span class="c2">&nbsp;that a child can see a earned reward points above the list of rewards. It will be 0</span>
                        </li>
                    </ol>
                    <ol class="c11 lst-kix_u8uqp5nwooaw-0" start="2">
                        <li class="c0">
                            <span class="c2">Case 2 - earned 50 points</span>
                        </li>
                    </ol>
                    <p class="c5">
                        <span class="c7">*Pre Requirement:</span>
                        <span class="c2">&nbsp;Child must have completed a task of 50 points</span>
                    </p>
                    <ol class="c11 lst-kix_u8uqp5nwooaw-1" start="3">
                        <li class="c5 c10">
                            <span class="c2">Click on &lsquo;reward&rsquo; tab</span>
                        </li>
                        <li class="c5 c10">
                            <span class="c7">Verify</span>
                            <span class="c2">&nbsp;that a child can see a earned reward points above the list of rewards of 50 points</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">View Reward Details</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span>*</span>
                        <span class="c7">Pre Requirement</span>
                        <span class="c2">: There must be one or more reward created.</span>
                    </p>
                    <p class="c5 c16">
                        <span class="c2"></span>
                    </p>
                    <ol class="c11 lst-kix_u8uqp5nwooaw-0" start="3">
                        <li class="c0">
                            <span class="c2">Click on &lsquo;reward&rsquo; for detailed view of the reward </span>
                        </li>
                        <li class="c0">
                            <span class="c7">Verify</span>
                            <span class="c2">&nbsp;that a child can see a detailed information about selected reward</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">If there are more tasks on the screen, the child is able to scroll on the list and view more tasks</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <ol class="c11 lst-kix_xt6lvhkinbjb-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Create 4 or more tasks</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that child can scroll down the list and view more reward</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span>Child can </span>
                        <span class="c7">Redeem</span>
                        <span class="c2">&nbsp;a reward</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c7">*Pre condition: </span>
                        <span class="c2">There must be one or more reward created to choose from. </span>
                    </p>
                    <p class="c5">
                        <span class="c2">Case 1 - has enough points</span>
                    </p>
                    <ol class="c11 lst-kix_jqut4gn1jrby-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Click on reward of 50 points</span>
                        </li>
                        <li class="c0">
                            <span>Click </span>
                            <span class="c7">&lsquo;Redeem&rsquo;</span>
                            <span class="c2">&nbsp;to accept</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that the redeemed reward is visible in &ldquo;redeemed&rdquo; tab</span>
                        </li>
                    </ol>
                    <p class="c5">
                        <span class="c2">Case 2 - Not enough points</span>
                    </p>
                    <ol class="c11 lst-kix_ticjc5lqbndw-0 start" start="1">
                        <li class="c0">
                            <span class="c2">Click on reward of 50 points</span>
                        </li>
                        <li class="c0">
                            <span>Click </span>
                            <span class="c7">&lsquo;Redeem&rsquo;</span>
                            <span class="c2">&nbsp;to accept</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify user popup shows with message &lsquo;Not enough points to redeem&rsquo;</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Child is able to click dismiss on the bottom of the popup</span>
                        </li>
                        <li class="c0">
                            <span>Popup is dismissed and child is back at reward list view</span>
                        </li>
                    </ol>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span>Once a child </span>
                        <span class="c7">Redeems</span>
                        <span class="c2">&nbsp;a task it will disappear from available reward list view</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c7">*Pre Requirement :</span>
                        <span class="c2">&nbsp;There must be one or more reward created with name &ldquo;reward 1&rdquo;. The child has enough
                            points to redeem the reward.</span>
                    </p>
                    <ol class="c11 lst-kix_so0102nhap03-0 start" start="1">
                        <li class="c0">
                            <span class="c2">A child will select a reward and be redirected to a detailed view</span>
                        </li>
                        <li class="c0">
                            <span>Click </span>
                            <span class="c7">&lsquo;Redeem&rsquo;</span>
                            <span class="c2">&nbsp;</span>
                        </li>
                        <li class="c0">
                            <span class="c2">The child is redirected to redeemed tab</span>
                        </li>
                        <li class="c0">
                            <span>Verify using another Child account that &lsquo;reward 1&rsquo; is not visible on available reward
                                list view</span>
                        </li>
                    </ol>
                </td>
            </tr>
        </tbody>
    </table>
    <p class="c9">
        <span class="c2"></span>
    </p>
    <p class="c9">
        <span class="c2"></span>
    </p>
    <p class="c9">
        <span class="c2"></span>
    </p>
    <p class="c17">
        <span class="c8 c7">Profile View</span>
    </p>
    <p class="c9">
        <span class="c2"></span>
    </p>
    <a id="t.552280b15fa2909c5579c9ab8eb13d535dc0a393"></a>
    <a id="t.7"></a>
    <table class="c15">
        <tbody>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c13">
                        <span class="c8 c7">Requirements</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c13">
                        <span class="c8 c7">Verification</span>
                    </p>
                </td>
            </tr>
            <tr class="c6">
                <td class="c1" colspan="1" rowspan="1">
                    <p class="c5">
                        <span class="c2">User is able to scroll and view user profile</span>
                    </p>
                </td>
                <td class="c1" colspan="1" rowspan="1">
                    <ol class="c11 lst-kix_vvfdlas7u7df-0 start" start="1">
                        <li class="c0">
                            <span>Nativagate to the &lsquo;Profile&rsquo; view located in the top right corner kebab menu icon
                                </span>
                            <span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 21.55px; height: 21.55px;">
                                <img alt="" src="images/image1.png" style="width: 21.55px; height: 21.55px; margin-left: 0.00px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);"
                                    title="">
                            </span>
                        </li>
                        <li class="c0">
                            <span class="c2">Observe that the user is redirected to the profile view</span>
                        </li>
                        <li class="c0">
                            <span class="c2">Verify that the user profile is visible ( gravatar image, name and email) </span>
                        </li>
                    </ol>
                </td>
            </tr>
        </tbody>
    </table>
    <p class="c9">
        <span class="c2"></span>
    </p>
    <p class="c9">
        <span class="c2"></span>
    </p>
    <p class="c9">
        <span class="c2"></span>
    </p>
    <p class="c9">
        <span class="c2"></span>
    </p>
    <div class="c21">
        <p class="c5">
            <a href="#cmnt_ref1" id="cmnt1">[a]</a>
            <span class="c2">think the person you are talking to is blind</span>
        </p>
    </div>
    <div class="c21">
        <p class="c5">
            <a href="#cmnt_ref2" id="cmnt2">[b]</a>
            <span class="c2">create verification with multiple phones at once to make sure other phones update as well.</span>
        </p>
    </div>
</body>

</html>