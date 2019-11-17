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