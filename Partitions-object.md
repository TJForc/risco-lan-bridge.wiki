The 'Partitions' object represents an Array of all the Partitions present on the system.
Each Parition represents an Object having several properties and events allowing to know at any time the state of each Partition.

The call of a particular Partition is done by invoking the ById method of the 'Partitions' object
```
// Partitions Object
this.RPanel.Partitions;

// Call a specific Partition (Partition x)
let Partition = this.RPanel.Partitions.ById(x)
// 
```
*The Partition ID corresponds to its number on the system:
Partition 1 has an Id of 1 (no offset).*

The call can also be done in a more traditional way with an Array; in this case you will have to manage yourself the exception which could occur when calling a non-existent Partition.
But in this case it is also necessary to take into account that the index of the Array starts at 0 :

```
// Partitions Object
this.RPanel.Partitions;

// Call a specific Partition (Partition x)
let Partition = this.RPanel.Partitions[x - 1]
```

## Properties

```
// Integer : Partition Number
this.Partition.Id;
// String : Indicates the name of the Partition as defined in its programming.
this.Partition.Label;
// Boolean : Indicates the alarm state of the partition.
this.Partition.Alarm = false;
// Boolean : Indicates the duress state of the partition 
// (When a duress code has been entered).
this.Partition.Duress = false;
// Boolean : Occurs when several false codes have been entered.
this.Partition.FalseCode = false;
// Boolean : Indicates that at least one Fire zone is triggered.
// (or that the Fire keys have been used on a keypad belonging 
// to this partition).
this.Partition.Fire = false;
// Boolean : Indicates that at least one Panic zone is triggered 
// (or that the Panic keys have been used on a keypad belonging 
// to this partition).
this.Partition.Panic = false;
// Boolean : Indicates that at least one Medical zone is triggered 
// (or that the Medical keys have been used on a keypad belonging 
// to this partition).
this.Partition.Medic = false;
// Boolean : In the case of a system configured for inactivity mode 
// (monitoring of dependent, invalid or other persons), is triggered 
// when no zone configured in this mode has been triggered within 
// the time allowed.
this.Partition.NoActivity = false;
// Boolean : Indicates whether the partition is armed in away mode.
this.Partition.Arm = false;
// Boolean : Indicates whether the partition is armed in stay at home mode.
this.Partition.HomeStay = false;
// Boolean : Indicates if the partition is capable of being armed (no 
// fault preventing arming). 
this.Partition.Ready = false;
// Boolean : Indicates a partition occupancy state (will be true if at 
// least 1 detector is triggered).
this.Partition.Open = false;
// Boolean : Indicates whether the partition is declared (will be true 
// if at least one zone is assigned to it). 
this.Partition.Exist = false;
// Boolean : Indicates whether there are any alarm events in memory
// that require acknowledgment.
this.Partition.ResetRequired = false;
// Boolean : Indicates, for each group depending on the partition, 
// the arming status.
this.Partition.GrpAArm = false;
this.Partition.GRPBArm = false;
this.Partition.GrpCArm = false;
this.Partition.GRPDArm = false;
// Boolean : Indicates if the partition encounters a fault
this.Partition.Trouble = false;


```

## Events

