L'Objet 'System Panel' représente la centrale en elle même.
Cet Objet dispose de plusieurs propriétés et événements permettant de savoir à tout instant l'état du système.
```
// System Panel Object
this.RPanel.MBSystem;
```

## Propriétés
```
// String : Indicates the name of the system as defined in its programming.
this.MBSystem.Label;
// Boolean : Indicates a battery fault state on the system (panel or remote power supply)
this.MBSystem.LowBatteryTrouble;
// Boolean : Indicates a mains fault state on the system (panel or remote power supply)
this.MBSystem.ACTrouble;
// Boolean : Indicates a phone line fault condition.
this.MBSystem.PhoneLineTrouble;
// Boolean : Indicates a clock fault (usually occurs after a restart of the Panel).
this.MBSystem.ClockTrouble;
// Boolean : Indicates that the default jumper is On (should not occur after the installation has been commissioned for the first time).
this.MBSystem.DefaultSwitch;
// Boolean : Indicates a problem when calling / connecting to a monitoring station (Monitoring station 1, 2, or 3).
this.MBSystem.MS1ReportTrouble;
this.MBSystem.MS2ReportTrouble;
this.MBSystem.MS3ReportTrouble;
// Boolean : Control panel Tamper activated.
this.MBSystem.BoxTamper;
// Boolean : Radio jamming detection
this.MBSystem.JammingTrouble;
// Boolean : System in Programming mode (local or remote).
this.MBSystem.ProgMode;
// Boolean : System in radio peripheral learning mode (local or remote).
this.MBSystem.LearnMode;
// Boolean : Automatic bypass of all zones for three minutes (usually occurs when the control panel is restarted or when exiting programming mode).
this.MBSystem.ThreeMinBypass;
// Boolean : System in test mode.
this.MBSystem.WalkTest;
// Boolean : Auxiliary power supply fault.
this.MBSystem.AuxTrouble;
// Boolean : Fault on the communication bus.
this.MBSystem.Rs485BusTrouble;
// Boolean : Indicates whether the LS / Bell jumper is in the LS or Bell position (not present on all control panels).
// Does not present any real interest.
this.MBSystem.LsSwitch;
this.MBSystem.BellSwitch;
// Boolean : Siren fault.
this.MBSystem.BellTrouble;
// Boolean : Siren tamper.
this.MBSystem.BellTamper;
// Boolean : May be linked to the expiration of the GSM credit.
this.MBSystem.ServiceExpired;
this.MBSystem.PaymentExpired;
//B oolean : System in service mode (generally for replacing the batteries of Radio peripherals without triggering an alarm).
this.MBSystem.ServiceMode;
// Boolean : Dual Communication Channel ??
this.MBSystem.DualPath;
```

## Events

