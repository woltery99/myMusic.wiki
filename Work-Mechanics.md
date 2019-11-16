# How things work, or should work...

###  In this section, I will try to explain how things work in my web app. It is a great opportunity to sharpen my writing skills, practising english, and writing some kind of documentation, which will be handy in the future.

***

## Logging users in:

First things first, I created a database for the application, it contains the main datas of the user, and the songs etc.

1.  I have a login layout, where there are 2 input fields, which are holding the user **login credentials.**
2.  On submit, It will call a login.php script, where the credentials will be **stored as POST variables.**

`$username = mysqli_real_escape_string($conn,$_POST['username']); //A form-ba beírt felhasználónév`

`$password = mysqli_real_escape_string($conn,$_POST['password']); //A form-ba beírt jelszó`

3.  The script will run, - creating the **connection** between the database.
4.  If the connection is ok, It will run a query, where it **checks**, if in the db there is the username - password key pair.

`$sql = "SELECT * FROM felhasznalo WHERE felhnev = '$username' AND jelszo = SHA('$password')";`

`if(mysqli_num_rows($result) == 1)`


5. If there's a match, I **fetch** the values from the database, and store them now in **sessions**.

`$username = $row["felhnev"];
            $passord = $row["jelszo"];
            $time = $row["time"];
            $id = $row["id"];
            $profpic = $row["profile_image"];
            $bio = $row["bio"];
            session_start();
            $_SESSION['username'] = $username;
            $_SESSION['password'] = $passord;
            $_SESSION['time'] = $time;
            $_SESSION['id'] = $id;
            $_SESSION['profpic'] = $profpic;
            $_SESSION['bio'] = $bio;`

_sorry about the bad indenting, git's fault_

6. If it is all fine, I will let the user to go to the welcome page of the web application.
7. If there's no match, I redirect the user to a page saying the credentials are not good.