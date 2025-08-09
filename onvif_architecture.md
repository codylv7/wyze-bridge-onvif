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
