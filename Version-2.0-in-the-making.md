Hello there! Today is **February 6, 2024** and I have made a rough outline of my plans heading for Version 2, _The File Handling Update_. If we were to say that the existing Version (aka the first version I made) is called Version 1, then here are my plans (in short, because I may come up with more stuff as I go):

* _Version 1.1_: I will add a "Sign up" choice, which creates a user account (_if_ the user wants to save their progress). The program will count the score and at the end of the game it will save the score in a text file (If the file doesn't exist, it will be created. If it exists, it will be edited).

* _Version 1.2_: I will add a "Sign in" choice. The program will check if the account already exists and import the data from there, only to edit it as the user plays. In addition to this, the "Sign up" choice will be edited, so that if the username already exists, the program prompts the user to either change the username or sign in to the previous username.

* _Version 1.3_: I will add a "I don't remember" choice. If the user does not remember whether they already have an account or not, the program takes the username and searches the text file to see if there is an existing user there. If there is, it offers the user the choice to reset their password if they have forgotten it. If there isn't, it prompts the user to create a new account with this name.

* _Version 1.4_: At the start of every game, the user gets a menu: 1.Play, 2.Sign out, 3.Delete account, 4.See account stats

* _Version 1.5_: Make it so that the password is not visible to the user. Also, add stuff to the user account, like "Last time played" or "Total hours played". Moreover, add an additional key to the account so that if the user forgets their password, they have to give their key to do so (in case someone _thought_ they had an account with a specific username but didn't and there was someone else who had an account with that username)

* _Version 1.6_: Let the user choose the difficulty (Easy, Medium, Hard) that is based on the number of characters they must guess. Add more phrases. Also, see why some phrases are used more often than others and fix the bug (because it is driving me mad)

This is what I have thought so far. I might add to these versions. Once I have done all of them and patched some stuff, I will rename the latest version as "Version 2.0". However, I will try to fork that first repository or make a different python file so that both Version 1.0 and Version 2.0 exist at the same time. I will think about keeping all the other "sub-versions" in case they are needed.