Each of the preceding states is linked to a specific event.
In addition to these specific events, a general event is also issued and includes the type of events that triggered.
```
this.RPanel.MBSystem.on('SStatusChanged', (EventStr) => {
    console.log(`System Status Changed, New Status: ${EventStr}`);
});

// Listen specific event for System Panel
let Monitored_System = this.RPanel.MBSystem;
Monitored_System.on('LowBattery', () => {
    console.log(`System LowBattery`);
});
Monitored_System.on('BatteryOk', () => {
    console.log(`System BatteryOk`);
});
Monitored_System.on('ACUnplugged', () => {
    console.log(`System ACUnplugged`);
});
Monitored_System.on('ACPlugged', () => {
    console.log(`System ACPlugged`);
});
Monitored_System.on('PhoneLineTrouble', () => {
    console.log(`System PhoneLineTrouble`);
});
Monitored_System.on('PhoneLineOk', () => {
    console.log(`System PhoneLineOk`);
});
Monitored_System.on('ClockTrouble', () => {
    console.log(`System ClockTrouble`);
});
Monitored_System.on('ClockOk', () => {
    console.log(`System ClockOk`);
});
Monitored_System.on('DefaultSwitchOn', () => {
    console.log(`System DefaultSwitchOn`);
});
Monitored_System.on('DefaultSwitchOff', () => {
    console.log(`System DefaultSwitchOff`);
});
Monitored_System.on('MS1ReportTrouble', () => {
    console.log(`System MS1ReportTrouble`);
});
Monitored_System.on('MS1ReportOk', () => {
    console.log(`System MS1ReportOk`);
});
Monitored_System.on('MS2ReportTrouble', () => {
    console.log(`System MS2ReportTrouble`);
});
Monitored_System.on('MS2ReportOk', () => {
    console.log(`System MS2ReportOk`);
});
Monitored_System.on('MS3ReportTrouble', () => {
    console.log(`System MS3ReportTrouble`);
});
Monitored_System.on('MS3ReportOk', () => {
    console.log(`System MS3ReportOk`);
});
Monitored_System.on('BoxTamperOpen', () => {
    console.log(`System BoxTamperOpen`);
});
Monitored_System.on('BoxTamperClosed', () => {
    console.log(`System BoxTamperClosed`);
});
Monitored_System.on('JammingTrouble', () => {
    console.log(`System JammingTrouble`);
});
Monitored_System.on('JammingOk', () => {
    console.log(`System JammingOk`);
});
Monitored_System.on('ProgModeOn', () => {
    console.log(`System ProgModeOn`);
});
Monitored_System.on('ProgModeOff', () => {
    console.log(`System ProgModeOff`);
});
Monitored_System.on('LearnModeOn', () => {
    console.log(`System LearnModeOn`);
});
Monitored_System.on('LearnModeOff', () => {
    console.log(`System LearnModeOff`);
});
Monitored_System.on('ThreeMinBypassOn', () => {
    console.log(`System ThreeMinBypassOn`);
});
Monitored_System.on('ThreeMinBypassOff', () => {
    console.log(`System ThreeMinBypassOff`);
});
Monitored_System.on('WalkTestOn', () => {
    console.log(`System WalkTestOn`);
});
Monitored_System.on('WalkTestOff', () => {
    console.log(`System WalkTestOff`);
});
Monitored_System.on('AuxTrouble', () => {
    console.log(`System AuxTrouble`);
});
Monitored_System.on('AuxOk', () => {
    console.log(`System AuxOk`);
});
Monitored_System.on('Rs485BusTrouble', () => {
    console.log(`System Rs485BusTrouble`);
});
Monitored_System.on('Rs485BusOk', () => {
    console.log(`System Rs485BusOk`);
});
Monitored_System.on('LsSwitchOn', () => {
    console.log(`System LsSwitchOn`);
});
Monitored_System.on('LsSwitchOff', () => {
    console.log(`System LsSwitchOff`);
});
Monitored_System.on('BellSwitchOn', () => {
    console.log(`System BellSwitchOn`);
});
Monitored_System.on('BellSwitchOff', () => {
    console.log(`System BellSwitchOff`);
});
Monitored_System.on('BellTrouble', () => {
    console.log(`System BellTrouble`);
});
Monitored_System.on('BellOk', () => {
    console.log(`System BellOk`);
});
Monitored_System.on('BellTamper', () => {
    console.log(`System BellTamper`);
});
Monitored_System.on('BellTamperOk', () => {
    console.log(`System BellTamperOk`);
});
Monitored_System.on('ServiceExpired', () => {
    console.log(`System ServiceExpired`);
});
Monitored_System.on('ServiceOk', () => {
    console.log(`System ServiceOk`);
});
Monitored_System.on('PaymentExpired', () => {
    console.log(`System PaymentExpired`);
});
Monitored_System.on('PaymentOk', () => {
    console.log(`System PaymentOk`);
});
Monitored_System.on('ServiceModeOn', () => {
    console.log(`System ServiceModeOn`);
});
Monitored_System.on('ServiceModeOff', () => {
    console.log(`System ServiceModeOff`);
});
Monitored_System.on('DualPathOn', () => {
    console.log(`System DualPathOn`);
});
Monitored_System.on('DualPathOff', () => {
    console.log(`System DualPathOff`);
});
```
