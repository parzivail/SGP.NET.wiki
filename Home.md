<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [CommonConstants](#T-SGPdotNET-Sgp4-CommonConstants 'SGPdotNET.Sgp4.CommonConstants')
  - [Omgdot](#F-SGPdotNET-Sgp4-CommonConstants-Omgdot 'SGPdotNET.Sgp4.CommonConstants.Omgdot')
  - [Xmdot](#F-SGPdotNET-Sgp4-CommonConstants-Xmdot 'SGPdotNET.Sgp4.CommonConstants.Xmdot')
  - [Xnodot](#F-SGPdotNET-Sgp4-CommonConstants-Xnodot 'SGPdotNET.Sgp4.CommonConstants.Xnodot')
- [Coordinate](#T-SGPdotNET-Coordinate 'SGPdotNET.Coordinate')
  - [DistanceTo(to)](#M-SGPdotNET-Coordinate-DistanceTo-SGPdotNET-Coordinate- 'SGPdotNET.Coordinate.DistanceTo(SGPdotNET.Coordinate)')
  - [DistanceToRadians(to)](#M-SGPdotNET-Coordinate-DistanceToRadians-SGPdotNET-Coordinate- 'SGPdotNET.Coordinate.DistanceToRadians(SGPdotNET.Coordinate)')
  - [GetFootprint()](#M-SGPdotNET-Coordinate-GetFootprint 'SGPdotNET.Coordinate.GetFootprint')
  - [GetFootprintRadians()](#M-SGPdotNET-Coordinate-GetFootprintRadians 'SGPdotNET.Coordinate.GetFootprintRadians')
  - [LookAt(time,to)](#M-SGPdotNET-Coordinate-LookAt-SGPdotNET-Coordinate,System-Nullable{System-DateTime}- 'SGPdotNET.Coordinate.LookAt(SGPdotNET.Coordinate,System.Nullable{System.DateTime})')
  - [ToEci(dt)](#M-SGPdotNET-Coordinate-ToEci-System-DateTime- 'SGPdotNET.Coordinate.ToEci(System.DateTime)')
  - [ToGeodetic()](#M-SGPdotNET-Coordinate-ToGeodetic 'SGPdotNET.Coordinate.ToGeodetic')
  - [ToSphericalEcef()](#M-SGPdotNET-Coordinate-ToSphericalEcef 'SGPdotNET.Coordinate.ToSphericalEcef')
- [DecayedException](#T-SGPdotNET-DecayedException 'SGPdotNET.DecayedException')
  - [#ctor(time,position,velocity)](#M-SGPdotNET-DecayedException-#ctor-System-DateTime,SGPdotNET-Vector3,SGPdotNET-Vector3- 'SGPdotNET.DecayedException.#ctor(System.DateTime,SGPdotNET.Vector3,SGPdotNET.Vector3)')
  - [Position](#P-SGPdotNET-DecayedException-Position 'SGPdotNET.DecayedException.Position')
  - [Time](#P-SGPdotNET-DecayedException-Time 'SGPdotNET.DecayedException.Time')
  - [Velocity](#P-SGPdotNET-DecayedException-Velocity 'SGPdotNET.DecayedException.Velocity')
- [DeepSpaceConstants](#T-SGPdotNET-Sgp4-DeepSpaceConstants 'SGPdotNET.Sgp4.DeepSpaceConstants')
  - [ResonanceFlag](#F-SGPdotNET-Sgp4-DeepSpaceConstants-ResonanceFlag 'SGPdotNET.Sgp4.DeepSpaceConstants.ResonanceFlag')
  - [SynchronousFlag](#F-SGPdotNET-Sgp4-DeepSpaceConstants-SynchronousFlag 'SGPdotNET.Sgp4.DeepSpaceConstants.SynchronousFlag')
- [EciCoordinate](#T-SGPdotNET-EciCoordinate 'SGPdotNET.EciCoordinate')
  - [#ctor()](#M-SGPdotNET-EciCoordinate-#ctor 'SGPdotNET.EciCoordinate.#ctor')
  - [#ctor(dt,latitude,longitude,altitude)](#M-SGPdotNET-EciCoordinate-#ctor-System-DateTime,System-Double,System-Double,System-Double- 'SGPdotNET.EciCoordinate.#ctor(System.DateTime,System.Double,System.Double,System.Double)')
  - [#ctor(dt,coord)](#M-SGPdotNET-EciCoordinate-#ctor-System-DateTime,SGPdotNET-Coordinate- 'SGPdotNET.EciCoordinate.#ctor(System.DateTime,SGPdotNET.Coordinate)')
  - [#ctor(dt,position)](#M-SGPdotNET-EciCoordinate-#ctor-System-DateTime,SGPdotNET-Vector3- 'SGPdotNET.EciCoordinate.#ctor(System.DateTime,SGPdotNET.Vector3)')
  - [#ctor(dt,position,velocity)](#M-SGPdotNET-EciCoordinate-#ctor-System-DateTime,SGPdotNET-Vector3,SGPdotNET-Vector3- 'SGPdotNET.EciCoordinate.#ctor(System.DateTime,SGPdotNET.Vector3,SGPdotNET.Vector3)')
  - [Position](#P-SGPdotNET-EciCoordinate-Position 'SGPdotNET.EciCoordinate.Position')
  - [Time](#P-SGPdotNET-EciCoordinate-Time 'SGPdotNET.EciCoordinate.Time')
  - [Velocity](#P-SGPdotNET-EciCoordinate-Velocity 'SGPdotNET.EciCoordinate.Velocity')
  - [Equals()](#M-SGPdotNET-EciCoordinate-Equals-System-Object- 'SGPdotNET.EciCoordinate.Equals(System.Object)')
  - [GetHashCode()](#M-SGPdotNET-EciCoordinate-GetHashCode 'SGPdotNET.EciCoordinate.GetHashCode')
  - [ToEci()](#M-SGPdotNET-EciCoordinate-ToEci-System-DateTime- 'SGPdotNET.EciCoordinate.ToEci(System.DateTime)')
  - [ToGeodetic()](#M-SGPdotNET-EciCoordinate-ToGeodetic 'SGPdotNET.EciCoordinate.ToGeodetic')
  - [ToString()](#M-SGPdotNET-EciCoordinate-ToString 'SGPdotNET.EciCoordinate.ToString')
- [GeodeticCoordinate](#T-SGPdotNET-GeodeticCoordinate 'SGPdotNET.GeodeticCoordinate')
  - [#ctor()](#M-SGPdotNET-GeodeticCoordinate-#ctor 'SGPdotNET.GeodeticCoordinate.#ctor')
  - [#ctor(lat,lon,alt,isRadians)](#M-SGPdotNET-GeodeticCoordinate-#ctor-System-Double,System-Double,System-Double,System-Boolean- 'SGPdotNET.GeodeticCoordinate.#ctor(System.Double,System.Double,System.Double,System.Boolean)')
  - [#ctor(coord)](#M-SGPdotNET-GeodeticCoordinate-#ctor-SGPdotNET-Coordinate- 'SGPdotNET.GeodeticCoordinate.#ctor(SGPdotNET.Coordinate)')
  - [Altitude](#P-SGPdotNET-GeodeticCoordinate-Altitude 'SGPdotNET.GeodeticCoordinate.Altitude')
  - [Latitude](#P-SGPdotNET-GeodeticCoordinate-Latitude 'SGPdotNET.GeodeticCoordinate.Latitude')
  - [Longitude](#P-SGPdotNET-GeodeticCoordinate-Longitude 'SGPdotNET.GeodeticCoordinate.Longitude')
  - [Equals()](#M-SGPdotNET-GeodeticCoordinate-Equals-System-Object- 'SGPdotNET.GeodeticCoordinate.Equals(System.Object)')
  - [Equals(other)](#M-SGPdotNET-GeodeticCoordinate-Equals-SGPdotNET-GeodeticCoordinate- 'SGPdotNET.GeodeticCoordinate.Equals(SGPdotNET.GeodeticCoordinate)')
  - [GetHashCode()](#M-SGPdotNET-GeodeticCoordinate-GetHashCode 'SGPdotNET.GeodeticCoordinate.GetHashCode')
  - [ToEci(dt)](#M-SGPdotNET-GeodeticCoordinate-ToEci-System-DateTime- 'SGPdotNET.GeodeticCoordinate.ToEci(System.DateTime)')
  - [ToGeodetic()](#M-SGPdotNET-GeodeticCoordinate-ToGeodetic 'SGPdotNET.GeodeticCoordinate.ToGeodetic')
  - [ToString()](#M-SGPdotNET-GeodeticCoordinate-ToString 'SGPdotNET.GeodeticCoordinate.ToString')
- [GroundStation](#T-SGPdotNET-GroundStation 'SGPdotNET.GroundStation')
  - [#ctor(location)](#M-SGPdotNET-GroundStation-#ctor-SGPdotNET-Coordinate- 'SGPdotNET.GroundStation.#ctor(SGPdotNET.Coordinate)')
  - [Location](#P-SGPdotNET-GroundStation-Location 'SGPdotNET.GroundStation.Location')
  - [IsVisible(pos,minElevation)](#M-SGPdotNET-GroundStation-IsVisible-SGPdotNET-EciCoordinate,System-Double- 'SGPdotNET.GroundStation.IsVisible(SGPdotNET.EciCoordinate,System.Double)')
  - [Observe(satellite,start,end,deltaTime)](#M-SGPdotNET-GroundStation-Observe-SGPdotNET-Satellite,System-DateTime,System-DateTime,System-TimeSpan- 'SGPdotNET.GroundStation.Observe(SGPdotNET.Satellite,System.DateTime,System.DateTime,System.TimeSpan)')
- [ITleProvider](#T-SGPdotNET-ITleProvider 'SGPdotNET.ITleProvider')
  - [GetTle(satelliteId)](#M-SGPdotNET-ITleProvider-GetTle-System-Int32- 'SGPdotNET.ITleProvider.GetTle(System.Int32)')
- [OrbitalElements](#T-SGPdotNET-OrbitalElements 'SGPdotNET.OrbitalElements')
  - [#ctor(tle)](#M-SGPdotNET-OrbitalElements-#ctor-SGPdotNET-Tle- 'SGPdotNET.OrbitalElements.#ctor(SGPdotNET.Tle)')
  - [ArgumentPerigee](#P-SGPdotNET-OrbitalElements-ArgumentPerigee 'SGPdotNET.OrbitalElements.ArgumentPerigee')
  - [AscendingNode](#P-SGPdotNET-OrbitalElements-AscendingNode 'SGPdotNET.OrbitalElements.AscendingNode')
  - [BStar](#P-SGPdotNET-OrbitalElements-BStar 'SGPdotNET.OrbitalElements.BStar')
  - [Eccentricity](#P-SGPdotNET-OrbitalElements-Eccentricity 'SGPdotNET.OrbitalElements.Eccentricity')
  - [Epoch](#P-SGPdotNET-OrbitalElements-Epoch 'SGPdotNET.OrbitalElements.Epoch')
  - [Inclination](#P-SGPdotNET-OrbitalElements-Inclination 'SGPdotNET.OrbitalElements.Inclination')
  - [MeanAnomoly](#P-SGPdotNET-OrbitalElements-MeanAnomoly 'SGPdotNET.OrbitalElements.MeanAnomoly')
  - [MeanMotion](#P-SGPdotNET-OrbitalElements-MeanMotion 'SGPdotNET.OrbitalElements.MeanMotion')
  - [Perigee](#P-SGPdotNET-OrbitalElements-Perigee 'SGPdotNET.OrbitalElements.Perigee')
  - [Period](#P-SGPdotNET-OrbitalElements-Period 'SGPdotNET.OrbitalElements.Period')
  - [RecoveredMeanMotion](#P-SGPdotNET-OrbitalElements-RecoveredMeanMotion 'SGPdotNET.OrbitalElements.RecoveredMeanMotion')
  - [RecoveredSemiMajorAxis](#P-SGPdotNET-OrbitalElements-RecoveredSemiMajorAxis 'SGPdotNET.OrbitalElements.RecoveredSemiMajorAxis')
  - [Equals()](#M-SGPdotNET-OrbitalElements-Equals-System-Object- 'SGPdotNET.OrbitalElements.Equals(System.Object)')
  - [GetHashCode()](#M-SGPdotNET-OrbitalElements-GetHashCode 'SGPdotNET.OrbitalElements.GetHashCode')
- [RemoteTleProvider](#T-SGPdotNET-RemoteTleProvider 'SGPdotNET.RemoteTleProvider')
  - [#ctor(sources,threeLine)](#M-SGPdotNET-RemoteTleProvider-#ctor-System-Collections-Generic-IEnumerable{System-Security-Policy-Url},System-Boolean- 'SGPdotNET.RemoteTleProvider.#ctor(System.Collections.Generic.IEnumerable{System.Security.Policy.Url},System.Boolean)')
  - [Dispose()](#M-SGPdotNET-RemoteTleProvider-Dispose 'SGPdotNET.RemoteTleProvider.Dispose')
  - [GetTle(satelliteId)](#M-SGPdotNET-RemoteTleProvider-GetTle-System-Int32- 'SGPdotNET.RemoteTleProvider.GetTle(System.Int32)')
- [Satellite](#T-SGPdotNET-Satellite 'SGPdotNET.Satellite')
  - [#ctor(tle1,tle2)](#M-SGPdotNET-Satellite-#ctor-System-String,System-String- 'SGPdotNET.Satellite.#ctor(System.String,System.String)')
  - [#ctor(name,tle1,tle2)](#M-SGPdotNET-Satellite-#ctor-System-String,System-String,System-String- 'SGPdotNET.Satellite.#ctor(System.String,System.String,System.String)')
  - [#ctor(tle)](#M-SGPdotNET-Satellite-#ctor-SGPdotNET-Tle- 'SGPdotNET.Satellite.#ctor(SGPdotNET.Tle)')
  - [Name](#P-SGPdotNET-Satellite-Name 'SGPdotNET.Satellite.Name')
  - [GetFootprintBoundary()](#M-SGPdotNET-Satellite-GetFootprintBoundary 'SGPdotNET.Satellite.GetFootprintBoundary')
  - [GetFootprintBoundary(time,numPoints)](#M-SGPdotNET-Satellite-GetFootprintBoundary-System-DateTime,System-Int32- 'SGPdotNET.Satellite.GetFootprintBoundary(System.DateTime,System.Int32)')
  - [GetFootprintSize()](#M-SGPdotNET-Satellite-GetFootprintSize 'SGPdotNET.Satellite.GetFootprintSize')
  - [GetFootprintSize(time)](#M-SGPdotNET-Satellite-GetFootprintSize-System-DateTime- 'SGPdotNET.Satellite.GetFootprintSize(System.DateTime)')
  - [GetFootprintSizeRadians()](#M-SGPdotNET-Satellite-GetFootprintSizeRadians 'SGPdotNET.Satellite.GetFootprintSizeRadians')
  - [GetFootprintSizeRadians(time)](#M-SGPdotNET-Satellite-GetFootprintSizeRadians-System-DateTime- 'SGPdotNET.Satellite.GetFootprintSizeRadians(System.DateTime)')
  - [Predict()](#M-SGPdotNET-Satellite-Predict 'SGPdotNET.Satellite.Predict')
  - [Predict(time)](#M-SGPdotNET-Satellite-Predict-System-DateTime- 'SGPdotNET.Satellite.Predict(System.DateTime)')
- [SatelliteException](#T-SGPdotNET-SatelliteException 'SGPdotNET.SatelliteException')
  - [#ctor(e)](#M-SGPdotNET-SatelliteException-#ctor-System-String- 'SGPdotNET.SatelliteException.#ctor(System.String)')
- [SatelliteObservation](#T-SGPdotNET-SatelliteObservation 'SGPdotNET.SatelliteObservation')
  - [#ctor(satellite,start,end,maxElevation,startAzimuth,endAzimuth)](#M-SGPdotNET-SatelliteObservation-#ctor-SGPdotNET-Satellite,System-DateTime,System-DateTime,System-Double,System-Double,System-Double- 'SGPdotNET.SatelliteObservation.#ctor(SGPdotNET.Satellite,System.DateTime,System.DateTime,System.Double,System.Double,System.Double)')
  - [End](#P-SGPdotNET-SatelliteObservation-End 'SGPdotNET.SatelliteObservation.End')
  - [EndAzimuth](#P-SGPdotNET-SatelliteObservation-EndAzimuth 'SGPdotNET.SatelliteObservation.EndAzimuth')
  - [MaxElevation](#P-SGPdotNET-SatelliteObservation-MaxElevation 'SGPdotNET.SatelliteObservation.MaxElevation')
  - [Satellite](#P-SGPdotNET-SatelliteObservation-Satellite 'SGPdotNET.SatelliteObservation.Satellite')
  - [Start](#P-SGPdotNET-SatelliteObservation-Start 'SGPdotNET.SatelliteObservation.Start')
  - [StartAzimuth](#P-SGPdotNET-SatelliteObservation-StartAzimuth 'SGPdotNET.SatelliteObservation.StartAzimuth')
- [Sgp4](#T-SGPdotNET-Sgp4 'SGPdotNET.Sgp4')
  - [#ctor(tle)](#M-SGPdotNET-Sgp4-#ctor-SGPdotNET-Tle- 'SGPdotNET.Sgp4.#ctor(SGPdotNET.Tle)')
  - [FindPosition(tsince)](#M-SGPdotNET-Sgp4-FindPosition-System-Double- 'SGPdotNET.Sgp4.FindPosition(System.Double)')
  - [FindPosition(date)](#M-SGPdotNET-Sgp4-FindPosition-System-DateTime- 'SGPdotNET.Sgp4.FindPosition(System.DateTime)')
- [SgpConstants](#T-SGPdotNET-SgpConstants 'SGPdotNET.SgpConstants')
  - [Ck2](#F-SGPdotNET-SgpConstants-Ck2 'SGPdotNET.SgpConstants.Ck2')
  - [Ck4](#F-SGPdotNET-SgpConstants-Ck4 'SGPdotNET.SgpConstants.Ck4')
  - [DistanceUnitsPerEarthRadii](#F-SGPdotNET-SgpConstants-DistanceUnitsPerEarthRadii 'SGPdotNET.SgpConstants.DistanceUnitsPerEarthRadii')
  - [EarthFlatteningConstant](#F-SGPdotNET-SgpConstants-EarthFlatteningConstant 'SGPdotNET.SgpConstants.EarthFlatteningConstant')
  - [EarthGravitation](#F-SGPdotNET-SgpConstants-EarthGravitation 'SGPdotNET.SgpConstants.EarthGravitation')
  - [EarthRadiusKm](#F-SGPdotNET-SgpConstants-EarthRadiusKm 'SGPdotNET.SgpConstants.EarthRadiusKm')
  - [EarthRotationPerMinRad](#F-SGPdotNET-SgpConstants-EarthRotationPerMinRad 'SGPdotNET.SgpConstants.EarthRotationPerMinRad')
  - [EarthRotationPerSiderealDay](#F-SGPdotNET-SgpConstants-EarthRotationPerSiderealDay 'SGPdotNET.SgpConstants.EarthRotationPerSiderealDay')
  - [EpochJan100H1900](#F-SGPdotNET-SgpConstants-EpochJan100H1900 'SGPdotNET.SgpConstants.EpochJan100H1900')
  - [EpochJan112H1900](#F-SGPdotNET-SgpConstants-EpochJan112H1900 'SGPdotNET.SgpConstants.EpochJan112H1900')
  - [EpochJan112H2000](#F-SGPdotNET-SgpConstants-EpochJan112H2000 'SGPdotNET.SgpConstants.EpochJan112H2000')
  - [HoursPerDay](#F-SGPdotNET-SgpConstants-HoursPerDay 'SGPdotNET.SgpConstants.HoursPerDay')
  - [KmPerAu](#F-SGPdotNET-SgpConstants-KmPerAu 'SGPdotNET.SgpConstants.KmPerAu')
  - [MinutesPerDay](#F-SGPdotNET-SgpConstants-MinutesPerDay 'SGPdotNET.SgpConstants.MinutesPerDay')
  - [Q0](#F-SGPdotNET-SgpConstants-Q0 'SGPdotNET.SgpConstants.Q0')
  - [Qoms2T](#F-SGPdotNET-SgpConstants-Qoms2T 'SGPdotNET.SgpConstants.Qoms2T')
  - [ReciprocalOfMinutesPerTimeUnit](#F-SGPdotNET-SgpConstants-ReciprocalOfMinutesPerTimeUnit 'SGPdotNET.SgpConstants.ReciprocalOfMinutesPerTimeUnit')
  - [S](#F-SGPdotNET-SgpConstants-S 'SGPdotNET.SgpConstants.S')
  - [S0](#F-SGPdotNET-SgpConstants-S0 'SGPdotNET.SgpConstants.S0')
  - [SecondsPerDay](#F-SGPdotNET-SgpConstants-SecondsPerDay 'SGPdotNET.SgpConstants.SecondsPerDay')
  - [TwoPi](#F-SGPdotNET-SgpConstants-TwoPi 'SGPdotNET.SgpConstants.TwoPi')
  - [TwoThirds](#F-SGPdotNET-SgpConstants-TwoThirds 'SGPdotNET.SgpConstants.TwoThirds')
  - [ZonalHarmonicJ2](#F-SGPdotNET-SgpConstants-ZonalHarmonicJ2 'SGPdotNET.SgpConstants.ZonalHarmonicJ2')
  - [ZonalHarmonicJ3](#F-SGPdotNET-SgpConstants-ZonalHarmonicJ3 'SGPdotNET.SgpConstants.ZonalHarmonicJ3')
  - [ZonalHarmonicJ4](#F-SGPdotNET-SgpConstants-ZonalHarmonicJ4 'SGPdotNET.SgpConstants.ZonalHarmonicJ4')
- [TimeExtensions](#T-SGPdotNET-TimeExtensions 'SGPdotNET.TimeExtensions')
  - [ToGreenwichSiderealTime(dt)](#M-SGPdotNET-TimeExtensions-ToGreenwichSiderealTime-System-DateTime- 'SGPdotNET.TimeExtensions.ToGreenwichSiderealTime(System.DateTime)')
  - [ToJulian(dt)](#M-SGPdotNET-TimeExtensions-ToJulian-System-DateTime- 'SGPdotNET.TimeExtensions.ToJulian(System.DateTime)')
  - [ToLocalMeanSiderealTime(dt,longitude)](#M-SGPdotNET-TimeExtensions-ToLocalMeanSiderealTime-System-DateTime,System-Double- 'SGPdotNET.TimeExtensions.ToLocalMeanSiderealTime(System.DateTime,System.Double)')
- [Tle](#T-SGPdotNET-Tle 'SGPdotNET.Tle')
  - [#ctor(lineOne,lineTwo)](#M-SGPdotNET-Tle-#ctor-System-String,System-String- 'SGPdotNET.Tle.#ctor(System.String,System.String)')
  - [#ctor(name,lineOne,lineTwo)](#M-SGPdotNET-Tle-#ctor-System-String,System-String,System-String- 'SGPdotNET.Tle.#ctor(System.String,System.String,System.String)')
  - [#ctor(tle)](#M-SGPdotNET-Tle-#ctor-SGPdotNET-Tle- 'SGPdotNET.Tle.#ctor(SGPdotNET.Tle)')
  - [BStarDragTerm](#P-SGPdotNET-Tle-BStarDragTerm 'SGPdotNET.Tle.BStarDragTerm')
  - [Eccentricity](#P-SGPdotNET-Tle-Eccentricity 'SGPdotNET.Tle.Eccentricity')
  - [Epoch](#P-SGPdotNET-Tle-Epoch 'SGPdotNET.Tle.Epoch')
  - [IntDesignator](#P-SGPdotNET-Tle-IntDesignator 'SGPdotNET.Tle.IntDesignator')
  - [Line1](#P-SGPdotNET-Tle-Line1 'SGPdotNET.Tle.Line1')
  - [Line2](#P-SGPdotNET-Tle-Line2 'SGPdotNET.Tle.Line2')
  - [MeanMotionDdtOver6](#P-SGPdotNET-Tle-MeanMotionDdtOver6 'SGPdotNET.Tle.MeanMotionDdtOver6')
  - [MeanMotionDtOver2](#P-SGPdotNET-Tle-MeanMotionDtOver2 'SGPdotNET.Tle.MeanMotionDtOver2')
  - [MeanMotionRevPerDay](#P-SGPdotNET-Tle-MeanMotionRevPerDay 'SGPdotNET.Tle.MeanMotionRevPerDay')
  - [Name](#P-SGPdotNET-Tle-Name 'SGPdotNET.Tle.Name')
  - [NoradNumber](#P-SGPdotNET-Tle-NoradNumber 'SGPdotNET.Tle.NoradNumber')
  - [OrbitNumber](#P-SGPdotNET-Tle-OrbitNumber 'SGPdotNET.Tle.OrbitNumber')
  - [GetArgumentPerigee(inDegrees)](#M-SGPdotNET-Tle-GetArgumentPerigee-System-Boolean- 'SGPdotNET.Tle.GetArgumentPerigee(System.Boolean)')
  - [GetInclination(inDegrees)](#M-SGPdotNET-Tle-GetInclination-System-Boolean- 'SGPdotNET.Tle.GetInclination(System.Boolean)')
  - [GetMeanAnomaly(inDegrees)](#M-SGPdotNET-Tle-GetMeanAnomaly-System-Boolean- 'SGPdotNET.Tle.GetMeanAnomaly(System.Boolean)')
  - [GetRightAscendingNode(inDegrees)](#M-SGPdotNET-Tle-GetRightAscendingNode-System-Boolean- 'SGPdotNET.Tle.GetRightAscendingNode(System.Boolean)')
  - [ToString()](#M-SGPdotNET-Tle-ToString 'SGPdotNET.Tle.ToString')
- [TleException](#T-SGPdotNET-TleException 'SGPdotNET.TleException')
  - [#ctor(e)](#M-SGPdotNET-TleException-#ctor-System-String- 'SGPdotNET.TleException.#ctor(System.String)')
- [TopocentricCoordinate](#T-SGPdotNET-TopocentricCoordinate 'SGPdotNET.TopocentricCoordinate')
  - [#ctor()](#M-SGPdotNET-TopocentricCoordinate-#ctor 'SGPdotNET.TopocentricCoordinate.#ctor')
  - [#ctor(azimuth,elevation,range,rangeRate)](#M-SGPdotNET-TopocentricCoordinate-#ctor-System-Double,System-Double,System-Double,System-Double- 'SGPdotNET.TopocentricCoordinate.#ctor(System.Double,System.Double,System.Double,System.Double)')
  - [#ctor(topo)](#M-SGPdotNET-TopocentricCoordinate-#ctor-SGPdotNET-TopocentricCoordinate- 'SGPdotNET.TopocentricCoordinate.#ctor(SGPdotNET.TopocentricCoordinate)')
  - [Azimuth](#P-SGPdotNET-TopocentricCoordinate-Azimuth 'SGPdotNET.TopocentricCoordinate.Azimuth')
  - [Elevation](#P-SGPdotNET-TopocentricCoordinate-Elevation 'SGPdotNET.TopocentricCoordinate.Elevation')
  - [Range](#P-SGPdotNET-TopocentricCoordinate-Range 'SGPdotNET.TopocentricCoordinate.Range')
  - [RangeRate](#P-SGPdotNET-TopocentricCoordinate-RangeRate 'SGPdotNET.TopocentricCoordinate.RangeRate')
  - [Equals()](#M-SGPdotNET-TopocentricCoordinate-Equals-System-Object- 'SGPdotNET.TopocentricCoordinate.Equals(System.Object)')
  - [Equals(other)](#M-SGPdotNET-TopocentricCoordinate-Equals-SGPdotNET-TopocentricCoordinate- 'SGPdotNET.TopocentricCoordinate.Equals(SGPdotNET.TopocentricCoordinate)')
  - [GetHashCode()](#M-SGPdotNET-TopocentricCoordinate-GetHashCode 'SGPdotNET.TopocentricCoordinate.GetHashCode')
  - [ToString()](#M-SGPdotNET-TopocentricCoordinate-ToString 'SGPdotNET.TopocentricCoordinate.ToString')
- [Vector3](#T-SGPdotNET-Vector3 'SGPdotNET.Vector3')
  - [#ctor()](#M-SGPdotNET-Vector3-#ctor 'SGPdotNET.Vector3.#ctor')
  - [#ctor(x,y,z)](#M-SGPdotNET-Vector3-#ctor-System-Double,System-Double,System-Double- 'SGPdotNET.Vector3.#ctor(System.Double,System.Double,System.Double)')
  - [#ctor(v)](#M-SGPdotNET-Vector3-#ctor-SGPdotNET-Vector3- 'SGPdotNET.Vector3.#ctor(SGPdotNET.Vector3)')
  - [Length](#P-SGPdotNET-Vector3-Length 'SGPdotNET.Vector3.Length')
  - [X](#P-SGPdotNET-Vector3-X 'SGPdotNET.Vector3.X')
  - [Y](#P-SGPdotNET-Vector3-Y 'SGPdotNET.Vector3.Y')
  - [Z](#P-SGPdotNET-Vector3-Z 'SGPdotNET.Vector3.Z')
  - [Dot(vec)](#M-SGPdotNET-Vector3-Dot-SGPdotNET-Vector3- 'SGPdotNET.Vector3.Dot(SGPdotNET.Vector3)')
  - [Equals()](#M-SGPdotNET-Vector3-Equals-System-Object- 'SGPdotNET.Vector3.Equals(System.Object)')
  - [GetHashCode()](#M-SGPdotNET-Vector3-GetHashCode 'SGPdotNET.Vector3.GetHashCode')
  - [op_Addition(v,v2)](#M-SGPdotNET-Vector3-op_Addition-SGPdotNET-Vector3,SGPdotNET-Vector3- 'SGPdotNET.Vector3.op_Addition(SGPdotNET.Vector3,SGPdotNET.Vector3)')
  - [op_Division(v,v2)](#M-SGPdotNET-Vector3-op_Division-SGPdotNET-Vector3,SGPdotNET-Vector3- 'SGPdotNET.Vector3.op_Division(SGPdotNET.Vector3,SGPdotNET.Vector3)')
  - [op_Division(v,v2)](#M-SGPdotNET-Vector3-op_Division-SGPdotNET-Vector3,System-Double- 'SGPdotNET.Vector3.op_Division(SGPdotNET.Vector3,System.Double)')
  - [op_Multiply(v,v2)](#M-SGPdotNET-Vector3-op_Multiply-SGPdotNET-Vector3,SGPdotNET-Vector3- 'SGPdotNET.Vector3.op_Multiply(SGPdotNET.Vector3,SGPdotNET.Vector3)')
  - [op_Multiply(v,v2)](#M-SGPdotNET-Vector3-op_Multiply-SGPdotNET-Vector3,System-Double- 'SGPdotNET.Vector3.op_Multiply(SGPdotNET.Vector3,System.Double)')
  - [op_Subtraction(v,v2)](#M-SGPdotNET-Vector3-op_Subtraction-SGPdotNET-Vector3,SGPdotNET-Vector3- 'SGPdotNET.Vector3.op_Subtraction(SGPdotNET.Vector3,SGPdotNET.Vector3)')
  - [ToString()](#M-SGPdotNET-Vector3-ToString 'SGPdotNET.Vector3.ToString')

<a name='assembly'></a>
# SGP.NET [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-SGPdotNET-Sgp4-CommonConstants'></a>
## CommonConstants [#](#T-SGPdotNET-Sgp4-CommonConstants 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

SGPdotNET.Sgp4

<a name='F-SGPdotNET-Sgp4-CommonConstants-Omgdot'></a>
### Omgdot `constants` [#](#F-SGPdotNET-Sgp4-CommonConstants-Omgdot 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Secular rate of omega (radians/sec)

<a name='F-SGPdotNET-Sgp4-CommonConstants-Xmdot'></a>
### Xmdot `constants` [#](#F-SGPdotNET-Sgp4-CommonConstants-Xmdot 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Secular rate of xnode (radians/sec)

<a name='F-SGPdotNET-Sgp4-CommonConstants-Xnodot'></a>
### Xnodot `constants` [#](#F-SGPdotNET-Sgp4-CommonConstants-Xnodot 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Secular rate of xnode (radians/sec)

<a name='T-SGPdotNET-Coordinate'></a>
## Coordinate [#](#T-SGPdotNET-Coordinate 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

SGPdotNET

##### Summary

Stores a generic location

<a name='M-SGPdotNET-Coordinate-DistanceTo-SGPdotNET-Coordinate-'></a>
### DistanceTo(to) `method` [#](#M-SGPdotNET-Coordinate-DistanceTo-SGPdotNET-Coordinate- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Calculates the Great Circle distance (km) to another coordinate

##### Returns

The distance between the coordinates, in kilometers

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| to | [SGPdotNET.Coordinate](#T-SGPdotNET-Coordinate 'SGPdotNET.Coordinate') | The coordinate to measure against |

<a name='M-SGPdotNET-Coordinate-DistanceToRadians-SGPdotNET-Coordinate-'></a>
### DistanceToRadians(to) `method` [#](#M-SGPdotNET-Coordinate-DistanceToRadians-SGPdotNET-Coordinate- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Calculates the Great Circle distance (radians) to another geodetic coordinate

##### Returns

The distance between the coordinates, in radians

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| to | [SGPdotNET.Coordinate](#T-SGPdotNET-Coordinate 'SGPdotNET.Coordinate') | The coordinate to measure against |

<a name='M-SGPdotNET-Coordinate-GetFootprint'></a>
### GetFootprint() `method` [#](#M-SGPdotNET-Coordinate-GetFootprint 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Calculates the visibility radius (km) of the satellite by which any distances from this position less than the radius are able to see this position

##### Returns

The visibility radius, in kilometers

##### Parameters

This method has no parameters.

<a name='M-SGPdotNET-Coordinate-GetFootprintRadians'></a>
### GetFootprintRadians() `method` [#](#M-SGPdotNET-Coordinate-GetFootprintRadians 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Calculates the visibility radius (radians) of the satellite by which any distances from this position less than the radius are able to see this position

##### Returns

The visibility radius, in radians

##### Parameters

This method has no parameters.

<a name='M-SGPdotNET-Coordinate-LookAt-SGPdotNET-Coordinate,System-Nullable{System-DateTime}-'></a>
### LookAt(time,to) `method` [#](#M-SGPdotNET-Coordinate-LookAt-SGPdotNET-Coordinate,System-Nullable{System-DateTime}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Calculates the look angles between this coordinate and target

##### Returns

The topocentric angles between this coordinate and another

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| time | [SGPdotNET.Coordinate](#T-SGPdotNET-Coordinate 'SGPdotNET.Coordinate') | The time of observation |
| to | [System.Nullable{System.DateTime}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable 'System.Nullable{System.DateTime}') | The coordinate to observe |

<a name='M-SGPdotNET-Coordinate-ToEci-System-DateTime-'></a>
### ToEci(dt) `method` [#](#M-SGPdotNET-Coordinate-ToEci-System-DateTime- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts this position to an ECI one

##### Returns

The position in an ECI reference frame with the supplied time

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The time for the ECI frame |

<a name='M-SGPdotNET-Coordinate-ToGeodetic'></a>
### ToGeodetic() `method` [#](#M-SGPdotNET-Coordinate-ToGeodetic 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts this ECI position to a geodetic one

##### Returns

The position in a geodetic reference frame

##### Parameters

This method has no parameters.

<a name='M-SGPdotNET-Coordinate-ToSphericalEcef'></a>
### ToSphericalEcef() `method` [#](#M-SGPdotNET-Coordinate-ToSphericalEcef 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts this position to an ECEF one, assuming a spherical earth

##### Returns

A spherical ECEF coordinate vector

##### Parameters

This method has no parameters.

<a name='T-SGPdotNET-DecayedException'></a>
## DecayedException [#](#T-SGPdotNET-DecayedException 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

SGPdotNET

##### Summary

Exception thrown by the propagator when a satellite decays

<a name='M-SGPdotNET-DecayedException-#ctor-System-DateTime,SGPdotNET-Vector3,SGPdotNET-Vector3-'></a>
### #ctor(time,position,velocity) `constructor` [#](#M-SGPdotNET-DecayedException-#ctor-System-DateTime,SGPdotNET-Vector3,SGPdotNET-Vector3- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructor

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| time | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | Time of the event |
| position | [SGPdotNET.Vector3](#T-SGPdotNET-Vector3 'SGPdotNET.Vector3') | Position of the satellite at time |
| velocity | [SGPdotNET.Vector3](#T-SGPdotNET-Vector3 'SGPdotNET.Vector3') | Velocity of the satellite at time |

<a name='P-SGPdotNET-DecayedException-Position'></a>
### Position `property` [#](#P-SGPdotNET-DecayedException-Position 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Position of the satellite at time

<a name='P-SGPdotNET-DecayedException-Time'></a>
### Time `property` [#](#P-SGPdotNET-DecayedException-Time 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Time of the event

<a name='P-SGPdotNET-DecayedException-Velocity'></a>
### Velocity `property` [#](#P-SGPdotNET-DecayedException-Velocity 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Velocity of the satellite at time

<a name='T-SGPdotNET-Sgp4-DeepSpaceConstants'></a>
## DeepSpaceConstants [#](#T-SGPdotNET-Sgp4-DeepSpaceConstants 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

SGPdotNET.Sgp4

<a name='F-SGPdotNET-Sgp4-DeepSpaceConstants-ResonanceFlag'></a>
### ResonanceFlag `constants` [#](#F-SGPdotNET-Sgp4-DeepSpaceConstants-ResonanceFlag 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether the deep space orbit is geopotential resonance for 12 hour orbits

<a name='F-SGPdotNET-Sgp4-DeepSpaceConstants-SynchronousFlag'></a>
### SynchronousFlag `constants` [#](#F-SGPdotNET-Sgp4-DeepSpaceConstants-SynchronousFlag 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Whether the deep space orbit is 24h synchronous resonance

<a name='T-SGPdotNET-EciCoordinate'></a>
## EciCoordinate [#](#T-SGPdotNET-EciCoordinate 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

SGPdotNET

##### Summary

Stores an Earth-centered inertial position for a particular time

<a name='M-SGPdotNET-EciCoordinate-#ctor'></a>
### #ctor() `constructor` [#](#M-SGPdotNET-EciCoordinate-#ctor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new ECI coordinate at the origin

##### Parameters

This constructor has no parameters.

<a name='M-SGPdotNET-EciCoordinate-#ctor-System-DateTime,System-Double,System-Double,System-Double-'></a>
### #ctor(dt,latitude,longitude,altitude) `constructor` [#](#M-SGPdotNET-EciCoordinate-#ctor-System-DateTime,System-Double,System-Double,System-Double- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new ECI coordinate with the specified values

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The date to be used for this position |
| latitude | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The latitude in degrees |
| longitude | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The longitude in degrees |
| altitude | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The altitude in kilometers |

<a name='M-SGPdotNET-EciCoordinate-#ctor-System-DateTime,SGPdotNET-Coordinate-'></a>
### #ctor(dt,coord) `constructor` [#](#M-SGPdotNET-EciCoordinate-#ctor-System-DateTime,SGPdotNET-Coordinate- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new ECI coordinate with the specified values

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The date to be used for this position |
| coord | [SGPdotNET.Coordinate](#T-SGPdotNET-Coordinate 'SGPdotNET.Coordinate') | The position top copy |

<a name='M-SGPdotNET-EciCoordinate-#ctor-System-DateTime,SGPdotNET-Vector3-'></a>
### #ctor(dt,position) `constructor` [#](#M-SGPdotNET-EciCoordinate-#ctor-System-DateTime,SGPdotNET-Vector3- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new ECI coordinate with the specified values

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The date to be used for this position |
| position | [SGPdotNET.Vector3](#T-SGPdotNET-Vector3 'SGPdotNET.Vector3') | The ECI vector position |

<a name='M-SGPdotNET-EciCoordinate-#ctor-System-DateTime,SGPdotNET-Vector3,SGPdotNET-Vector3-'></a>
### #ctor(dt,position,velocity) `constructor` [#](#M-SGPdotNET-EciCoordinate-#ctor-System-DateTime,SGPdotNET-Vector3,SGPdotNET-Vector3- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new ECI coordinate with the specified values

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The date to be used for this position |
| position | [SGPdotNET.Vector3](#T-SGPdotNET-Vector3 'SGPdotNET.Vector3') | The ECI position vector |
| velocity | [SGPdotNET.Vector3](#T-SGPdotNET-Vector3 'SGPdotNET.Vector3') | The ECI velocity vector |

<a name='P-SGPdotNET-EciCoordinate-Position'></a>
### Position `property` [#](#P-SGPdotNET-EciCoordinate-Position 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The position component of the coordinate

<a name='P-SGPdotNET-EciCoordinate-Time'></a>
### Time `property` [#](#P-SGPdotNET-EciCoordinate-Time 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The time component of the coordinate

<a name='P-SGPdotNET-EciCoordinate-Velocity'></a>
### Velocity `property` [#](#P-SGPdotNET-EciCoordinate-Velocity 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

THe velocity component of the coordinate

<a name='M-SGPdotNET-EciCoordinate-Equals-System-Object-'></a>
### Equals() `method` [#](#M-SGPdotNET-EciCoordinate-Equals-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-SGPdotNET-EciCoordinate-GetHashCode'></a>
### GetHashCode() `method` [#](#M-SGPdotNET-EciCoordinate-GetHashCode 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-SGPdotNET-EciCoordinate-ToEci-System-DateTime-'></a>
### ToEci() `method` [#](#M-SGPdotNET-EciCoordinate-ToEci-System-DateTime- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-SGPdotNET-EciCoordinate-ToGeodetic'></a>
### ToGeodetic() `method` [#](#M-SGPdotNET-EciCoordinate-ToGeodetic 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts this ECI position to a geodetic one

##### Returns

The position in a geodetic reference frame

##### Parameters

This method has no parameters.

<a name='M-SGPdotNET-EciCoordinate-ToString'></a>
### ToString() `method` [#](#M-SGPdotNET-EciCoordinate-ToString 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='T-SGPdotNET-GeodeticCoordinate'></a>
## GeodeticCoordinate [#](#T-SGPdotNET-GeodeticCoordinate 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

SGPdotNET

##### Summary

Stores a geodetic location

<a name='M-SGPdotNET-GeodeticCoordinate-#ctor'></a>
### #ctor() `constructor` [#](#M-SGPdotNET-GeodeticCoordinate-#ctor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new geodetic coordinate at the origin

##### Parameters

This constructor has no parameters.

<a name='M-SGPdotNET-GeodeticCoordinate-#ctor-System-Double,System-Double,System-Double,System-Boolean-'></a>
### #ctor(lat,lon,alt,isRadians) `constructor` [#](#M-SGPdotNET-GeodeticCoordinate-#ctor-System-Double,System-Double,System-Double,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new geodetic coordinate with the specified values

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| lat | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The latitude (degrees by default) |
| lon | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The longitude (degrees by default) |
| alt | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The altitude in kilometers |
| isRadians | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | True if the provided latitude and longitude are in radians |

<a name='M-SGPdotNET-GeodeticCoordinate-#ctor-SGPdotNET-Coordinate-'></a>
### #ctor(coord) `constructor` [#](#M-SGPdotNET-GeodeticCoordinate-#ctor-SGPdotNET-Coordinate- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new geodetic coordinate as a copy of the specified one

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| coord | [SGPdotNET.Coordinate](#T-SGPdotNET-Coordinate 'SGPdotNET.Coordinate') | Object to copy from |

<a name='P-SGPdotNET-GeodeticCoordinate-Altitude'></a>
### Altitude `property` [#](#P-SGPdotNET-GeodeticCoordinate-Altitude 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Altitude in kilometers

<a name='P-SGPdotNET-GeodeticCoordinate-Latitude'></a>
### Latitude `property` [#](#P-SGPdotNET-GeodeticCoordinate-Latitude 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Latitude in radians, where -PI <= latitude < PI

<a name='P-SGPdotNET-GeodeticCoordinate-Longitude'></a>
### Longitude `property` [#](#P-SGPdotNET-GeodeticCoordinate-Longitude 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Longitude in radians, where -PI/2 <= latitude < PI/2

<a name='M-SGPdotNET-GeodeticCoordinate-Equals-System-Object-'></a>
### Equals() `method` [#](#M-SGPdotNET-GeodeticCoordinate-Equals-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-SGPdotNET-GeodeticCoordinate-Equals-SGPdotNET-GeodeticCoordinate-'></a>
### Equals(other) `method` [#](#M-SGPdotNET-GeodeticCoordinate-Equals-SGPdotNET-GeodeticCoordinate- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Checks equality between this object and another

##### Returns

True if the two objects are equal

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| other | [SGPdotNET.GeodeticCoordinate](#T-SGPdotNET-GeodeticCoordinate 'SGPdotNET.GeodeticCoordinate') | The other object of comparison |

<a name='M-SGPdotNET-GeodeticCoordinate-GetHashCode'></a>
### GetHashCode() `method` [#](#M-SGPdotNET-GeodeticCoordinate-GetHashCode 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-SGPdotNET-GeodeticCoordinate-ToEci-System-DateTime-'></a>
### ToEci(dt) `method` [#](#M-SGPdotNET-GeodeticCoordinate-ToEci-System-DateTime- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts this geodetic position to an ECI one

##### Returns

The position in an ECI reference frame with the supplied time

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The time for the ECI frame |

<a name='M-SGPdotNET-GeodeticCoordinate-ToGeodetic'></a>
### ToGeodetic() `method` [#](#M-SGPdotNET-GeodeticCoordinate-ToGeodetic 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-SGPdotNET-GeodeticCoordinate-ToString'></a>
### ToString() `method` [#](#M-SGPdotNET-GeodeticCoordinate-ToString 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='T-SGPdotNET-GroundStation'></a>
## GroundStation [#](#T-SGPdotNET-GroundStation 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

SGPdotNET

##### Summary

A representation of a ground station that can observe satellites

<a name='M-SGPdotNET-GroundStation-#ctor-SGPdotNET-Coordinate-'></a>
### #ctor(location) `constructor` [#](#M-SGPdotNET-GroundStation-#ctor-SGPdotNET-Coordinate- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new ground station at the specified location

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| location | [SGPdotNET.Coordinate](#T-SGPdotNET-Coordinate 'SGPdotNET.Coordinate') | The location of the ground station |

<a name='P-SGPdotNET-GroundStation-Location'></a>
### Location `property` [#](#P-SGPdotNET-GroundStation-Location 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The location of the ground station

<a name='M-SGPdotNET-GroundStation-IsVisible-SGPdotNET-EciCoordinate,System-Double-'></a>
### IsVisible(pos,minElevation) `method` [#](#M-SGPdotNET-GroundStation-IsVisible-SGPdotNET-EciCoordinate,System-Double- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Tests whether or not a satellite is above a specified elevation, defaulting to 0 degrees

##### Returns

True if the satellite is above the specified elevation, false otherwise

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| pos | [SGPdotNET.EciCoordinate](#T-SGPdotNET-EciCoordinate 'SGPdotNET.EciCoordinate') | The position to check |
| minElevation | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The minimum elevation required to be "visible" |

<a name='M-SGPdotNET-GroundStation-Observe-SGPdotNET-Satellite,System-DateTime,System-DateTime,System-TimeSpan-'></a>
### Observe(satellite,start,end,deltaTime) `method` [#](#M-SGPdotNET-GroundStation-Observe-SGPdotNET-Satellite,System-DateTime,System-DateTime,System-TimeSpan- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a list of all of the predicted observations within the specified time period, such that an AOS for the satellite from this ground station is seen at or after the start parameter

##### Returns

A list of observations where an AOS is seen at or after the start parameter

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| satellite | [SGPdotNET.Satellite](#T-SGPdotNET-Satellite 'SGPdotNET.Satellite') | The satellite to observe |
| start | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The time to start observing |
| end | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The time to end observing |
| deltaTime | [System.TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') | The time step for the prediction simulation |

<a name='T-SGPdotNET-ITleProvider'></a>
## ITleProvider [#](#T-SGPdotNET-ITleProvider 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

SGPdotNET

##### Summary

Provides a class to retrieve TLEs from a resource

<a name='M-SGPdotNET-ITleProvider-GetTle-System-Int32-'></a>
### GetTle(satelliteId) `method` [#](#M-SGPdotNET-ITleProvider-GetTle-System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Queries the source and retrieves a two-line set for the specified satellite

##### Returns

The remote TLE for the specified satellite

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| satelliteId | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The satellite to retrieve |

<a name='T-SGPdotNET-OrbitalElements'></a>
## OrbitalElements [#](#T-SGPdotNET-OrbitalElements 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

SGPdotNET

##### Summary

Container for the extracted orbital elements used by the SGP4 propagator.

<a name='M-SGPdotNET-OrbitalElements-#ctor-SGPdotNET-Tle-'></a>
### #ctor(tle) `constructor` [#](#M-SGPdotNET-OrbitalElements-#ctor-SGPdotNET-Tle- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new numerical orbital element descriptor set for the provided two-line element set

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tle | [SGPdotNET.Tle](#T-SGPdotNET-Tle 'SGPdotNET.Tle') | The set to extract numerical values from |

<a name='P-SGPdotNET-OrbitalElements-ArgumentPerigee'></a>
### ArgumentPerigee `property` [#](#P-SGPdotNET-OrbitalElements-ArgumentPerigee 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The OMEGAO argument of perigree, in degrees

<a name='P-SGPdotNET-OrbitalElements-AscendingNode'></a>
### AscendingNode `property` [#](#P-SGPdotNET-OrbitalElements-AscendingNode 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The XNODEO right ascension of the ascending node, in degrees

<a name='P-SGPdotNET-OrbitalElements-BStar'></a>
### BStar `property` [#](#P-SGPdotNET-OrbitalElements-BStar 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

BSTAR drag term

<a name='P-SGPdotNET-OrbitalElements-Eccentricity'></a>
### Eccentricity `property` [#](#P-SGPdotNET-OrbitalElements-Eccentricity 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Eccentricity

<a name='P-SGPdotNET-OrbitalElements-Epoch'></a>
### Epoch `property` [#](#P-SGPdotNET-OrbitalElements-Epoch 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The epoch of the element

<a name='P-SGPdotNET-OrbitalElements-Inclination'></a>
### Inclination `property` [#](#P-SGPdotNET-OrbitalElements-Inclination 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Inclination, in degrees

<a name='P-SGPdotNET-OrbitalElements-MeanAnomoly'></a>
### MeanAnomoly `property` [#](#P-SGPdotNET-OrbitalElements-MeanAnomoly 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The XMO mean anomoly, in dgerees

<a name='P-SGPdotNET-OrbitalElements-MeanMotion'></a>
### MeanMotion `property` [#](#P-SGPdotNET-OrbitalElements-MeanMotion 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The XNO mean motion, in revolutions per day

<a name='P-SGPdotNET-OrbitalElements-Perigee'></a>
### Perigee `property` [#](#P-SGPdotNET-OrbitalElements-Perigee 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The perigree, in kilometers

<a name='P-SGPdotNET-OrbitalElements-Period'></a>
### Period `property` [#](#P-SGPdotNET-OrbitalElements-Period 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Time, in days, of revolution (recovered from 1 / MeanMotion)

<a name='P-SGPdotNET-OrbitalElements-RecoveredMeanMotion'></a>
### RecoveredMeanMotion `property` [#](#P-SGPdotNET-OrbitalElements-RecoveredMeanMotion 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The XNODP recovered mean motion

<a name='P-SGPdotNET-OrbitalElements-RecoveredSemiMajorAxis'></a>
### RecoveredSemiMajorAxis `property` [#](#P-SGPdotNET-OrbitalElements-RecoveredSemiMajorAxis 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The AODP recovered semi-major axis

<a name='M-SGPdotNET-OrbitalElements-Equals-System-Object-'></a>
### Equals() `method` [#](#M-SGPdotNET-OrbitalElements-Equals-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-SGPdotNET-OrbitalElements-GetHashCode'></a>
### GetHashCode() `method` [#](#M-SGPdotNET-OrbitalElements-GetHashCode 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='T-SGPdotNET-RemoteTleProvider'></a>
## RemoteTleProvider [#](#T-SGPdotNET-RemoteTleProvider 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

SGPdotNET

##### Summary

*Inherit from parent.*

##### Summary

Provides a class to retrieve TLEs from a remote network resource

<a name='M-SGPdotNET-RemoteTleProvider-#ctor-System-Collections-Generic-IEnumerable{System-Security-Policy-Url},System-Boolean-'></a>
### #ctor(sources,threeLine) `constructor` [#](#M-SGPdotNET-RemoteTleProvider-#ctor-System-Collections-Generic-IEnumerable{System-Security-Policy-Url},System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructor

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sources | [System.Collections.Generic.IEnumerable{System.Security.Policy.Url}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Security.Policy.Url}') | The sources that should be queried |
| threeLine | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | True if the TLEs contain a third, preceding name line (3le format) |

<a name='M-SGPdotNET-RemoteTleProvider-Dispose'></a>
### Dispose() `method` [#](#M-SGPdotNET-RemoteTleProvider-Dispose 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-SGPdotNET-RemoteTleProvider-GetTle-System-Int32-'></a>
### GetTle(satelliteId) `method` [#](#M-SGPdotNET-RemoteTleProvider-GetTle-System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

*Inherit from parent.*

##### Summary

Queries the source and retrieves a two-line set for the specified satellite

##### Returns

The remote TLE for the specified satellite

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| satelliteId | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The satellite to retrieve |

<a name='T-SGPdotNET-Satellite'></a>
## Satellite [#](#T-SGPdotNET-Satellite 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

SGPdotNET

##### Summary

A representation of a satellite in orbit

<a name='M-SGPdotNET-Satellite-#ctor-System-String,System-String-'></a>
### #ctor(tle1,tle2) `constructor` [#](#M-SGPdotNET-Satellite-#ctor-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

*Inherit from parent.*

##### Summary

Constructor

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tle1 | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The first line of the set |
| tle2 | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The second line of the set |

<a name='M-SGPdotNET-Satellite-#ctor-System-String,System-String,System-String-'></a>
### #ctor(name,tle1,tle2) `constructor` [#](#M-SGPdotNET-Satellite-#ctor-System-String,System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructor

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the satellite |
| tle1 | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The first line of the set |
| tle2 | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The second line of the set |

<a name='M-SGPdotNET-Satellite-#ctor-SGPdotNET-Tle-'></a>
### #ctor(tle) `constructor` [#](#M-SGPdotNET-Satellite-#ctor-SGPdotNET-Tle- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructor

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tle | [SGPdotNET.Tle](#T-SGPdotNET-Tle 'SGPdotNET.Tle') | The two-line representation of the satellite |

<a name='P-SGPdotNET-Satellite-Name'></a>
### Name `property` [#](#P-SGPdotNET-Satellite-Name 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The name of this satellite

<a name='M-SGPdotNET-Satellite-GetFootprintBoundary'></a>
### GetFootprintBoundary() `method` [#](#M-SGPdotNET-Satellite-GetFootprintBoundary 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets a list of geodetic coordinates which define the bounds of the visibility footprint

##### Returns

A list of geodetic coordinates

##### Parameters

This method has no parameters.

<a name='M-SGPdotNET-Satellite-GetFootprintBoundary-System-DateTime,System-Int32-'></a>
### GetFootprintBoundary(time,numPoints) `method` [#](#M-SGPdotNET-Satellite-GetFootprintBoundary-System-DateTime,System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets a list of geodetic coordinates which define the bounds of the visibility footprint at a specific time

##### Returns

A list of geodetic coordinates for the specified time

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| time | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The time to predict the footprint |
| numPoints | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of points in the resulting circle |

<a name='M-SGPdotNET-Satellite-GetFootprintSize'></a>
### GetFootprintSize() `method` [#](#M-SGPdotNET-Satellite-GetFootprintSize 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the surface distance (km) from the satellite's location which defines the bounds of the visibility footprint

##### Returns

The foorptint circle radius, in kilometers

##### Parameters

This method has no parameters.

<a name='M-SGPdotNET-Satellite-GetFootprintSize-System-DateTime-'></a>
### GetFootprintSize(time) `method` [#](#M-SGPdotNET-Satellite-GetFootprintSize-System-DateTime- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the surface distance (km) from the satellite's location which defines the bounds of the visibility footprint at a specific time

##### Returns

The foorptint circle radius, in kilometers

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| time | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The time to predict the footprint |

<a name='M-SGPdotNET-Satellite-GetFootprintSizeRadians'></a>
### GetFootprintSizeRadians() `method` [#](#M-SGPdotNET-Satellite-GetFootprintSizeRadians 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the surface distance (radians) from the satellite's location which defines the bounds of the visibility footprint

##### Returns

The foorptint circle radius, in kilometers

##### Parameters

This method has no parameters.

<a name='M-SGPdotNET-Satellite-GetFootprintSizeRadians-System-DateTime-'></a>
### GetFootprintSizeRadians(time) `method` [#](#M-SGPdotNET-Satellite-GetFootprintSizeRadians-System-DateTime- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the surface distance (radians) from the satellite's location which defines the bounds of the visibility footprint at a specific time

##### Returns

The foorptint circle radius, in kilometers

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| time | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The time to predict the footprint |

<a name='M-SGPdotNET-Satellite-Predict'></a>
### Predict() `method` [#](#M-SGPdotNET-Satellite-Predict 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Predicts the satellite's real-time location

##### Returns

An ECI coordinate set representing the satellite

##### Parameters

This method has no parameters.

<a name='M-SGPdotNET-Satellite-Predict-System-DateTime-'></a>
### Predict(time) `method` [#](#M-SGPdotNET-Satellite-Predict-System-DateTime- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Predicts the satellite's location at a specific time

##### Returns

An ECI coordinate set representing the satellite at the given time

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| time | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The time of observation |

<a name='T-SGPdotNET-SatelliteException'></a>
## SatelliteException [#](#T-SGPdotNET-SatelliteException 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

SGPdotNET

##### Summary

Exception thrown by the propagator during initialization when a satellite has erroneous values

<a name='M-SGPdotNET-SatelliteException-#ctor-System-String-'></a>
### #ctor(e) `constructor` [#](#M-SGPdotNET-SatelliteException-#ctor-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructor

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Message for the exception |

<a name='T-SGPdotNET-SatelliteObservation'></a>
## SatelliteObservation [#](#T-SGPdotNET-SatelliteObservation 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

SGPdotNET

##### Summary

Stores a satellite observation

<a name='M-SGPdotNET-SatelliteObservation-#ctor-SGPdotNET-Satellite,System-DateTime,System-DateTime,System-Double,System-Double,System-Double-'></a>
### #ctor(satellite,start,end,maxElevation,startAzimuth,endAzimuth) `constructor` [#](#M-SGPdotNET-SatelliteObservation-#ctor-SGPdotNET-Satellite,System-DateTime,System-DateTime,System-Double,System-Double,System-Double- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructor

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| satellite | [SGPdotNET.Satellite](#T-SGPdotNET-Satellite 'SGPdotNET.Satellite') | The satellite that is being observed |
| start | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The start time of the observation |
| end | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The end time of the observation |
| maxElevation | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The max elevation reached during observation |
| startAzimuth | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The azimuth at the start of the observation |
| endAzimuth | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The azimuth at the end of the observation |

<a name='P-SGPdotNET-SatelliteObservation-End'></a>
### End `property` [#](#P-SGPdotNET-SatelliteObservation-End 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The end time of the observation

<a name='P-SGPdotNET-SatelliteObservation-EndAzimuth'></a>
### EndAzimuth `property` [#](#P-SGPdotNET-SatelliteObservation-EndAzimuth 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The azimuth at the end of the observation

<a name='P-SGPdotNET-SatelliteObservation-MaxElevation'></a>
### MaxElevation `property` [#](#P-SGPdotNET-SatelliteObservation-MaxElevation 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The max elevation reached during observation

<a name='P-SGPdotNET-SatelliteObservation-Satellite'></a>
### Satellite `property` [#](#P-SGPdotNET-SatelliteObservation-Satellite 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The satellite that is being observed

<a name='P-SGPdotNET-SatelliteObservation-Start'></a>
### Start `property` [#](#P-SGPdotNET-SatelliteObservation-Start 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The start time of the observation

<a name='P-SGPdotNET-SatelliteObservation-StartAzimuth'></a>
### StartAzimuth `property` [#](#P-SGPdotNET-SatelliteObservation-StartAzimuth 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The azimuth at the start of the observation

<a name='T-SGPdotNET-Sgp4'></a>
## Sgp4 [#](#T-SGPdotNET-Sgp4 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

SGPdotNET

##### Summary

The Simplified General Perturbations (Model 4) propagater

<a name='M-SGPdotNET-Sgp4-#ctor-SGPdotNET-Tle-'></a>
### #ctor(tle) `constructor` [#](#M-SGPdotNET-Sgp4-#ctor-SGPdotNET-Tle- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructor

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tle | [SGPdotNET.Tle](#T-SGPdotNET-Tle 'SGPdotNET.Tle') | The two-line element set to propogate |

<a name='M-SGPdotNET-Sgp4-FindPosition-System-Double-'></a>
### FindPosition(tsince) `method` [#](#M-SGPdotNET-Sgp4-FindPosition-System-Double- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Predicts the ECI position of a satellite at a time relative to the satellite's epoch

##### Returns

The predicted position of the satellite at a time relative to the satellite's epoch

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tsince | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | Time since the satellite's epoch |

<a name='M-SGPdotNET-Sgp4-FindPosition-System-DateTime-'></a>
### FindPosition(date) `method` [#](#M-SGPdotNET-Sgp4-FindPosition-System-DateTime- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Predicts the ECI position of a satellite at a specific date and time

##### Returns

The predicted position of the satellite at a specific date and time

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| date | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | the date and time to predict |

<a name='T-SGPdotNET-SgpConstants'></a>
## SgpConstants [#](#T-SGPdotNET-SgpConstants 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

SGPdotNET

##### Summary

Stores various numerical constants used in propogation

<a name='F-SGPdotNET-SgpConstants-Ck2'></a>
### Ck2 `constants` [#](#F-SGPdotNET-SgpConstants-Ck2 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

CK2 propogation constant

<a name='F-SGPdotNET-SgpConstants-Ck4'></a>
### Ck4 `constants` [#](#F-SGPdotNET-SgpConstants-Ck4 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

CK4 propogation constant

<a name='F-SGPdotNET-SgpConstants-DistanceUnitsPerEarthRadii'></a>
### DistanceUnitsPerEarthRadii `constants` [#](#F-SGPdotNET-SgpConstants-DistanceUnitsPerEarthRadii 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Also called Ae

<a name='F-SGPdotNET-SgpConstants-EarthFlatteningConstant'></a>
### EarthFlatteningConstant `constants` [#](#F-SGPdotNET-SgpConstants-EarthFlatteningConstant 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Also called kF

<a name='F-SGPdotNET-SgpConstants-EarthGravitation'></a>
### EarthGravitation `constants` [#](#F-SGPdotNET-SgpConstants-EarthGravitation 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Also called mu

<a name='F-SGPdotNET-SgpConstants-EarthRadiusKm'></a>
### EarthRadiusKm `constants` [#](#F-SGPdotNET-SgpConstants-EarthRadiusKm 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Also called KmPer

<a name='F-SGPdotNET-SgpConstants-EarthRotationPerMinRad'></a>
### EarthRotationPerMinRad `constants` [#](#F-SGPdotNET-SgpConstants-EarthRotationPerMinRad 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Also called THDT or rptim

<a name='F-SGPdotNET-SgpConstants-EarthRotationPerSiderealDay'></a>
### EarthRotationPerSiderealDay `constants` [#](#F-SGPdotNET-SgpConstants-EarthRotationPerSiderealDay 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Also called OmegaE

<a name='F-SGPdotNET-SgpConstants-EpochJan100H1900'></a>
### EpochJan100H1900 `constants` [#](#F-SGPdotNET-SgpConstants-EpochJan100H1900 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Jan 1.0 1900 = Jan 1 1900 00h UTC

<a name='F-SGPdotNET-SgpConstants-EpochJan112H1900'></a>
### EpochJan112H1900 `constants` [#](#F-SGPdotNET-SgpConstants-EpochJan112H1900 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Jan 1.5 1900 = Jan 1 1900 12h UTC

<a name='F-SGPdotNET-SgpConstants-EpochJan112H2000'></a>
### EpochJan112H2000 `constants` [#](#F-SGPdotNET-SgpConstants-EpochJan112H2000 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Jan 1.5 2000 = Jan 1 2000 12h UTC

<a name='F-SGPdotNET-SgpConstants-HoursPerDay'></a>
### HoursPerDay `constants` [#](#F-SGPdotNET-SgpConstants-HoursPerDay 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The number of hours per day

<a name='F-SGPdotNET-SgpConstants-KmPerAu'></a>
### KmPerAu `constants` [#](#F-SGPdotNET-SgpConstants-KmPerAu 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Also called Au

<a name='F-SGPdotNET-SgpConstants-MinutesPerDay'></a>
### MinutesPerDay `constants` [#](#F-SGPdotNET-SgpConstants-MinutesPerDay 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The number of minutes per day

<a name='F-SGPdotNET-SgpConstants-Q0'></a>
### Q0 `constants` [#](#F-SGPdotNET-SgpConstants-Q0 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Q-zero propogation constant

<a name='F-SGPdotNET-SgpConstants-Qoms2T'></a>
### Qoms2T `constants` [#](#F-SGPdotNET-SgpConstants-Qoms2T 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

QOMS2T propogation constant

<a name='F-SGPdotNET-SgpConstants-ReciprocalOfMinutesPerTimeUnit'></a>
### ReciprocalOfMinutesPerTimeUnit `constants` [#](#F-SGPdotNET-SgpConstants-ReciprocalOfMinutesPerTimeUnit 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Also called XKE

<a name='F-SGPdotNET-SgpConstants-S'></a>
### S `constants` [#](#F-SGPdotNET-SgpConstants-S 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

S propogation constant

<a name='F-SGPdotNET-SgpConstants-S0'></a>
### S0 `constants` [#](#F-SGPdotNET-SgpConstants-S0 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

S-zero propogation constant

<a name='F-SGPdotNET-SgpConstants-SecondsPerDay'></a>
### SecondsPerDay `constants` [#](#F-SGPdotNET-SgpConstants-SecondsPerDay 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The number of seconds per day

<a name='F-SGPdotNET-SgpConstants-TwoPi'></a>
### TwoPi `constants` [#](#F-SGPdotNET-SgpConstants-TwoPi 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Twice the value of Pi

<a name='F-SGPdotNET-SgpConstants-TwoThirds'></a>
### TwoThirds `constants` [#](#F-SGPdotNET-SgpConstants-TwoThirds 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Two divided by three (2/3)

<a name='F-SGPdotNET-SgpConstants-ZonalHarmonicJ2'></a>
### ZonalHarmonicJ2 `constants` [#](#F-SGPdotNET-SgpConstants-ZonalHarmonicJ2 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Also called XJ2

<a name='F-SGPdotNET-SgpConstants-ZonalHarmonicJ3'></a>
### ZonalHarmonicJ3 `constants` [#](#F-SGPdotNET-SgpConstants-ZonalHarmonicJ3 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Also called XJ3

<a name='F-SGPdotNET-SgpConstants-ZonalHarmonicJ4'></a>
### ZonalHarmonicJ4 `constants` [#](#F-SGPdotNET-SgpConstants-ZonalHarmonicJ4 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Also called XJ4

<a name='T-SGPdotNET-TimeExtensions'></a>
## TimeExtensions [#](#T-SGPdotNET-TimeExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

SGPdotNET

##### Summary

Adds extension methods to the [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') class that are useful for astronomical calculations

<a name='M-SGPdotNET-TimeExtensions-ToGreenwichSiderealTime-System-DateTime-'></a>
### ToGreenwichSiderealTime(dt) `method` [#](#M-SGPdotNET-TimeExtensions-ToGreenwichSiderealTime-System-DateTime- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts a DateTime to Greenwich Sidereal Time

##### Returns

The Greenwich Sidereal Time representation the DateTime

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The time to convert |

<a name='M-SGPdotNET-TimeExtensions-ToJulian-System-DateTime-'></a>
### ToJulian(dt) `method` [#](#M-SGPdotNET-TimeExtensions-ToJulian-System-DateTime- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts a DateTime to a Julian date

##### Returns

The Julian representation the DateTime

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The time to convert |

<a name='M-SGPdotNET-TimeExtensions-ToLocalMeanSiderealTime-System-DateTime,System-Double-'></a>
### ToLocalMeanSiderealTime(dt,longitude) `method` [#](#M-SGPdotNET-TimeExtensions-ToLocalMeanSiderealTime-System-DateTime,System-Double- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Converts a DateTime to Local Mean Sidereal Time

##### Returns

The Local Mean Sidereal Time representation the DateTime

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The time to convert |
| longitude | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The longitude of observation |

<a name='T-SGPdotNET-Tle'></a>
## Tle [#](#T-SGPdotNET-Tle 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

SGPdotNET

##### Summary

Extracts OrbitalElements from a two-line or three-line element set

<a name='M-SGPdotNET-Tle-#ctor-System-String,System-String-'></a>
### #ctor(lineOne,lineTwo) `constructor` [#](#M-SGPdotNET-Tle-#ctor-System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Initialise TLE with two lines

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| lineOne | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The first line of the set |
| lineTwo | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The second line of the set |

<a name='M-SGPdotNET-Tle-#ctor-System-String,System-String,System-String-'></a>
### #ctor(name,lineOne,lineTwo) `constructor` [#](#M-SGPdotNET-Tle-#ctor-System-String,System-String,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Initialise 3LE with a name and two lines

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The 0th line (name) of the set |
| lineOne | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The first line of the set |
| lineTwo | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The second line of the set |

<a name='M-SGPdotNET-Tle-#ctor-SGPdotNET-Tle-'></a>
### #ctor(tle) `constructor` [#](#M-SGPdotNET-Tle-#ctor-SGPdotNET-Tle- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new Tle as a copy of the specified one

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tle | [SGPdotNET.Tle](#T-SGPdotNET-Tle 'SGPdotNET.Tle') | Object to copy from |

<a name='P-SGPdotNET-Tle-BStarDragTerm'></a>
### BStarDragTerm `property` [#](#P-SGPdotNET-Tle-BStarDragTerm 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The BSTAR drag term of the satellite

<a name='P-SGPdotNET-Tle-Eccentricity'></a>
### Eccentricity `property` [#](#P-SGPdotNET-Tle-Eccentricity 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The eccentricity of the satellite

<a name='P-SGPdotNET-Tle-Epoch'></a>
### Epoch `property` [#](#P-SGPdotNET-Tle-Epoch 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The epoch of the satellite

<a name='P-SGPdotNET-Tle-IntDesignator'></a>
### IntDesignator `property` [#](#P-SGPdotNET-Tle-IntDesignator 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The international designator of the satellite

<a name='P-SGPdotNET-Tle-Line1'></a>
### Line1 `property` [#](#P-SGPdotNET-Tle-Line1 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The first line of the TLE set

<a name='P-SGPdotNET-Tle-Line2'></a>
### Line2 `property` [#](#P-SGPdotNET-Tle-Line2 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The second line of the TLE set

<a name='P-SGPdotNET-Tle-MeanMotionDdtOver6'></a>
### MeanMotionDdtOver6 `property` [#](#P-SGPdotNET-Tle-MeanMotionDdtOver6 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The second time derivative of mean motion

<a name='P-SGPdotNET-Tle-MeanMotionDtOver2'></a>
### MeanMotionDtOver2 `property` [#](#P-SGPdotNET-Tle-MeanMotionDtOver2 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The first time derivative of mean motion

<a name='P-SGPdotNET-Tle-MeanMotionRevPerDay'></a>
### MeanMotionRevPerDay `property` [#](#P-SGPdotNET-Tle-MeanMotionRevPerDay 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The mean motion, in revolutions per day

<a name='P-SGPdotNET-Tle-Name'></a>
### Name `property` [#](#P-SGPdotNET-Tle-Name 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The name of the satellite

<a name='P-SGPdotNET-Tle-NoradNumber'></a>
### NoradNumber `property` [#](#P-SGPdotNET-Tle-NoradNumber 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The identification number assigned to the satellite by NORAD

<a name='P-SGPdotNET-Tle-OrbitNumber'></a>
### OrbitNumber `property` [#](#P-SGPdotNET-Tle-OrbitNumber 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The number of orbits at the epoch

<a name='M-SGPdotNET-Tle-GetArgumentPerigee-System-Boolean-'></a>
### GetArgumentPerigee(inDegrees) `method` [#](#M-SGPdotNET-Tle-GetArgumentPerigee-System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the argument of perigee

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inDegrees | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | True to return value in degrees |

<a name='M-SGPdotNET-Tle-GetInclination-System-Boolean-'></a>
### GetInclination(inDegrees) `method` [#](#M-SGPdotNET-Tle-GetInclination-System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the inclination

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inDegrees | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | True to return value in degrees |

<a name='M-SGPdotNET-Tle-GetMeanAnomaly-System-Boolean-'></a>
### GetMeanAnomaly(inDegrees) `method` [#](#M-SGPdotNET-Tle-GetMeanAnomaly-System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the mean anomaly

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inDegrees | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | True to return value in degrees |

<a name='M-SGPdotNET-Tle-GetRightAscendingNode-System-Boolean-'></a>
### GetRightAscendingNode(inDegrees) `method` [#](#M-SGPdotNET-Tle-GetRightAscendingNode-System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the right ascension of the ascending node

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| inDegrees | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | True to return value in degrees |

<a name='M-SGPdotNET-Tle-ToString'></a>
### ToString() `method` [#](#M-SGPdotNET-Tle-ToString 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='T-SGPdotNET-TleException'></a>
## TleException [#](#T-SGPdotNET-TleException 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

SGPdotNET

##### Summary

Exception thrown by the TLE parser when a TLE has invalid values

<a name='M-SGPdotNET-TleException-#ctor-System-String-'></a>
### #ctor(e) `constructor` [#](#M-SGPdotNET-TleException-#ctor-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Constructor

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Message for the exception |

<a name='T-SGPdotNET-TopocentricCoordinate'></a>
## TopocentricCoordinate [#](#T-SGPdotNET-TopocentricCoordinate 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

SGPdotNET

##### Summary

Stores a topocentric location (azimuth, elevation, range and range rate).

<a name='M-SGPdotNET-TopocentricCoordinate-#ctor'></a>
### #ctor() `constructor` [#](#M-SGPdotNET-TopocentricCoordinate-#ctor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new topocentirc coordinate at the origin

##### Parameters

This constructor has no parameters.

<a name='M-SGPdotNET-TopocentricCoordinate-#ctor-System-Double,System-Double,System-Double,System-Double-'></a>
### #ctor(azimuth,elevation,range,rangeRate) `constructor` [#](#M-SGPdotNET-TopocentricCoordinate-#ctor-System-Double,System-Double,System-Double,System-Double- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new topocentirc coordinate with the specified values

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| azimuth | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | Azimuth in radians |
| elevation | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | Elevation in radians |
| range | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | Range in kilometers |
| rangeRate | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | Range rate in kilometers/second |

<a name='M-SGPdotNET-TopocentricCoordinate-#ctor-SGPdotNET-TopocentricCoordinate-'></a>
### #ctor(topo) `constructor` [#](#M-SGPdotNET-TopocentricCoordinate-#ctor-SGPdotNET-TopocentricCoordinate- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new topocentirc coordinate as a copy of the specified one

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| topo | [SGPdotNET.TopocentricCoordinate](#T-SGPdotNET-TopocentricCoordinate 'SGPdotNET.TopocentricCoordinate') | Object to copy from |

<a name='P-SGPdotNET-TopocentricCoordinate-Azimuth'></a>
### Azimuth `property` [#](#P-SGPdotNET-TopocentricCoordinate-Azimuth 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Azimuth in radians

<a name='P-SGPdotNET-TopocentricCoordinate-Elevation'></a>
### Elevation `property` [#](#P-SGPdotNET-TopocentricCoordinate-Elevation 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Elevation in radians

<a name='P-SGPdotNET-TopocentricCoordinate-Range'></a>
### Range `property` [#](#P-SGPdotNET-TopocentricCoordinate-Range 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Range in kilometers

<a name='P-SGPdotNET-TopocentricCoordinate-RangeRate'></a>
### RangeRate `property` [#](#P-SGPdotNET-TopocentricCoordinate-RangeRate 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Range rate in kilometers/second

<a name='M-SGPdotNET-TopocentricCoordinate-Equals-System-Object-'></a>
### Equals() `method` [#](#M-SGPdotNET-TopocentricCoordinate-Equals-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-SGPdotNET-TopocentricCoordinate-Equals-SGPdotNET-TopocentricCoordinate-'></a>
### Equals(other) `method` [#](#M-SGPdotNET-TopocentricCoordinate-Equals-SGPdotNET-TopocentricCoordinate- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Checks equality between this object and another

##### Returns

True if the two objects are equal

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| other | [SGPdotNET.TopocentricCoordinate](#T-SGPdotNET-TopocentricCoordinate 'SGPdotNET.TopocentricCoordinate') | The other object of comparison |

<a name='M-SGPdotNET-TopocentricCoordinate-GetHashCode'></a>
### GetHashCode() `method` [#](#M-SGPdotNET-TopocentricCoordinate-GetHashCode 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-SGPdotNET-TopocentricCoordinate-ToString'></a>
### ToString() `method` [#](#M-SGPdotNET-TopocentricCoordinate-ToString 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='T-SGPdotNET-Vector3'></a>
## Vector3 [#](#T-SGPdotNET-Vector3 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

SGPdotNET

##### Summary

Generic 3-dimensional vector

<a name='M-SGPdotNET-Vector3-#ctor'></a>
### #ctor() `constructor` [#](#M-SGPdotNET-Vector3-#ctor 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new Vector3 at the origin

##### Parameters

This constructor has no parameters.

<a name='M-SGPdotNET-Vector3-#ctor-System-Double,System-Double,System-Double-'></a>
### #ctor(x,y,z) `constructor` [#](#M-SGPdotNET-Vector3-#ctor-System-Double,System-Double,System-Double- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new Vector3 at the specified position

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| x | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The X component of the new vector |
| y | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The Y component of the new vector |
| z | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The Z component of the new vector |

<a name='M-SGPdotNET-Vector3-#ctor-SGPdotNET-Vector3-'></a>
### #ctor(v) `constructor` [#](#M-SGPdotNET-Vector3-#ctor-SGPdotNET-Vector3- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Create a new Vector3 as a copy of the specified one

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| v | [SGPdotNET.Vector3](#T-SGPdotNET-Vector3 'SGPdotNET.Vector3') | Object to copy from |

<a name='P-SGPdotNET-Vector3-Length'></a>
### Length `property` [#](#P-SGPdotNET-Vector3-Length 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The length of this vector

<a name='P-SGPdotNET-Vector3-X'></a>
### X `property` [#](#P-SGPdotNET-Vector3-X 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The X component of this vector

<a name='P-SGPdotNET-Vector3-Y'></a>
### Y `property` [#](#P-SGPdotNET-Vector3-Y 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The Y component of this vector

<a name='P-SGPdotNET-Vector3-Z'></a>
### Z `property` [#](#P-SGPdotNET-Vector3-Z 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The Z component of this vector

<a name='M-SGPdotNET-Vector3-Dot-SGPdotNET-Vector3-'></a>
### Dot(vec) `method` [#](#M-SGPdotNET-Vector3-Dot-SGPdotNET-Vector3- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Calculates the dot product of this vector and another

##### Returns

The double representing the dot product of the two vectors

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| vec | [SGPdotNET.Vector3](#T-SGPdotNET-Vector3 'SGPdotNET.Vector3') | The vector to calculate the dot with |

<a name='M-SGPdotNET-Vector3-Equals-System-Object-'></a>
### Equals() `method` [#](#M-SGPdotNET-Vector3-Equals-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-SGPdotNET-Vector3-GetHashCode'></a>
### GetHashCode() `method` [#](#M-SGPdotNET-Vector3-GetHashCode 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-SGPdotNET-Vector3-op_Addition-SGPdotNET-Vector3,SGPdotNET-Vector3-'></a>
### op_Addition(v,v2) `method` [#](#M-SGPdotNET-Vector3-op_Addition-SGPdotNET-Vector3,SGPdotNET-Vector3- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Adds one vector to another

##### Returns

The first vector plus the second

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| v | [SGPdotNET.Vector3](#T-SGPdotNET-Vector3 'SGPdotNET.Vector3') | The left-hand vector |
| v2 | [SGPdotNET.Vector3](#T-SGPdotNET-Vector3 'SGPdotNET.Vector3') | The right-hand vector |

<a name='M-SGPdotNET-Vector3-op_Division-SGPdotNET-Vector3,SGPdotNET-Vector3-'></a>
### op_Division(v,v2) `method` [#](#M-SGPdotNET-Vector3-op_Division-SGPdotNET-Vector3,SGPdotNET-Vector3- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Scales one vector by another

##### Returns

The first vector divided by the second

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| v | [SGPdotNET.Vector3](#T-SGPdotNET-Vector3 'SGPdotNET.Vector3') | The left-hand vector |
| v2 | [SGPdotNET.Vector3](#T-SGPdotNET-Vector3 'SGPdotNET.Vector3') | The right-hand vector |

<a name='M-SGPdotNET-Vector3-op_Division-SGPdotNET-Vector3,System-Double-'></a>
### op_Division(v,v2) `method` [#](#M-SGPdotNET-Vector3-op_Division-SGPdotNET-Vector3,System-Double- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Scales one vector by a scalar

##### Returns

The first vector divided by the scalar

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| v | [SGPdotNET.Vector3](#T-SGPdotNET-Vector3 'SGPdotNET.Vector3') | The left-hand vector |
| v2 | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The right-hand scalar |

<a name='M-SGPdotNET-Vector3-op_Multiply-SGPdotNET-Vector3,SGPdotNET-Vector3-'></a>
### op_Multiply(v,v2) `method` [#](#M-SGPdotNET-Vector3-op_Multiply-SGPdotNET-Vector3,SGPdotNET-Vector3- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Scales one vector by another

##### Returns

The first vector multiplied by the second

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| v | [SGPdotNET.Vector3](#T-SGPdotNET-Vector3 'SGPdotNET.Vector3') | The left-hand vector |
| v2 | [SGPdotNET.Vector3](#T-SGPdotNET-Vector3 'SGPdotNET.Vector3') | The right-hand vector |

<a name='M-SGPdotNET-Vector3-op_Multiply-SGPdotNET-Vector3,System-Double-'></a>
### op_Multiply(v,v2) `method` [#](#M-SGPdotNET-Vector3-op_Multiply-SGPdotNET-Vector3,System-Double- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Scales one vector by a scalar

##### Returns

The first vector multiplied by the scalar

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| v | [SGPdotNET.Vector3](#T-SGPdotNET-Vector3 'SGPdotNET.Vector3') | The left-hand vector |
| v2 | [System.Double](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Double 'System.Double') | The right-hand scalar |

<a name='M-SGPdotNET-Vector3-op_Subtraction-SGPdotNET-Vector3,SGPdotNET-Vector3-'></a>
### op_Subtraction(v,v2) `method` [#](#M-SGPdotNET-Vector3-op_Subtraction-SGPdotNET-Vector3,SGPdotNET-Vector3- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Subtracts one vector from another

##### Returns

The first vector minus the second

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| v | [SGPdotNET.Vector3](#T-SGPdotNET-Vector3 'SGPdotNET.Vector3') | The left-hand vector |
| v2 | [SGPdotNET.Vector3](#T-SGPdotNET-Vector3 'SGPdotNET.Vector3') | The right-hand vector |

<a name='M-SGPdotNET-Vector3-ToString'></a>
### ToString() `method` [#](#M-SGPdotNET-Vector3-ToString 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.
