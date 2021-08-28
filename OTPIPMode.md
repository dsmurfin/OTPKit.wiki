# OTPIPMode

IP Mode

``` swift
public enum OTPIPMode: String, CaseIterable 
```

The Internet Protocol version used by a Component.

  - ipv4Only: Only use IPv4

  - ipv6Only: Only use IPv6

  - ipv4And6: Use IPv4 and IPv6

## Inheritance

`CaseIterable`, `String`

## Enumeration Cases

### `ipv4Only`

The `Component` should only use IPv4.

``` swift
case ipv4Only = "OTP-4"
```

### `ipv6Only`

The `Component` should only use IPv6.

``` swift
case ipv6Only = "OTP-6"
```

### `ipv4And6`

The `Component` should use IPv4 and IPv6.

``` swift
case ipv4And6 = "OTP-4/6"
```

## Properties

### `titles`

An array of titles for all cases.

``` swift
public static var titles: [String] 
```

### `title`

The title for this case.

``` swift
public var title: String 
```
