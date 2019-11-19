# How things work, or should work...

###  In this section, I will try to explain how things work in my web app. It is a great opportunity to sharpen my writing skills, practising english, and writing some kind of documentation, which will be handy in the future.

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

## Registrate users:

I first created the login screen, just to make tests with that. I created a form in the index page, what will ask for a username, email, and password. 

Before I send the data with the script to the database, I have to check if everything is fine with those datas.
So I used vanilla Javascript for validating those inputs. 
I created 3 functions,
 
function checkUsername() will check if 

* The username is NOT null,
* The username is more than 10 characters

function checkPassword() will check if 

* The password is not empty,
* The password is more than x characters

function checkEmail() will check if 

* The email is not empty,
* The email is a valid email

functionValidate() will check if the other three functions returned true -> if it returned true, it will become true -> if this function returns as true, it will let submit the form to the PHP. 

Ok, so the action is POST, did not want to use GET method because the security. 
I stored the credentials in a variable, filtered the escape strings. 
If every cred. is set, than we create that database connection, and insert the data into the database.

`$sql = "INSERT INTO $dbname (felhnev, jelszo, email) values ('$username', SHA('$password'), '$email')";`

I'm using the old  **SHA() hashing** function built inside MYSQL, not inside PHP. This is a SHA-1 function, means it will produce a _160 bit hash value_, typically rendered as a hexadecimal number, **40 digits long**.
This is a little bit over dated, but it will work just fine in my project.

For sending emails, I'm using PHP mailers which will send an email to the user if the registration was successful.
If everything went fine, the user is **redirected** to the login screen.

## Getting the songs from the database and displaying them.

1. First thing to start the session. (very important, because without it, I'm not able to access the session variables where the user's data is stored)
2. I'm connecting to the database, I'm requiring my config.php file, where the credentials are and the connection is made.
`require_once('config.php');`

3. I have a html layout, where I simply insert a SQL query, for example :

`<?php $sql = "SELECT * FROM songs WHERE `genre` = 'Alternatív'  AND  approved = 1";`

this query is just getting all the info from the songs where genre is alternativ, but only if it is approved. (more about it in the admin section) 

4. I store the results in a variable, and I'm gonna fetch the associative array of it.
5. I'm echoing out the infos, inside a while cycle.

`<h2 class="nameButton"><?php echo $row['artist'];?></h2>
              <h4><?php echo $row['name']; ?></h4>
              <h2>Feltöltötte:  <?php echo $row['uploadedby']; ?></h4`

( I do this for every genre, manually writing the genre ) 
### Where do I store the music? 
I store it locally on the MAMP server. I'm storing only the path in the database (varchar) 👍 
### How can I access the music?
Well I had to tweak it with Jquery, it was not easy. Breathly, all I did was echoing out the filename (from the database) -> than on a button click, I'm going to search for that a tag's REF attribute., I store it in a variable, and pass it to the player's source attribute. It is the same way I can display the album cover in the player. (Little hacky, but I could not figure it out in another way 👎 )

`        var src = $(this).parent().find('a').attr('href');  
`

`        var k = $("#myaudio").attr("src", src);
`

### Uploading music 
On the profile page, you have the opportunity to upload music.
You will have to fill
* The name of the music
* The artist of the music
* Choose a genre from the given options
* Upload a cover image
* Upload the music file (mp3)
Than, on submit - running the php script where I will:
Create the database connection at first,
Checking if all inputs are filled out correctly,
Store the POST variables, escaping the strings,
I run a swich, what will give the chosen genre.
I make the target variable, which will store the path to the music folder in my server,
Same thing for albumcover img.
Now for the query, I used prepared statements, which will make it harder to make an SQL injection of sorts.

`if(move_uploaded_file($_FILES['musicUpLoad']['tmp_name'],$target) && (move_uploaded_file($_FILES['albumUpload']['tmp_name'],$targetForAlbum))) {
    $sql = "INSERT INTO songs (artist, name, genre, filename, covername, uploadedby, approved) VALUES (?, ?, ?, ?, ?, ?,?)";
    $stmt = mysqli_stmt_init($link);
    $approveStartValue = 0;
    if(!mysqli_stmt_prepare($stmt,$sql)){
        echo "SQL statement Failed";
    }
    else{
        mysqli_stmt_bind_param($stmt, "sssssss",$a,$mn,$g,$mfn,$c,$u,$approveStartValue);
        mysqli_stmt_execute($stmt);
        $result = mysqli_stmt_get_result($stmt);
    }
    header("Location: welcome.php");`

I also gave it a approvestarting value of 0, which means, that the admin will have to set it to 1, meaning it can be shown in the main page.

### Uploading profile picture:
The concept is almost the same with the music upload.
I create the db connection,
Check if file and form was submitted,
Set the name of the file to lowercase, and trim it ( I will need to access it, in the background of a div -> need to be trimmed.),
I set the target,

`if(move_uploaded_file($_FILES['profile_image']['tmp_name'],$target)){`
    `$sql = "UPDATE felhasznalo SET profile_image = '$profileImageName' WHERE id='$id'";`
    `if(mysqli_query($link,$sql)){`
        `echo "<script> alert('Sikeres feltöltés, jelentkezz be újra hogy megtekints az új profilképedet.')</script>."; `
        `header("Refresh:0 url=profile.php");`

    `}`
    `else{`
        `echo "<script> alert('Sikertelen)</script>.";`
    `}`
`}else{`
    `echo "<script> alert('Failed upload.')</script>";     `
    `header("Location: profile.php");`

`}`

