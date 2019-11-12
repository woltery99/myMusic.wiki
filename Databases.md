# Had to create a database.

 I've created 3 tables for the database, considering I will have a userbase, a table where I store the songs, and also a table for the newsletter subscriptions.

# USER DATABASE

1. First of all, every user will need a unique key, which represent the given user.(This is an auto incremented int)
2. Also , I added the credentials for every user, like username, password, email. (These are varchars)
3. I had to store the users' profile picture's path. (This is a varchar)
4. I also created a column for the time of the registration. (It's a timestamp of the current time and date.)
5. Wanted to add something extra, so I defined another column for the users' bio.

![](https://hyozew.sn.files.1drv.com/y4m96EH7Ke_mojr64bx-q_cyQu8-PpfBJ9xo5QF5Q_KVhyg_NzshipLQV64YHY7DFwRTALcDY2myuSu9ifdjAsEKcouza8LsgeQF9elMGBgNf_8xpmLBs6s8l2KKIG33fmQtPvrvFOdx4OZunjFV3IlXyvC97zU7iIEiZMzUbioLney7FG9m__rETlsavrtuW1RqT_lTB7ZJUBLP2GNeuAs7w?width=322&height=205&cropmode=none)

# NEWSLETTER DATABASE
## This was the most easiest of all, considering I needed only 2 columns.

1. I had to define the ID of every subscriptions, It is an auto incremented int.
2. Created another column, only for the email itself.(Varchar)

![](https://hiozew.sn.files.1drv.com/y4m7RjKDZpd2oB-7JGdj7gXI6nPJzq1S-cRGYji6GOWfj_W2u5STlGmhws7IdcAqEx5vTtCXnPWlYHyy_U0j70dsG23tjUaAy53wFOp_w4geRBktjoQOB-fM64IiCwGZBOIaqwU2ON-b9juHsfCrfKHQ4YZCC75OjRONHv-g2hSIOWRLMtGxLnXulxmWfGb2bHg3CXAweIzcZfjiV0OiQUNBw?width=279&height=78&cropmode=none)

# SONGS DATABASE
## This was the most tricky

1. As usual, defined the ID of every song, It is an auto incremented int.
2. I defined the artist name. (Varchar)
3. Created the name of the song itself. (Varchar)
4. Every music needs a genre. (Varchar)
5. I had to add another column, which is the path to reach the music. (Varchar)
6. The covername is storing the path for the image of the covers, which are shown at the main area of the webpage.
7. I wanted to add something unique so I added a column for the name of the user who uploaded it.
8. I added the Time, which is storing the time of the upload, It is a timestamp of the time it is uploaded.
9. Changed a bit the structure, so I had to add a tinyint, which is representing if it is approved or not, tinyint is just perfect for it, it stores 0 or 1.

![songs](https://jypitq.sn.files.1drv.com/y4mPlf7uwi6K0ONlGCOrGBGiMjwa5isQgu5t-3YOfO7JFIhtLHFe_FlfdeLlYCKGJAEdaR5MSfDJKpnbUmYk-i_fzhL02fQp3-dfDVjA8IYv8gt4ZPkBc9RF08tpV9PwzZCwu6Y-9N32zPCMalYZ3HWVZfO0FjOFXyIl4EK9uGjbTcGakW5OzoM-BwCHqW5oyWd56h-J1KywFDMwqknYyfPZA?width=291&height=251&cropmode=none)
