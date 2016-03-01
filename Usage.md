This guide assumes you are comfortable using Visual Studio and know C#. It will not teach you either of those things.  
  
To use the hooking library you need to add a reference to it's assembly in SlimeRancher's managed folder which is in it's data folder.  
<img src="http://i.imgur.com/al3qwAo.png"/>
  
**To setup an event hook**  
`SiscoHook.register(this, HOOK_ID, callback);`  
  
**But what does this all mean?**  
When you register for an event you are giving the library a _registrar_, _event id_, and _callback_.  
A registrar is an object to tag the event under, each registered event is put into a list of other registered events for a registrar. This is so later you can call `SiscoHook.unregister_all(this);` and clear up all of the events you registered.  
  
**Every event callback takes the same kind of callback**  
An event callback function is defined as such: `public Sisco_Return my_callback(ref object sender, ref object[] args)`  
In reality weather the callback is public or private doesn't matter though.  
  
**Event callbacks receive two arguments**  
- The first, _sender_, is a reference to the calling functions class instance. So it could be an instance of PlayerState or any other class within SlimeRancher.   
- The second argument is a reference to all of the arguments the calling function received, but in object form.  
Modifying any of the objects in this list will change the event's arguments to match.  
  
Because they are in object form it is important to know argument types the event function received.  
You can find a list of events and their arguments on the relevant wiki page.  
  
  
Example projects can be found in the examples folder <a href="https://github.com/dsisco11/SiscosHooks/tree/master/Examples">here</a>.
  
