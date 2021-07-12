The 'Outputs' object represents an Array of all the Output present on the system.
Each Output represents an Object having several properties and events allowing to know at any time the state of each Ouput.

The call of a particular Output is done by invoking the ById method of the 'Outputs' object
```
// Outputs Object
this.RPanel.Ouputs;

// Call a specific Ouput (Output x)
let Output = this.RPanel.Ouputs.ById(x)
// 
```
*The Output ID corresponds to its number on the system:
Ouput 1 has an Id of 1 (no offset).*

The call can also be done in a more traditional way with an Array; in this case you will have to manage yourself the exception which could occur when calling a non-existent Output.
But in this case it is also necessary to take into account that the index of the Array starts at 0 :

```
// Outputs Object
this.RPanel.Ouputs;

// Call a specific Ouput (Output x)
let Output = this.RPanel.Ouputs[x - 1]
```

## Properties

```
// Integer : Output Number
this.Id;
// String : Indicates the name of the Output as defined in its programming.
this.Label;
// String : Indicates the type of the output (Latch or pulse)
this.Type;
// Boolean : Indicates whether the output is in the active state or not
// In the case of a pulse output, this state is not updated by the Risco Panel.
this.Active = false;


```

## Events

Each of the preceding states is linked to a specific event.
In addition to these specific events, a general event is also issued and includes the type of events that triggered.
```
// General Event for all Outputs
this.RPanel.Zones.on('OStatusChanged', (Id, EventStr) => {
    console.log(`Output Status Changed :\n Output Id ${Id}\n New Status: ${EventStr}`);
});

// Listen specific event for Output Id 1
let  Monitored_Output = this.RPanel.Outputs.ById(1);
// this.Output.Active => Actived || Deactived 
Monitored_Output.on('Actived', (Id) => {
	console.log(`Output ${Id} Actived`)
});
Monitored_Output.on('Deactived', (Id) => {
	console.log(`Output ${Id} Deactived`)
});
```

## Commands

### Method 1

The Output is an Object with which you can interact to Toggle state.

However, as with zones, it is not possible to set the desired state, we can just toggle its state; it will therefore be necessary to check the state of the output before switching its state if you want to put it in one of the two possible states (is not required for pulsed outputs since these outputs do not really have a fixed state ).

This is done using the 'ToggleOutput' functions of the Risco Panel object.

```
if (await  this.RPanel.ToggleOutput(1)) {
	console.log('Output Successfully Toggled');
} else {
	console.log('Error on Output Toggle');
}
```

### Method 2

You can also perform a direct command from the Object Output:
```
// We want to Test with Output 1:
let TestOutput = this.RPanel.Outputs.ById(1);

if (await TestOutput.ToggleOutput()) {
    console.log('Output Successfully Toggled');
} else {
	console.log('Error onToggle Output');
}
```