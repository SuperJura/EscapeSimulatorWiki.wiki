Lua Scripting Intro
In the Escape Simulator's Room Editor, you can add dynamic behaviors to your rooms in 2 ways. The default way of connecting objects, and the new Scripting way. You can even mix the two approaches if you need to. The code you will write is [Lua 5.2](https://www.lua.org/manual/5.2/) and is interpreted using [Moonsharp](https://www.moonsharp.org/about.html) interpreter.

# Script Object
In Room Editor, Scripting is exposed using a Logic element “Script”. When you place the object on the scene, you will have to attach a .lua script to it. In the Properties UI you can create a script if you don’t have one.
When you have selected a script, you can click the folder icon to open it in a text editor.

![Script Selector](https://github.com/SuperJura/EscapeSimulatorRoomEditorDocumentation/blob/main/pictures/scriptObjectSelector.png)
![Script Inspector](https://github.com/SuperJura/EscapeSimulatorRoomEditorDocumentation/blob/main/pictures/scriptObjectInspector.png)

The object has the same attributes as any other, most importantly, visibility. While the Script object is visible, the code will run. The moment it turns invisible, the code stops executing. This allows more flexibility which code should run and when.

