# Overview
This SPEC defines a Control Plane Message format for performing remote keycode actions with configurable delays, repetitions, and random repeats.

# Message Structure

The message consists of an array of actions (remote), where each action specifies a keycode and its associated parameters. Each action represents a specific key press or release event, with configurable delays, repetitions, and randomness.

1. remote
* Type: Object (Mapping)
* Description: Contains a set of key-value pairs where each key represents a unique action, and the value is the configuration for that action.
* Example: "action1", "action2", "action3" 

2. keycode
* Type: Object
* Description: Defines the key to be pressed or released and the type of action (press or release).
* Subfields:
    * key: String, specifies the key (e.g., "KEY_ENTER", "KEY_UP").
    * action: String, specifies whether the key should be "press" or "release".

3. delay
* Type: Integer
* Description: Specifies the delay (in seconds) before the action is performed.
* Example: delay: 2 means a 2-second wait before the action is triggered.

4. repeat
* Type: Integer
* Description: Defines how many times the key action should be repeated.
* Example: repeat: 3 means the action will be repeated 3 times.

5. randomRepeat
* Type: Integer
* Description: Specifies the maximum number of times the action may be repeated randomly. A value of 0 means no randomness.
* Example: randomRepeat: 1 means the action may be repeated once randomly.

# Control Plane Message Format

Below is the YAML format for the Control Plane Message definition:

```
remote:
  action1:
    keycode:
      key: "KEY_ENTER"
      action: "press"
    delay: 2
    repeat: 3
    randomRepeat: 0
  action2:
    keycode:
      key: "KEY_UP"
      action: "press"
    delay: 1
    repeat: 2
    randomRepeat: 1
  action3:
    keycode:
      key: "KEY_DOWN"
      action: "release"
    delay: 1
    repeat: 1
    randomRepeat: 0
```

Below is the JSON format for the Control Plane Message definition:

```
{
  "remote": {
    "action1": {
      "keycode": {
        "key": "KEY_ENTER",
        "action": "press"
      },
      "delay": 2,
      "repeat": 3,
      "randomRepeat": 0
    },
    "action2": {
      "keycode": {
        "key": "KEY_UP",
        "action": "press"
      },
      "delay": 1,
      "repeat": 2,
      "randomRepeat": 1
    },
    "action3": {
      "keycode": {
        "key": "KEY_DOWN",
        "action": "release"
      },
      "delay": 1,
      "repeat": 1,
      "randomRepeat": 0
    }
  }
}
```
# Fields
|Field	|Type	|Required	|Description
|---|-----|-----------|----------|
|remote	|Object	|Yes	|A dictionary of keycode actions, each identified by a unique action key.
|keycode	|Object	|Yes	|The key and action to be performed.
|delay	|Integer	|Yes	|The delay in seconds before the action is performed.
|repeat	|Integer	|Yes	|The number of times the action will be repeated.
|randomRepeat	|Integer	|Yes	|The number of times the action will be repeated randomly.

# Constraints
* remote: The root object must contain one or more actions, each defined by a unique key (e.g., action1, action2).
* keycode: Each key must contain a valid key (e.g., "KEY_ENTER", "KEY_UP") and an action (either "press" or "release").
* delay: Must be a non-negative integer (e.g., 0, 2).
* repeat: Must be a non-negative integer (e.g., 0, 1, 3).
* randomRepeat: Must be a non-negative integer that does not exceed the value of repeat.
