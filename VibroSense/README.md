# VibroSense - Decentralized Seismic Activity Monitoring Network

## Overview

VibroSense is a blockchain-based seismic monitoring platform that creates a decentralized network for detecting and tracking ground motion, tremors, and seismic events. By connecting independent seismometers and vibration sensors across geographic regions, VibroSense provides transparent, verifiable earthquake and ground motion data that supports early warning systems, geological research, and public safety initiatives.

## Features

- **Distributed Seismic Grid**: Multiple independent seismometers detect ground motion
- **Regional Tracking**: Monitor seismic activity across different geographic zones
- **Commitment-Based Trust**: Seismometers stake STX tokens for data reliability
- **Surge Detection**: Automatic flagging of abnormal amplitude changes
- **Correlated Analysis**: Multi-sensor data correlation for accurate seismic assessment
- **Real-Time Verification**: Ensures data currency and rejects aged records

## Key Concepts

### Seismometers
Independent ground motion sensors that detect and submit seismic activity data. Each seismometer must:
- Commit a minimum of 1 STX to participate
- Maintain recording status for data submission
- Report amplitudes within acceptable surge ranges
- Build fidelity scores through consistent detection

### Geographic Regions
Areas or zones where seismic activity is monitored (e.g., fault lines, urban centers, volcanic areas). Coordinators manage which regions are actively tracked.

### Seismic Data
Ground motion measurements including:
- Amplitude values (acceleration, velocity, or displacement)
- Sensitivity/precision specifications
- Detection timestamps and frequency
- Validity indices from multiple seismometers

## Contract Functions

### Public Functions

#### `register-seismometer()`
Join VibroSense as a seismic monitoring device.

**Requirements:**
- Minimum 1 STX balance for commitment
- Must not be already registered
- Grid must be operational

#### `deregister-seismometer()`
Exit the network and withdraw your commitment.

**Requirements:**
- Must be a registered recording seismometer
- Grid must be operational

#### `submit-detection(region, amplitude, sensitivity)`
Submit a seismic detection for a specific region.

**Parameters:**
- `region`: Region identifier string (max 32 characters)
- `amplitude`: The ground motion amplitude value
- `sensitivity`: Number of decimal places for precision

**Requirements:**
- Must be an active registered seismometer
- Region must be valid and tracked
- Amplitude must be within acceptable range
- Cannot surge more than 20% from previous detection

### Read-Only Functions

#### `get-seismometer-info(seismometer)`
Retrieve information about a specific seismometer.

#### `get-seismic-detection(region)`
Get the latest seismic detection for a region.

#### `get-correlated-patterns(region)`
Get comprehensive analytics including median, average, min, and max amplitudes.

#### `get-latest-correlation(region)`
Get the most recent correlation with age verification.

**Returns:**
- Amplitude value and sensitivity
- Timestamp
- Validity index
- Or error if data is aged/unavailable

#### `is-grid-operational()`
Check if VibroSense is currently operational.

#### `get-total-seismometers()`
Get the count of registered seismometers in the network.

#### `is-valid-seismometer(seismometer)`
Verify if a seismometer is recording and properly committed.

### Administrative Functions

#### `add-tracked-region(region)`
Add a new region to the tracking list (Coordinator only).

#### `remove-tracked-region(region)`
Remove a region from tracking (Coordinator only).

## Error Codes

- `ERR-ACCESS-RESTRICTED (u700)`: Unauthorized access
- `ERR-SEISMOMETER-PRESENT (u701)`: Seismometer already registered
- `ERR-SEISMOMETER-ABSENT (u702)`: Seismometer not found or inactive
- `ERR-AMPLITUDE-INVALID (u703)`: Invalid amplitude value
- `ERR-RECORD-AGED (u704)`: Data is stale (>24 hours)
- `ERR-COMMITMENT-LOW (u705)`: Insufficient commitment amount
- `ERR-SEISMOMETER-PAUSED (u706)`: Seismometer is not recording
- `ERR-SURGE-ABNORMAL (u707)`: Amplitude surge exceeds 20%
- `ERR-REGION-UNRECOGNIZED (u708)`: Invalid region identifier
- `ERR-SENSITIVITY-INVALID (u709)`: Invalid sensitivity specification

## Usage Examples

### Registering a Seismometer

```clarity
(contract-call? .vibrosense register-seismometer)
```

### Submitting Seismic Data

```clarity
;; Submit ground acceleration of 0.15g for San Andreas region
(contract-call? .vibrosense submit-detection "SAN-ANDREAS-01" u1500 u4)
```

### Checking Seismic Activity

```clarity
;; Get latest correlation for a region
(contract-call? .vibrosense get-latest-correlation "SAN-ANDREAS-01")
```

### Viewing Seismometer Performance

```clarity
;; Check seismometer information
(contract-call? .vibrosense get-seismometer-info 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM)
```

