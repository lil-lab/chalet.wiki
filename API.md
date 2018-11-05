# API

Notes

* not all public methods are being listed, just the ones that will be likely to be used
* for controlling the bot, make sure that `Bot Elmer Controlled` is the **only** agent active in the base scene. To change the house that is being built, you can change the index of the house in the setups, OR drag a different HouseSetup in the HouseIdentifier

## agent.py (Python 3.5.1!)

Uses the `send_message(message)` and `receive_message()` in `reliable_connect.py`. String instructions need to be converted to a byte array which can be done using the `to_byte_arr(message)` function. Instructions can be sent one by one, or in one line, with each instruction separated by a `` ` `` gravetick(backtick). Currently the only instruction available is `forward`.
 

## BotController.cs 

The Bot Controller handles the instructions that need to be executed. `CheckInstruction(Queue<string> instructions)` is always checked in `Update()` for new instructions.

instructions that can currently be sent:
- forward
- back
- slideright
- slideleft
- lookleft
- lookright
- lookup
- lookdown
- click
- rotate-item

## Actions.cs Public Methods 
Method Name |  Description
--- | --- | ---
`void Interact()` | Accesses the most basic interaction of just shooting a ray. If an item is interactable and the player is not interacting with anything else, the item will be parented. If the player is alrdy interacting with something and `Interact()` is called, the item will be released. 
`void ForceGrab(string itemName)` | Looks for an item in the active scene by name, and makes it the selectedItem no matter its location in the scene
`void ForceDrop()` | If an item is being held, releases the item even if the drop location is not good


## DataCollection.cs Public Methods 
Method Name |  Description
--- | --- | ---
`void BrowsertoC()` | If build is a WebGL build, to communicate with Unity, call this to compile the recorded data and to receive the JSONstring of data collected
`void SendData()` | If the build is a WebGL build, this method will compile the data collected into JSON format and send the data through browser function `SayHello()` (I didn't name it)
`string GetData()` | For a standalone build, will stop all the data collection coroutines and will return the data in JSON format 

## ProcessTrajectory.cs Public Methods (For Bot Elmer Environments)
Method Name |  Description
--- | --- | ---
`void InvokeRestart()` | Restarts the environment from base, to wait for a new trajectory to be uploaded
`void InvokeNewProcessing(string trajectory)` | Will only work in the base scene, when waiting for a new trajectory. When this event is called, the new trajectory will be processed and Elmer's simulation recreating starts.  
`void BrowserTrajCall(string trajectory)` | For a WebGL build, call this function from the browser for Unity to get the trajectory 
`void BrowserRestartCall()` | For a WebGL build, call this function from the browser to restart the simulation from base to wait for a new trajectory 

