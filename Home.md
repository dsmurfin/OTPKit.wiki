# Types

  - [ComponentSocketError](./ComponentSocketError):
    Component Socket Error
  - [OTPComponentState](./OTPComponentState):
    OTP Component State
  - [OTPProducerStatus](./OTPProducerStatus):
    OTP Producer Status
  - [OTPConsumerStatus](./OTPConsumerStatus):
    OTP Consumer Status
  - [OTPConsumer](./OTPConsumer):
    OTP Consumer
  - [OTPProducer](./OTPProducer):
    OTP Producer
  - [OTPIPMode](./OTPIPMode):
    IP Mode
  - [OTPAddress](./OTPAddress):
    OTP Address
  - [OTPModuleIdentifier](./OTPModuleIdentifier):
    OTP Module Identifier
  - [OTPModulePosition](./OTPModulePosition):
    OTP Module Position
  - [OTPModulePosition.Scaling](./OTPModulePosition_Scaling):
    OTP Module Position Scaling Options
  - [OTPModulePositionVelAccel](./OTPModulePositionVelAccel):
    OTP Module Position Velocity/Acceleration
  - [OTPModuleReferenceFrame](./OTPModuleReferenceFrame):
    OTP Module Reference Frame
  - [OTPModuleRotation](./OTPModuleRotation):
    OTP Module Rotation
  - [OTPModuleRotationVelAccel](./OTPModuleRotationVelAccel):
    OTP Module Rotation Velocity/Acceleration
  - [OTPModuleScale](./OTPModuleScale):
    OTP Module Scale
  - [OTPPoint](./OTPPoint):
    OTP Point
  - [OTPPointValidationError](./OTPPointValidationError):
    Point Validation Error

# Protocols

  - [OTPComponentProtocolErrorDelegate](./OTPComponentProtocolErrorDelegate):
    OTP Component Protocol Error Delegate
  - [OTPComponentDebugDelegate](./OTPComponentDebugDelegate):
    OTP Component Debug Delegate
  - [OTPComponentStatus](./OTPComponentStatus):
    OTP Component Status
  - [OTPConsumerDelegate](./OTPConsumerDelegate):
    OTP Consumer Delegate
  - [OTPProducerDelegate](./OTPProducerDelegate):
    OTP Producer Delegate
  - [OTPModule](./OTPModule):
    OTP Module

# Global Typealiases

  - [OTPPDULength](./OTPPDULength):
    A type used for the length of protocol data units (PDUs) in all OTP layers.
  - [OTPSystemNumber](./OTPSystemNumber):
    A type used for the system number component of an `OTPAddress` used to identify `OTPPoint`s.
  - [OTPGroupNumber](./OTPGroupNumber):
    A type used for the group number component of an `OTPAddress` used to identify `OTPPoint`s.
  - [OTPPointNumber](./OTPPointNumber):
    A type used for the point number component of an `OTPAddress` used to identify `OTPPoint`s.
  - [OTPManufacturerID](./OTPManufacturerID):
    A type used for the manufacturer identifier, which uniquely identifies a module alongside the `OTPModuleNumber`.
  - [OTPModuleNumber](./OTPModuleNumber):
    A type used for the module number, which uniquely identifies a module alongside the `OTPManufacturerID`.
