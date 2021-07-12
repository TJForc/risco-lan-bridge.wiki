The 'Zones' object represents an Array of all the zones present on the system.
Each zone represents an Object having several properties and events allowing to know at any time the state of each detector.

The call of a particular zone is done by invoking the ById method of the 'Zones' object
```
// Zone Object
this.RPanel.Zones;

// Call a specific Zone (Zone x)
let Zone = this.RPanel.Zones.ById(x)
// 
```
*The zone ID corresponds to its number on the system:
Zone 1 has an Id of 1 (no offset).*

The call can also be done in a more traditional way with an Array; in this case you will have to manage yourself the exception which could occur when calling a non-existent zone.

But in this case it is also necessary to take into account that the index of the Array starts at 0 :

```
// Partitions Object
this.RPanel.Zones;

// Call a specific Zone (Zone x)
let Zone = this.RPanel.Zones[x - 1]
```

## Properties
The Zone Object has several public properties accessible via its instance:

```
// Integer : Zone Number
this.Zone.Id;
// String : Indicates the name of the Detector as defined in its programming.
this.Zone.Label;
// Integer : Indicates the type of the zone by its numeric value.
this.Zone.TypeStr;
// String : Indicates the type of the zone by its literal value.
this.Zone.TypeStr;
// Array of integer : Array indicating which partition(s) the zone belongs to.
this.Zone.Parts;
// Boolean : Indicates the trigger state of the detector.
this.Zone.Open;
// Boolean : Indicates whether the zone is armed or not.
this.Zone.Arm;
// Boolean : Indicates if the zone is in alarm.
this.Zone.Alarm;
// Boolean : Indicates whether the zone is in tamper state.
this.Zone.Tamper;
// Boolean : Indicates whether the zone has a problem.
this.Zone.Trouble;
// Boolean : Indicates if the zone is lost (loss of radio or bus communication).
this.Zone.Lost;
// Boolean : Indicates if the zone is in low battery (radio device).
this.Zone.LowBattery;
// Boolean : Indicates whether the zone is Bypassed or not.
this.Zone.Bypass;
// Boolean : Indicates whether the zone has a communication problem (radio or 
// bus disturbed but not yet lost).
this.Zone.CommTrouble;
// Boolean : Indicates if the zone is in immersion test (this mode allows to 
// exclude a zone for 14 days and to reinteger it automatically at the end 
// of this period if no alarm has been generated). 
this.Zone.SoakTest;
// Boolean : Indicates a 24 Hour Zone 
// this event only occurs when risco-lan-bridge receives from the control panel 
// updates the status of the zone for the first time.
// When the discovery mode is activated, this information does not generate 
// any event after the panel emits its 'SystemInitCompleted' event.
// Otherwise this event is generated when the first status of the zone is received.
this.Zone.Hours24;
// Boolean : Indicates an unused zone (true by default)
// this event only occurs when risco-lan-bridge receives from the control panel 
// updates the status of the zone for the first time.
// When the discovery mode is activated, this information does not generate 
// any event after the panel emits its 'SystemInitCompleted' event.
// Otherwise this event is generated when the first status of the zone is received.
this.Zone.NotUsed;
// String : Indicates the technology of the detector. Can take one of the following 
// values:
// 'Wired Zone'
// 'Bus Zone'
// 'Wireless Zone'
// 'None'
this.Zone.Techno;

```

## Events

