# Development Blog #3 11/1/17
### Progress so far
User authentication and registration is completed. It was a little easier than I imagined due to Symfony handling some of the back-end logic. As of right now, I have started projecting a list of the users from the database using a javascript-written plugin known as Jsgrid.

Progress is picking up its pace as I am starting to get used to this framework and its many components. I no longer have to read the documentation to implement simple features anymore; which will speed development along nicely.

My only complaint with Symfony is the use of Twig, the template markup component. It is a little too frustrating to use in place of basic HTML as it has, so far, not proved to be more reliable than its counterpart. 

Other than that, Symfony's components are extremely useful and I look forward to using some more of them. After I have fully implemented the user list, I plan on creating another branch to try my hand at the Mailer component. Good luck to me on that.

Hunter

EOF
***
# Development Blog #2 10/28/17
### Progress so far
I started today programming the registration. Due to the fact I couldn't configure the registration controller to accept the UserPasswordEncoder as an argument (Needed a value other than NULL), I decided to manually encrypt the password instead of Symfony doing it for me. 

Once I committed to encrypting the user's password in the controller, it was smooth sailing from there. I could finally test database connections (all connections are good) and actually register users.

However, I am not certain encrypting passwords in the Controller is as safe as Symfony encrypting it for me. I will have to ask somebody for a second opinion on that matter. I am going to add that to my to-do list so I don't forget it.

Hunter

EOF
***
# Development Blog #1 10/28/17

This is the start of my development blog. I will try and mainly focus on features, high-level functions added, overall progress, confusion, thoughts, etc...

My main goal of this project is to manage all users under the Imagine if guild and to schedule guild events i.e. when the guild raids and what games we are in so far.

This project is currently being built using PHP and MySQL. I have only done a little PHP so this project is already going to be a challenge. Luckily, the php.net website is full of good documentation. After lots of searching and testing, I've decided to use Symfony, a collection of PHP Components and a web framework, to build this project because PHP is a very easy language to put onto a server (so I've heard). I currently am renting a server that I can export this project onto to go live. I have tried to export a .NET project onto the server with no such luck. 

The main difference between a .NET project and a Symfony project is the amount of work I have to put into the project in order to start one. With the .NET Framework, you can start a project with a template that already has the user authentication done. With this Symfony project, it took me 2 days to finish the user registering functionality; the login check is still not done.

I am making great progress with learning a new framework and creating this project. However, I need to start committing my time throughout each day to plan, code and deliver this project. This is no longer about making a project to make a project. This is for my future. I cannot waste any time with this project.

And also this project is for my friend who needs it.

Hunter

EOF


