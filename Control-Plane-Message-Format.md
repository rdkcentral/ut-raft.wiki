# Overview
This SPEC outlines the structure and definitions required for a Control Plane Message 

# Control Plane Message Structure

The message will include the following fields:

1. Device Identifier (command_port)
* Type: String
* Description: Represents the device path to the IR blaster hardware.
* Example: "/dev/irblaster"

2. Supported Commands (supported_commands)
* Type: Array of Strings
* Description: A list of commands that the IR blaster can execute.
* Allowed Values:
    * PowerOn
    * PowerOff
    * VolumeUp
    * VolumeDown
* Example: ["PowerOn", "PowerOff", "VolumeUp", "VolumeDown"]

# Control Plane Message Format

Below is the JSON format for the Control Plane Message definition:

```
{
    "IR": {
        "command_port": "/dev/irblaster",
        "supported_commands": [
            "PowerOn",
            "PowerOff",
            "VolumeUp",
            "VolumeDown"
        ]
    }
}
```

# Field Constraints
|Field	| Type	|Constraints |
|---|-----|-----------|
|IR	| Object |	Must contain exactly two fields: command_port and supported_commands.
|command_port |	String	 | Must be a valid device path.
|supported_commands |	Array |	Must contain only valid commands (case-sensitive). Minimum 1 command, no duplicates allowed.
