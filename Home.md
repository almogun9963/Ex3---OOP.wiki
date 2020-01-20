Welcome to the Ex3---OOP wiki, we glade you came :)!

in this project we used stuff from our last project, for more information please visit https://github.com/almogun9963/Ex2-OOP/wiki .

we took the last project and added a game, which we explain about in our README.md .
we got a jar who represent a server who gives us information about the robots, the fruits and the graph.
we decided to implement the game with random walk, although we know it is not optinal.

in this project we have 5 packages:

algorithms - which we took from our last project.
dataStructure - which we took from our last project and added init() function.
gameClient - which we created for this project. this package contains : 
         1.AlgoForGui - contain all the algorithms we use for the gui, this class extends  Thread.
         2.createObj - contain the init from json file.
         3.Fruit - contain all the information we get from the server (the jar file) about the fruits (for example 
         location of the fruit,type and more).
         4.GameServer - contail all the information we get from the server (about everything, for example all the 
         information about the fruits and robots).
         5.Graph_GUI - contain our gui implements, this class extends Thread.
         6.KML_Logger - create the kml file, we used jars that we found on the internet.
         7.MyGameGUI - contain our gui implements, this class extends Thread.
         8.Player - contain all the information we get from the server (the jar file) about the robots (for example 
         location of the robot ,speed and more).
         9.SimpleGameClient - which  we got from boaz and didnt change.
Tests - which containts all our junit testing.
utils - which containts Point3D and Range,that we got from boaz and we didnt change them, and StdDraw which  we added 
        function according to our needs.