Each of the preceding states is linked to a specific event.
In addition to these specific events, a general event is also issued and includes the type of events that triggered.
```

this.RPanel.PArtitions.on('PStatusChanged', (Id, EventStr) => {
    console.log(`Partitions Status Changed :\n Partition Id ${Id}\n New Status: ${EventStr}`);
});

// Listen specific event for Partition Id 1
let Monitored_Part = this.RPanel.Partitions.ById(1);

// this.Partition.Alarm => Alarm || StandBy
Monitored_Part.on('Alarm', (Id) => {
    console.log(`Partition ${Id} Alarm`);
});
Monitored_Part.on('StandBy', (Id) => {
    console.log(`Partition ${Id} StandBy`);
});

// this.Partition.Duress => Duress || Free
Monitored_Part.on('Duress', (Id) => {
    console.log(`Partition ${Id} Duress`);
});
Monitored_Part.on('Free', (Id) => {
    console.log(`Partition ${Id} Free`);
});

// this.Partition.FalseCode => FalseCode || CodeOk
Monitored_Part.on('FalseCode', (Id) => {
    console.log(`Partition ${Id} FalseCode`);
});
Monitored_Part.on('CodeOk', (Id) => {
    console.log(`Partition ${Id} CodeOk`);
});

// this.Partition.Fire => Fire || NoFire
Monitored_Part.on('Fire', (Id) => {
    console.log(`Partition ${Id} Fire`);
});
Monitored_Part.on('NoFire', (Id) => {
    console.log(`Partition ${Id} NoFire`);
});

// this.Partition.Panic => Panic || NoPanic
Monitored_Part.on('Panic', (Id) => {
    console.log(`Partition ${Id} Panic`);
});
Monitored_Part.on('NoPanic', (Id) => {
    console.log(`Partition ${Id} NoPanic`);
});

// this.Partition.Medic => Medic || NoMedic
Monitored_Part.on('Medic', (Id) => {
    console.log(`Partition ${Id} Medic`);
});
Monitored_Part.on('NoMedic', (Id) => {
    console.log(`Partition ${Id} NoMedic`);
});

// this.Partition.Arm => Armed || Disarmed
Monitored_Part.on('Armed', (Id) => {
    console.log(`Partition ${Id} Armed`);
});
Monitored_Part.on('Disarmed', (Id) => {
    console.log(`Partition ${Id} Disarmed`);
});

// this.Partition.HomeStay => HomeStay || HomeDisarmed
Monitored_Part.on('HomeStay', (Id) => {
    console.log(`Partition ${Id} HomeStay`);
});
Monitored_Part.on('HomeDisarmed', (Id) => {
    console.log(`Partition ${Id} HomeDisarmed`);
});

// this.Partition.Ready => Ready || NotReady
Monitored_Part.on('Ready', (Id) => {
    console.log(`Partition ${Id} Ready`);
});
Monitored_Part.on('NotReady', (Id) => {
    console.log(`Partition ${Id} NotReady`);
});

// this.Partition.Open => ZoneOpen || ZoneClosed
Monitored_Part.on('ZoneOpen', (Id) => {
    console.log(`Partition ${Id} ZoneOpen`);
});
Monitored_Part.on('ZoneClosed', (Id) => {
    console.log(`Partition ${Id} ZoneClosed`);
});

// this.Partition.ResetRequired => MemoryEvent || MemoryAck
Monitored_Part.on('MemoryEvent', (Id) => {
    console.log(`Partition ${Id} MemoryEvent`);
});
Monitored_Part.on('MemoryAck', (Id) => {
    console.log(`Partition ${Id} MemoryAck`);
});

// this.Partition.NoActivity => ActivityAlert || ActivityOk
Monitored_Part.on('ActivityAlert', (Id) => {
    console.log(`Partition ${Id} ActivityAlert`);
});
Monitored_Part.on('ActivityOk', (Id) => {
    console.log(`Partition ${Id} ActivityOk`);
});

// this.Partition.GrpAArm => GrpAArmed || GrpADisarmed
Monitored_Part.on('GrpAArmed', (Id) => {
    console.log(`Partition ${Id} GrpAArmed`);
});
Monitored_Part.on('GrpADisarmed', (Id) => {
    console.log(`Partition ${Id} GrpADisarmed`);
});

// this.Partition.GrpBArm => GrpBArmed || GrpBDisarmed
Monitored_Part.on('GrpBArmed', (Id) => {
    console.log(`Partition ${Id} GrpBArmed`);
});
Monitored_Part.on('GrpBDisarmed', (Id) => {
    console.log(`Partition ${Id} GrpBDisarmed`);
});

// this.Partition.GrpCArm => GrpCArmed || GrpCDisarmed
Monitored_Part.on('GrpCArmed', (Id) => {
    console.log(`Partition ${Id} GrpCArmed`);
});
Monitored_Part.on('GrpCDisarmed', (Id) => {
    console.log(`Partition ${Id} GrpCDisarmed`);
});

// this.Partition.GrpDArm => GrpDArmed || GrpDDisarmed
Monitored_Part.on('GrpDArmed', (Id) => {
    console.log(`Partition ${Id} GrpDArmed`);
});
Monitored_Part.on('GrpDDisarmed', (Id) => {
    console.log(`Partition ${Id} GrpDDisarmed`);
});

// this.Partition.Trouble => Trouble || Ok
Monitored_Part.on('Trouble', (Id) => {
    console.log(`Partition ${Id} Trouble`);
});
Monitored_Part.on('Ok', (Id) => {
    console.log(`Partition ${Id} Ok`);
});
```

## Commands

### Method 1

The Partition is an Object with which you can interact to Arm/Disarm it.
Arming can be total (away) or partial (stay).

This is done using the 'ArmPart' or 'DisarmPart' functions of the Risco Panel object.

```
// For arming, you must provide both the Partition ID and the desired arming type
// 0 => Full Arm
// 1 => Partial Arm (Stay at Home)
if (await  this.RPanel.ArmPart(1, 0)) {
	console.log('Partition Successfully Armed/Disarmed');
} else {
	console.log('Error on Partition Arming/Disaming');
}

// Request to Disarm Partition Id 1
// For disarming, only the partition ID is required
if (await  this.RPanel.DisarmPart(1)) {
	console.log('Partition Successfully Armed/Disarmed');
} else {
	console.log('Error on PArtition Arming/Disaming');
}
```

### Method 2

You can also perform a direct command from the Object Partition:
```
// We want to Test with Partition 1:
let TestPart = this.RPanel.Partitions.ById(1);

// Full Arm
if (await TestPart.Arm()) {
    console.log('Partition Successfully Armed');
} else {
	console.log('Error on Partition Arming');
}

// Stay Arm
if (await TestPart.Stay()) {
    console.log('Partition Successfully Armed');
} else {
	console.log('Error on Partition Arming');
}

// Disarm
if (await TestPart.Disarm()) {
    console.log('Partition Successfully Armed');
} else {
	console.log('Error on Partition Arming');
}
```