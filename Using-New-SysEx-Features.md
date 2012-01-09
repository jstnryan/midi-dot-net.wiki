Please refer to the original project's documentation for information on using the default features of the midi-dot-net library: http://code.google.com/p/midi-dot-net/

The following examples are in VB.net, but should easily be converted to C#.

**Send a SysEx Message**

    Public midiOutput As Midi.OutputDevice

    midiOutput = OutputDevice.InstalledDevices.Item(0)
    midiOutput.Open()
    midiOutput.SendSysEx(New Byte() {&HF0, &H7E, &H0, &H6, &H1, &HF7})

**Recieve a SysEx Message**

Please note the additional argument in the Open method. Boolean value to enable MIDI Long Message handling. If left blank (backward compatibility) the default is FALSE.

    Public midiInput As Midi.InputDevice

    midiInput = InputDevice.InstalledDevices.Item(0)
    midiInput.Open()
    midiInput.StartReceiving(Nothing, True)
    AddHandler midiInput.SysEx, AddressOf ReceiveSysex

    Public Sub ReceiveSysex(ByVal message As Midi.SysExMessage)
        Dim incomingSysExMessage As Byte() = msg.Data
    End Sub

You may also let VB take care of the event handling for you:

    Public WithEvents midiInput As Midi.InputDevice

    midiInput = InputDevice.InstalledDevices.Item(0)
    midiInput.Open()
    midiInput.StartReceiving(Nothing, True)

    Public Sub ReceiveSysex(ByVal message As Midi.SysExMessage) Handles midiInput.SysEx
        Dim incomingSysExMessage As Byte() = msg.Data
    End Sub