## Security & Quality Features

1. **Economic Security**: Commitment staking ensures serious participation
2. **Surge Detection**: Identifies suspicious amplitude jumps
3. **Data Freshness**: Validates detections are current (<24 hours)
4. **Access Control**: Administrative region management
5. **Comprehensive Validation**: All inputs thoroughly validated

## Data Quality Standards

VibroSense maintains quality through:
- Maximum record age of ~24 hours (144 blocks)
- 20% maximum surge threshold between detections
- Fidelity scoring for each seismometer
- Multi-seismometer correlation for accuracy
- Continuous detection tracking

## Seismic Monitoring Applications

VibroSense supports various seismic and safety applications:
- **Earthquake Early Warning**: Rapid detection and alert distribution
- **Structural Health Monitoring**: Track building responses to ground motion
- **Volcanic Activity Monitoring**: Detect tremors associated with eruptions
- **Mining Safety**: Monitor induced seismicity from extraction activities
- **Dam Safety**: Track ground motion near critical infrastructure
- **Nuclear Facility Monitoring**: Ensure seismic safety of nuclear plants
- **Geothermal Operations**: Monitor seismic activity from energy extraction

## Integration Opportunities

The contract can integrate with:
- Professional seismometers and accelerometers
- MEMS-based vibration sensors
- Smartphone accelerometer apps
- Raspberry Shake devices
- Emergency alert systems
- Geological survey databases

## Measurement Standards

VibroSense supports various seismic metrics:
- **Peak Ground Acceleration (PGA)** - Maximum acceleration in g
- **Peak Ground Velocity (PGV)** - Maximum velocity in cm/s
- **Peak Ground Displacement (PGD)** - Maximum displacement in cm
- **Modified Mercalli Intensity (MMI)** - Qualitative shaking intensity
- **Moment Magnitude (Mw)** - Seismic energy release

## Real-World Applications

### Earthquake Early Warning Systems
Provide seconds to minutes of warning before strong shaking arrives, enabling automated protective actions.

### Infrastructure Protection
Monitor critical structures (bridges, dams, buildings) for seismic stress and potential damage.

### Scientific Research
Support seismological studies of fault mechanics, earthquake prediction, and crustal dynamics.

### Public Safety
Inform emergency response and evacuation decisions based on real-time ground motion data.

## Technical Specifications

- **Blockchain**: Stacks (Bitcoin layer)
- **Language**: Clarity smart contract
- **Commitment**: 1 STX minimum
- **Data Validity**: 24-hour window
- **Precision**: Up to 18 decimal places
- **Surge Tolerance**: 20% maximum

## Compatible Hardware

VibroSense can interface with:
- Professional broadband seismometers
- Strong motion accelerometers
- Raspberry Shake personal seismographs
- MEMS accelerometer arrays
- Smartphone sensor networks
- Distributed acoustic sensing (DAS) systems

## Data Processing

### Detection Correlation
Multiple seismometer readings are correlated to:
- Distinguish real seismic events from noise
- Locate earthquake epicenters
- Calculate magnitude estimates
- Assess regional shaking intensity

### Quality Control
Automated checks ensure:
- Instrument calibration
- Timing accuracy
- Signal-to-noise ratios
- Cross-sensor consistency

## Future Enhancements

Planned improvements include:
- Automatic earthquake location and magnitude calculation
- P-wave and S-wave arrival time picking
- Integration with tsunami warning systems
- Machine learning for event classification
- Historical seismicity databases
- 3D visualization of seismic networks
- Mobile app for citizen seismology
- Integration with building control systems

## Scientific Use Cases

### Earthquake Research
- Fault slip mechanisms
- Aftershock sequence analysis
- Ground motion prediction equations
- Seismic hazard assessment

### Induced Seismicity Studies
- Hydraulic fracturing monitoring
- Geothermal energy impacts
- Wastewater injection effects
- Mining-induced tremors

### Volcano Monitoring
- Magma movement detection
- Eruption precursor identification
- Harmonic tremor analysis

## Emergency Response Integration

VibroSense can support:
- ShakeAlert earthquake early warning
- USGS National Earthquake Information Center
- FEMA emergency response coordination
- Local emergency management agencies
- Critical infrastructure operators

## Governance & Standards

VibroSense aligns with:
- USGS earthquake monitoring protocols
- Advanced National Seismic System (ANSS) standards
- International Association of Seismology standards
- Building code seismic design requirements
- Emergency alert system protocols

## Community Networks

VibroSense fosters collaboration between:
- Professional seismologists
- Citizen science networks
- Emergency managers
- Structural engineers
- Government agencies
- Research institutions

## Privacy & Data Sharing

While seismic data is public for safety:
- Seismometer locations can be generalized
- Individual device IDs are pseudonymous
- Critical infrastructure locations protected
- Personal information not required
