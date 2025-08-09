# ONVIF Integration Architecture for Wyze Bridge

## Overview
This document outlines the architecture for adding ONVIF server functionality to the Wyze Bridge, allowing Wyze cameras to be exposed as ONVIF-compliant IP cameras.

## System Architecture

```mermaid
graph TB
    subgraph Wyze Cloud
        WC[Wyze Cloud Services]
    end
    
    subgraph Docker Container
        WB[Wyze Bridge Core]
        MTX[MediaMTX Server]
        ONVIF[ONVIF Server]
        WUI[Web UI]
        
        WB --> MTX
        WB --> ONVIF
        ONVIF --> MTX
        WUI --> WB
        WUI --> ONVIF
    end
    
    subgraph Camera Sources
        WCam1[Wyze Cam V3]
        WCam2[Wyze Pan Cam]
        WCam3[Other Wyze Cams]
    end
    
    subgraph Client Applications
        VLC[VLC Player]
        BI[Blue Iris]
        SYN[Synology]
        ODM[ONVIF Device Manager]
    end
    
    WC --> WB
    WCam1 --> WB
    WCam2 --> WB
    WCam3 --> WB
    
    MTX --> |RTSP| VLC
    MTX --> |HLS| WUI
    ONVIF --> |ONVIF Protocol| BI
    ONVIF --> |ONVIF Protocol| SYN
    ONVIF --> |ONVIF Protocol| ODM
```

## Key Components

### 1. ONVIF Server Module (`app/wyzebridge/onvif_server.py`)
- Implements ONVIF SOAP services
- Handles WS-Discovery for camera detection
- Manages ONVIF service endpoints

### 2. ONVIF Services Implementation

#### Device Management Service
- GetDeviceInformation: Returns camera model, firmware, serial
- GetCapabilities: Advertises supported ONVIF services
- GetSystemDateAndTime: Synchronization
- GetNetworkInterfaces: Network configuration

#### Media Service  
- GetProfiles: Media profiles for each camera
- GetStreamUri: Returns RTSP URLs from MediaMTX
- GetVideoSources: Camera video capabilities
- GetVideoEncoderConfigurations: Encoding settings

#### PTZ Service (for Pan cameras)
- GetNodes: PTZ capabilities
- AbsoluteMove: Direct position control
- RelativeMove: Incremental movements
- ContinuousMove: Smooth panning
- Stop: Stop movement
- GetPresets: Cruise points mapping
- GotoPreset: Move to saved positions

#### Events Service
- Subscribe: Client event subscriptions
- PullMessages: Motion detection events
- Unsubscribe: Remove subscriptions

### 3. Integration Points

#### With MediaMTX
- ONVIF server provides RTSP URLs from MediaMTX
- Reuses existing stream paths
- No additional transcoding needed

#### With Wyze Bridge Core
- Shares camera metadata and status
- Uses existing PTZ control implementation
- Leverages current authentication system

#### With Web UI
- Display ONVIF connection status
- Show discovered clients
- ONVIF configuration panel

## Network Configuration

### Required Ports
- **Port 80/8080**: ONVIF HTTP services
- **Port 3702**: WS-Discovery (UDP)
- **Port 8554**: RTSP streaming (existing)
- **Port 5000**: Web UI (existing)

### Docker Compose Updates
```yaml
services:
  wyze-bridge:
    ports:
      - "8554:8554"   # RTSP
      - "8888:8888"   # WebRTC  
      - "5000:5000"   # Web UI
      - "8080:8080"   # ONVIF HTTP
      - "3702:3702/udp" # WS-Discovery
    environment:
      - ONVIF_ENABLE=true
      - ONVIF_PORT=8080
      - ONVIF_DISCOVERY=true
```

## Implementation Approach

### Phase 1: Core ONVIF Server
1. Set up ONVIF server framework
2. Implement basic Device Management Service
3. Add WS-Discovery for camera detection

### Phase 2: Streaming Integration
1. Implement Media Service
2. Map RTSP streams to ONVIF profiles
3. Configure video source capabilities

### Phase 3: PTZ Control
1. Map Wyze PTZ commands to ONVIF PTZ service
2. Implement preset management
3. Add continuous movement support

### Phase 4: Events & Polish
1. Add motion detection events
2. Implement authentication
3. Update Web UI integration
4. Comprehensive testing

## Camera Model Mapping

| Wyze Model | ONVIF Profile | PTZ Support | Events |
|------------|---------------|-------------|--------|
| WYZEC1 | Profile S | No | Motion |
| WYZEC1-JZ | Profile S | No | Motion |
| WYZE_CAKP2JFUS | Profile S | No | Motion |
| WYZECP1_JEF | Profile S + PTZ | Yes | Motion |
| HL_PAN2 | Profile S + PTZ | Yes | Motion |
| HL_PAN3 | Profile S + PTZ | Yes | Motion |
| HL_PANP | Profile S + PTZ | Yes | Motion |

## Authentication Strategy

The ONVIF authentication will integrate with the existing auth system:
- Use WS-UsernameToken for ONVIF
- Map to existing WB_AUTH credentials
- Support digest authentication
- Optional per-camera auth tokens

## Benefits

1. **Universal Compatibility**: Works with any ONVIF-compliant NVR/VMS
2. **Native Integration**: No additional bridges or converters needed
3. **Full Feature Support**: Streaming, PTZ, events all supported
4. **Easy Discovery**: Automatic camera detection via WS-Discovery
5. **Standards Compliant**: Follows ONVIF Profile S specifications

## Testing Strategy

### Compatibility Testing
- ONVIF Device Manager (Windows)
- VLC Media Player
- Blue Iris
- Synology Surveillance Station
- Milestone XProtect
- iSpy

### Feature Testing
- Stream playback verification
- PTZ control accuracy
- Event notification delivery
- Discovery mechanism
- Authentication flows