Each of the preceding states is linked to a specific event.
In addition to these specific events, a general event is also issued and includes the type of events that triggered.
```
// General Event for all Zones
this.RPanel.Zones.on('ZStatusChanged', (Id, EventStr) => {
    console.log(`Zones Status Changed :\n Zone Id ${Id}\n New Status: ${EventStr}`);
});

// Listen specific event for zone Id 1
let  Monitored_Zone = this.RPanel.Zones.ById(1);

// this.Zone.Open => Open || Closed
Monitored_Zone.on('Open', (Id) => {
	console.log(`Zone ${Id} Open`)
});
Monitored_Zone.on('Closed', (Id) => {
	console.log(`Zone ${Id} Closed`)
});

// this.Zone.Arm => Armed || Disarmed
Monitored_Zone.on('Armed', (Id) => {
	console.log(`Zone ${Id} Armed`)
});
Monitored_Zone.on('Disarmed', (Id) => {
	console.log(`Zone ${Id} Disarmed`)
});

// this.Zone.Alarm => Alarm || StandBy
Monitored_Zone.on('Alarm', (Id) => {
	console.log(`Zone ${Id} Alarm`)
});
Monitored_Zone.on('StandBy', (Id) => {
	console.log(`Zone ${Id} StandBy`)
});

// this.Zone.Tamper => Tamper || Hold
Monitored_Zone.on('Tamper', (Id) => {
	console.log(`Zone ${Id} Tamper`)
});
Monitored_Zone.on('Hold', (Id) => {
	console.log(`Zone ${Id} Hold`)
});

// this.Zone.Trouble => Trouble || Sureness
Monitored_Zone.on('Trouble', (Id) => {
	console.log(`Zone ${Id} Trouble`)
});
Monitored_Zone.on('Sureness', (Id) => {
	console.log(`Zone ${Id} Located`)
});

// this.Zone.Lost => Lost || Located
Monitored_Zone.on('Lost', (Id) => {
	console.log(`Zone ${Id} Lost`)
});
Monitored_Zone.on('Located', (Id) => {
	console.log(`Zone ${Id} Located`)
});

// this.Zone.LowBattery => LowBattery || BatteryOk
Monitored_Zone.on('LowBattery', (Id) => {
	console.log(`Zone ${Id} LowBattery`)
});
Monitored_Zone.on('BatteryOk', (Id) => {
	console.log(`Zone ${Id} BatteryOk`)
});

// this.Zone.Bypass => Bypassed || UnBypassed
Monitored_Zone.on('Bypassed', (Id) => {
	console.log(`Zone ${Id} Bypassed`)
});
Monitored_Zone.on('UnBypassed', (Id) => {
	console.log(`Zone ${Id} UnBypassed`)
});

// this.Zone.CommTrouble => CommTrouble || CommOk
Monitored_Zone.on('CommTrouble', (Id) => {
	console.log(`Zone ${Id} CommTrouble`)
});
Monitored_Zone.on('CommOk', (Id) => {
	console.log(`Zone ${Id} CommOk`)
});

// this.Zone.SoakTest => SoakTest || ExitSoakTest
Monitored_Zone.on('SoakTest', (Id) => {
	console.log(`Zone ${Id} SoakTest`)
});
Monitored_Zone.on('ExitSoakTest', (Id) => {
	console.log(`Zone ${Id} ExitSoakTest`)
});
// The following events only occur when the zone is discovered,
// that is to say when the first report is received.
// By default, the automatic discovery mode being activated,
// these events will therefore occur BEFORE the plugin is initialized.

// this.Zone.Hours24 => 24HoursZone || NormalZone
Monitored_Zone.on('24HoursZone', (Id) => {
	console.log(`Zone ${Id} 24HoursZone`)
});
Monitored_Zone.on('NormalZone', (Id) => {
	console.log(`Zone ${Id} NormalZone`)
});

// this.Zone.NotUsed => ZoneNotUsed || ZoneUsed
Monitored_Zone.on('ZoneNotUsed', (Id) => {
	console.log(`Zone ${Id} ZoneNotUsed`)
});
Monitored_Zone.on('ZoneUsed', (Id) => {
	console.log(`Zone ${Id} ZoneUsed`)
});
```

## Commands

### Method 1
The zone is an Object with which you can interact to define it in the Bypassed state or not.

However, it is not possible to define the desired state, we can just toggle its state; it will therefore be necessary to check the state of the zone before switching its state if you want to put it in one of the two possible states.

This is done using the Toggle Bypass Zone function of the Risco Panel object.

```
// We want to Bypass zone 1:
if ((this.RPanel.Zones.ById(1)).Bypass) {
	if (await  this.RPanel.ToggleBypassZone(1)) {
		console.log('Zone Bypass Successfully Toggled');
	} else {
		console.log('Error on Zone Bypass Toggle');
	}
}
```

### Method 2

You can also perform a direct command from the Object Zone:
```
// We want to Bypass zone 1:
let TestZone = this.RPanel.Zones.ById(1);

if (await TestZone.ToggleBypass()) {
    console.log('Zone Bypass Successfully Toggled');
} else {
	console.log('Error on Zone Bypass Toggle');
}
```