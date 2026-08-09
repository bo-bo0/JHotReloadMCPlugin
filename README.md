<div align="center">
    <img src="reporesources/logo.png" width="200" alt="JHotReload MCreator Plugin logo">
</div>

<h1 align="center">JHotReload MCreator Plugin</h1>

<b>MCreator supported versions</b>: <code>2026.2</code>

<strong>JHotReload for MCreator</strong> lets you manually change variable values while Minecraft is running without having to restart the game.

This is especially useful while balancing or testing things such as:
<ul>
    <li>Damage values</li>
    <li>Health</li>
    <li>Speeds</li>
    <li>Chances and probabilities</li>
    <li>Any other value that would normally require changing a procedure and restarting the client</li>
</ul>


<h4 align="center">Installation</h4>
<ol>
    <li>Download the plugin</li>
    <li>Make sure Java plugins are enabled, then restart MCreator</li>
    <li>Add the plugin through MCreator's plugin manager</li>
    <li>Enable the JHotReload API in your workspace settings</li>
</ol>

<h4 align="center">How to use it</h4>
When you want a variable whose value can be manually changed while Minecraft is running, declare it as a Hot Variable instead of a normal one. And that's it! Now you can change its value at runtime. 

A Hot Variable can be both delcared in procedures and custom code.
See <a href="#procedures"><b>Procedures</b></a>.
See <a href="https://github.com/bo-bo0/JHotReload#htui"><b>Custom Code</b></a>.

But how do you actually change its value? 
See <a href="#editor"><b>Hot Variables Editor</b></a>.

Should you always keep it active?
See <a href="#wactivate"><b>When to activate it</b></a>

<h4 align="center" id="editor">Hot Variables Editor</h4>

You can access the editor from the setting <code>JHotReload → Open hot variables</code> or by pressing the button in the toolbar:

<div align="center">
    <img src="reporesources/variables_button.png" alt="Hot Variables Editor button">
</div>

<br>

Once you do, this window will pop up:

<div align="center">
    <img src="reporesources/just_opened_editor.png" alt="Hot Variables Editor window opened" width="400">
</div>

On the left side, under <code>JHotReload</code>, you can navigate your wrokspace directory structure. Locate a mod element that contains Hot Variables (elements that don't contain any Hot Variable will not be shown) and select it. (Note that Hot Variables will only appear here if the code/procedure where they are declared runs at least one time, you only need to make it run once and hit the <code>Refresh</code> button, no need to restart the game).

Now the window will become something like this:

<div align="center">
    <img src="reporesources/located_variable_editor.png" alt="Hot Variables Editor window opened with a variable located" width="400">
</div>

You can simply type whatever value you want in the <code>value</code> section of the variable you want to edit, and changes will be applied automatically in game too. And don't worry, entering invalid values by mistake won't crash the game.

The values you insert here are permanent, so even if you restart Minecraft or MCreator your variables will use the values you inserted here, not the ones in the procedures/code.

And yes, even when you export the mod it will keep using the values you set here.

<h4 align="center" id="procedures">Procedures</h4>

There are just a few procedures needed to manage Hot Variables, they can be found in the <code>JHotReload</code> section.

To declare a Hot Variable you can use:

<img src="reporesources/hot_declare.png" alt="Declare procedures" width="300">

These are needed to declare a Hot Variable and set its initial value, the initial value will only be used until you change it manually in the <a href="#editor"><b>editor</b></a>. (Declaring two or more Hot Variables with the same name in the same procedure can cause issues).

<br>

To get the value of a Hot Variable (so that you can use it for any purpose, like setting health, damage, etc.) you can use:

<img src="reporesources/hot_get.png" alt="Getter procedures" width="250">

<br>

To change the value of a Hot Variable in a procedure, like you'd do with a normal variable, you can use:

<img src="reporesources/hot_set.png" alt="Setter procedures" width="250">

Note that this will also overwrite the value you set in the <a href="#editor"><b>editor</b></a>. 

Simple procedure example:

<div align="center">
    <img src="reporesources/hot_example.png" alt="Procedure example" width="600">
</div>

This procedure will constantly dispaly a value in chat, try changing said value in the <a href="#editor"><b>editor</b></a> while the game is running to see how Hot Variables work!

<h4 align="center" id="wactivate">When to activate it</h4>

You shouldn't keep JHotReload active even when you don't need it. It can cause performance issues and weird behaviour in some cases. There is an indicator in the toolbar to remind you when it's active, so you won't forget about it.

To disable it go to its <a href="#config"><b>config</b></a>: <code>JHotReload → Config</code> and disable <code>isJHotReloadActive</code>. Doing this will remove the possibility to update variable values while Minecraft is running, but the values you set in the <a href="#editor"><b>editor</b></a> will still be used once to declare the variables, so you won't have to set them manually in the procedures/code and you'll prevent JHotReload related issues from happening.

When you export a mod, JHotReload is automatically disabled from the exported file (only from the exported JAR, not from your workspace), so don't worry about forgetting it enabled before exporting.

<h4 align="center" id="config">Config</h4>

To access the config settings go to: <code>JHotReload → Config</code>

<div align="center">
    <img src="reporesources/hot_config_open.png" alt="Config location" width="300">
</div>

(Make sure to do this after a procedure/code that contains a Hot Variable was run at least once).

This window will pop up:

<div align="center">
    <img src="reporesources/hot_config_window.png" alt="Config window" width="350">
</div>

To know what is <code>isJHotReloadActive</code> needed for see <a href="#wactivate"><b>When to activate it</b></a>.

When <code>crashOnJReadWriteFailure</code> is enabled if a Hot Variable fails to read or write a value the game will crash, otherwise it will simply display an error message in the console.

If one or more errors occur, they will be reported in <code>run/JHotReload/@ErrorLog.log</code>.

<br><br>

This plugin is a <strong>MCreator</strong> implementation of the <strong>JHotReload</strong> library (that was also made by me).

<a href="https://github.com/bo-bo0/JHotReload"><b>JHotReload library source</b></a>

<div align="center"><b>&copy; bo bo - 2026</b></div>
