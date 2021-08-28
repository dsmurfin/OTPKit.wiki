# OTPComponentState

OTP Component State

``` swift
public enum OTPComponentState: String 
```

The transmit state of a component (offline, advertising, online).

Enumerates the possible states of an `OTPComponent`.

## Inheritance

`String`

## Enumeration Cases

### `offline`

This component is offline.

``` swift
case offline = "offline"
```

### `advertising`

This component is only responding to advertisement messages.

``` swift
case advertising = "advertising"
```

### `online`

This component is transmitting transform messages.

``` swift
case online = "online"
```
