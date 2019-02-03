## `GroundStation`

A representation of a ground station that can observe satellites
```csharp
public class SGPdotNET.Observation.GroundStation

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Coordinate` | Location | The location of the ground station | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | GetDopplerShift(`Satellite` satellite, `Double` inputFrequency) | Predicts the doppler shift of the satellite relative to the ground station, in Hz | 
| `Boolean` | IsVisible(`Coordinate` pos, `Angle` minElevation) | Tests whether or not a satellite is above a specified elevation | 
| `List<SatelliteObservation>` | Observe(`Satellite` satellite, `DateTime` start, `DateTime` end, `TimeSpan` deltaTime) | Creates a list of all of the predicted observations within the specified time period, such that an AOS for the  satellite from this ground station is seen at or after the start parameter | 
| `TopocentricObservation` | Observe(`Satellite` satellite, `DateTime` time) | Creates a list of all of the predicted observations within the specified time period, such that an AOS for the  satellite from this ground station is seen at or after the start parameter | 


## `Satellite`

A representation of a satellite in orbit
```csharp
public class SGPdotNET.Observation.Satellite

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Name | The name of this satellite | 
| `Orbit` | Orbit | The orbit information of the satellite | 
| `Tle` | Tle | The two-line element representation of the satellite | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `EciCoordinate` | Predict() | Predicts the satellite's real-time location | 
| `EciCoordinate` | Predict(`DateTime` time) | Predicts the satellite's real-time location | 


## `SatelliteObservation`

Stores a satellite observation
```csharp
public class SGPdotNET.Observation.SatelliteObservation

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `DateTime` | End | The end time of the observation | 
| `Angle` | EndAzimuth | The azimuth at the end of the observation | 
| `Angle` | MaxElevation | The max elevation reached during observation | 
| `Satellite` | Satellite | The satellite that is being observed | 
| `DateTime` | Start | The start time of the observation | 
| `Angle` | StartAzimuth | The azimuth at the start of the observation | 


## `TopocentricObservation`

Stores a topocentric location (azimuth, elevation, range and range rate).
```csharp
public class SGPdotNET.Observation.TopocentricObservation

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Angle` | Azimuth | Azimuth | 
| `Angle` | Elevation | Elevation | 
| `Double` | Range | Range in kilometers | 
| `Double` | RangeRate | Range rate in kilometers/second | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`Object` obj) |  | 
| `Boolean` | Equals(`TopocentricObservation` other) |  | 
| `Int32` | GetHashCode() |  | 
| `String` | ToString() |  | 


