# Design Document: UrbanGuard-AI

## Overview

UrbanGuard-AI is designed as a distributed, edge-cloud hybrid system for real-time vehicle detection, tracking, and traffic violation monitoring. The architecture prioritizes low-latency processing at the edge while leveraging cloud infrastructure for data aggregation, long-term storage, and cross-camera correlation.

### Design Principles

1. **Edge-First Processing**: Critical operations (detection, tracking, ANPR) execute on edge devices to minimize latency and reduce bandwidth requirements
2. **Graceful Degradation**: System continues operating with reduced functionality during network outages
3. **Human-in-the-Loop**: All enforcement actions require human validation to prevent false positives
4. **Privacy-by-Design**: Automatic anonymization of non-suspect individuals
5. **Audit-First**: All actions logged immutably for accountability and legal compliance
6. **Modular Architecture**: Components can be updated independently without system-wide disruption

### Technology Stack Summary

- **Edge Computing**: NVIDIA Jetson Xavier NX with TensorRT-optimized models
- **Vehicle Detection**: YOLOv8 for real-time object detection
- **Tracking**: DeepSORT for multi-object tracking across frames
- **ANPR**: Two-stage pipeline (YOLOv8-nano for plate detection + TrOCR for OCR)
- **Backend**: FastAPI (Python) for edge services, Node.js for cloud APIs
- **Database**: PostgreSQL (structured data), MongoDB (metadata), MinIO (video storage)
- **Message Queue**: Apache Kafka for event streaming
- **Orchestration**: Kubernetes for cloud services
- **Monitoring**: Prometheus + Grafana

## Architecture

### System Topology

The system operates across three tiers:


```
┌─────────────────────────────────────────────────────────────────┐
│                         Cloud Tier                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   API        │  │  Analytics   │  │   Storage    │          │
│  │   Gateway    │  │   Engine     │  │   (MinIO)    │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│         │                  │                  │                  │
│  ┌──────────────────────────────────────────────────┐          │
│  │         Kafka Event Stream                        │          │
│  └──────────────────────────────────────────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                    ┌─────────┴─────────┐
                    │   Internet/VPN    │
                    └─────────┬─────────┘
                              │
┌─────────────────────────────────────────────────────────────────┐
│                      Fog/Regional Tier                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  Regional    │  │  Cross-Cam   │  │   Local      │          │
│  │  Aggregator  │  │  Matcher     │  │   Cache      │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│                                                                   │
│  Serves 50-100 cameras per region                               │
└─────────────────────────────────────────────────────────────────┘
                              │
                    ┌─────────┴─────────┐
                    │   Local Network   │
                    └─────────┬─────────┘
                              │
┌─────────────────────────────────────────────────────────────────┐
│                        Edge Tier                                 │
│  ┌────────────────────────────────────────────────────┐         │
│  │           Edge Device (Jetson Xavier NX)           │         │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐        │         │
│  │  │  YOLO    │→ │ DeepSORT │→ │   ANPR   │        │         │
│  │  │ Detector │  │ Tracker  │  │  Engine  │        │         │
│  │  └──────────┘  └──────────┘  └──────────┘        │         │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐        │         │
│  │  │Violation │  │ Evidence │  │  Local   │        │         │
│  │  │ Detector │  │ Recorder │  │  Buffer  │        │         │
│  │  └──────────┘  └──────────┘  └──────────┘        │         │
│  └────────────────────────────────────────────────────┘         │
│                         │                                        │
│                    ┌────┴────┐                                  │
│                    │ Camera  │                                  │
│                    └─────────┘                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Edge Tier

**Responsibilities:**
- Real-time video stream processing (15-30 fps)
- Vehicle detection using YOLOv8
- Multi-object tracking using DeepSORT
- License plate recognition (ANPR)
- Traffic violation detection
- Evidence snippet recording
- Local buffering during network outages
- Privacy filtering (face/plate blurring for non-suspects)

**Hardware:** NVIDIA Jetson Xavier NX per camera node

**Software Stack:**
- Operating System: Ubuntu 20.04 LTS (Jetson Linux)
- Inference Engine: TensorRT for GPU-accelerated inference
- Video Processing: OpenCV, GStreamer
- Local Storage: 256GB NVMe SSD
- Communication: MQTT for lightweight messaging, REST for sync

### Fog/Regional Tier

**Responsibilities:**
- Aggregate data from 50-100 cameras in a geographic region
- Cross-camera vehicle matching and tracking
- Regional alert distribution
- Load balancing for cloud communication
- Caching frequently accessed data
- Failover coordination

**Hardware:** Mid-tier server (16-32 CPU cores, 64GB RAM, 2TB SSD)

**Software Stack:**
- Containerized services (Docker)
- Redis for caching
- PostgreSQL for regional metadata
- Message broker for edge-cloud communication

### Cloud Tier

**Responsibilities:**
- Long-term data storage and archival
- City-wide analytics and reporting
- Cross-regional vehicle tracking
- Integration with external systems (Vahan, police databases)
- User authentication and authorization
- Dashboard and reporting interfaces
- Model training and updates
- Audit log storage

**Infrastructure:**
- Kubernetes cluster for service orchestration
- PostgreSQL (managed) for structured data
- MongoDB for flexible metadata storage
- MinIO/S3 for object storage (video snippets)
- Apache Kafka for event streaming
- Elasticsearch for log aggregation and search

## Components and Interfaces

### 1. Video Ingestion Module

**Purpose:** Capture and preprocess video streams from traffic cameras

**Interfaces:**
```python
class VideoIngestionModule:
    def connect_camera(camera_id: str, rtsp_url: str) -> CameraConnection
    def get_frame(camera_id: str) -> Frame
    def get_frame_batch(camera_id: str, batch_size: int) -> List[Frame]
    def disconnect_camera(camera_id: str) -> bool
```

**Data Structures:**
```python
@dataclass
class Frame:
    camera_id: str
    timestamp: datetime
    frame_number: int
    image: np.ndarray  # H x W x 3 (RGB)
    metadata: Dict[str, Any]
```

**Processing Pipeline:**
1. Connect to camera via RTSP/ONVIF
2. Decode H.264/H.265 stream
3. Resize to 640x640 for YOLO input
4. Apply preprocessing (normalization, color correction)
5. Queue frames for detection pipeline


### 2. Vehicle Detection Module

**Purpose:** Detect vehicles in video frames using YOLOv8

**Interfaces:**
```python
class VehicleDetectionModule:
    def detect_vehicles(frame: Frame) -> List[Detection]
    def detect_batch(frames: List[Frame]) -> List[List[Detection]]
    def get_model_info() -> ModelInfo
    def update_model(model_path: str) -> bool
```

**Data Structures:**
```python
@dataclass
class Detection:
    detection_id: str
    camera_id: str
    timestamp: datetime
    bounding_box: BoundingBox
    vehicle_class: VehicleClass  # car, truck, bus, motorcycle, auto, bicycle
    confidence: float  # 0.0 to 1.0
    attributes: VehicleAttributes

@dataclass
class BoundingBox:
    x1: int  # top-left x
    y1: int  # top-left y
    x2: int  # bottom-right x
    y2: int  # bottom-right y
    
@dataclass
class VehicleAttributes:
    color: Optional[str]
    vehicle_type: str
    make_model: Optional[str]
```

**Model Specifications:**
- Architecture: YOLOv8m (medium variant for balance of speed/accuracy)
- Input: 640x640 RGB images
- Output: Bounding boxes, class labels, confidence scores
- Classes: 6 vehicle types (car, truck, bus, motorcycle, auto-rickshaw, bicycle)
- Inference Time: <50ms on Jetson Xavier NX
- Accuracy Target: >90% mAP@0.5

**Implementation Details:**
- Model optimized with TensorRT for 3-4x speedup
- Batch processing for efficiency (batch size 4-8)
- Non-maximum suppression (NMS) with IoU threshold 0.45
- Confidence threshold 0.5 for initial detection, 0.7 for enforcement actions

### 3. Vehicle Tracking Module

**Purpose:** Track detected vehicles across consecutive frames and assign persistent IDs

**Interfaces:**
```python
class VehicleTrackingModule:
    def update_tracks(detections: List[Detection]) -> List[Track]
    def get_track(track_id: str) -> Optional[Track]
    def get_active_tracks() -> List[Track]
    def remove_stale_tracks(max_age_seconds: int) -> int
```

**Data Structures:**
```python
@dataclass
class Track:
    track_id: str
    camera_id: str
    detections: List[Detection]
    first_seen: datetime
    last_seen: datetime
    state: TrackState  # active, lost, completed
    trajectory: List[Point]
    velocity: Optional[Vector2D]
    
@dataclass
class Point:
    x: float
    y: float
    timestamp: datetime
```

**Algorithm: DeepSORT**

DeepSORT combines motion prediction with appearance features:

1. **Motion Prediction (Kalman Filter):**
   - Predict vehicle position in next frame based on velocity
   - State vector: [x, y, aspect_ratio, height, vx, vy, va, vh]
   - Measurement vector: [x, y, aspect_ratio, height]

2. **Appearance Features:**
   - Extract 128-dimensional feature vector from vehicle crop
   - Use lightweight CNN (MobileNetV2) for feature extraction
   - Compare features using cosine similarity

3. **Association:**
   - Compute cost matrix combining:
     - Mahalanobis distance (motion)
     - Cosine distance (appearance)
   - Hungarian algorithm for optimal assignment
   - Unmatched detections → new tracks
   - Unmatched tracks → mark as lost

4. **Track Management:**
   - New tracks require 3 consecutive detections for confirmation
   - Lost tracks deleted after 30 frames (~2 seconds at 15fps)
   - Track ID persists across temporary occlusions

**Performance Considerations:**
- Feature extraction: <20ms per vehicle
- Association: <10ms for 50 vehicles
- Total tracking overhead: <100ms per frame

### 4. ANPR Module

**Purpose:** Detect and recognize license plates from vehicle images

**Interfaces:**
```python
class ANPRModule:
    def recognize_plate(vehicle_image: np.ndarray) -> PlateRecognition
    def recognize_batch(vehicle_images: List[np.ndarray]) -> List[PlateRecognition]
    def validate_plate_format(plate_text: str) -> bool
```

**Data Structures:**
```python
@dataclass
class PlateRecognition:
    plate_text: str
    confidence: float
    state_code: Optional[str]  # e.g., "KA" for Karnataka
    plate_type: PlateType  # private, commercial, government
    bounding_box: BoundingBox
    character_confidences: List[float]
```

**Two-Stage Pipeline:**

**Stage 1: Plate Detection**
- Model: YOLOv8-nano fine-tuned for Indian license plates
- Input: Vehicle crop from main detection
- Output: Plate bounding box
- Inference time: <15ms

**Stage 2: Character Recognition**
- Model: TrOCR (Transformer-based OCR) or custom CNN-RNN-CTC
- Input: Cropped and preprocessed plate image
- Preprocessing:
  - Grayscale conversion
  - Adaptive histogram equalization (CLAHE)
  - Perspective correction if needed
  - Resize to 128x32
- Output: Character sequence with confidence scores
- Inference time: <50ms

**Indian Plate Format Validation:**
```
Format: XX ## XX #### or XX ## XXX ####
Where:
  XX = State code (2 letters)
  ## = District code (2 digits)
  XX/XXX = Series (2-3 letters)
  #### = Number (4 digits)

Examples:
  KA 01 AB 1234 (Karnataka, Bangalore Urban)
  MH 02 CD 5678 (Maharashtra, Mumbai)
  DL 03 EF 9012 (Delhi)
```

**Confidence Handling:**
- Confidence >0.9: Accept immediately
- Confidence 0.8-0.9: Capture additional frames and vote
- Confidence <0.8: Flag for manual review

**Accuracy Improvements:**
- Multi-frame aggregation (capture 5-10 frames, select best)
- Temporal consistency check (same plate across frames)
- Dictionary-based correction for common OCR errors
- State code validation against known Indian states


### 5. Cross-Camera Matching Module

**Purpose:** Match and track vehicles across multiple camera nodes

**Interfaces:**
```python
class CrossCameraMatchingModule:
    def match_vehicle(vehicle: VehicleProfile, search_radius_km: float) -> List[Match]
    def create_vehicle_profile(track: Track, anpr: PlateRecognition) -> VehicleProfile
    def get_vehicle_timeline(vehicle_id: str) -> Timeline
    def subscribe_to_alerts(officer_id: str, search_criteria: SearchCriteria) -> str
```

**Data Structures:**
```python
@dataclass
class VehicleProfile:
    vehicle_id: str
    plate_number: Optional[str]
    color: str
    vehicle_type: str
    make_model: Optional[str]
    first_seen: datetime
    last_seen: datetime
    sightings: List[Sighting]
    
@dataclass
class Sighting:
    camera_id: str
    location: GeoLocation
    timestamp: datetime
    confidence: float
    image_url: str
    
@dataclass
class Match:
    vehicle_id: str
    match_score: float
    matched_attributes: List[str]
    sighting: Sighting
    
@dataclass
class Timeline:
    vehicle_id: str
    sightings: List[Sighting]
    total_distance: float
    average_speed: float
```

**Matching Algorithm:**

The matching algorithm uses weighted attribute comparison:

```python
def compute_match_score(profile1: VehicleProfile, profile2: VehicleProfile) -> float:
    score = 0.0
    weights = {
        'plate_number': 0.5,
        'color': 0.2,
        'vehicle_type': 0.15,
        'make_model': 0.15
    }
    
    # Exact plate match
    if profile1.plate_number and profile2.plate_number:
        if profile1.plate_number == profile2.plate_number:
            score += weights['plate_number']
        elif levenshtein_distance(profile1.plate_number, profile2.plate_number) <= 1:
            score += weights['plate_number'] * 0.8  # Allow 1 OCR error
    
    # Color match
    if profile1.color == profile2.color:
        score += weights['color']
    
    # Vehicle type match
    if profile1.vehicle_type == profile2.vehicle_type:
        score += weights['vehicle_type']
    
    # Make/model match
    if profile1.make_model and profile2.make_model:
        if profile1.make_model == profile2.make_model:
            score += weights['make_model']
    
    return score
```

**Spatial-Temporal Constraints:**
- Only match vehicles within reasonable travel time between cameras
- Maximum speed assumption: 80 km/h in city
- Minimum time between sightings: distance / max_speed
- Maximum time between sightings: 30 minutes (after which treat as new sighting)

**Implementation:**
- Regional fog nodes maintain vehicle profiles for their area
- Cloud tier aggregates city-wide profiles
- Kafka streams distribute new sightings to relevant regions
- Redis cache for fast lookup of recent sightings

### 6. Traffic Violation Detection Module

**Purpose:** Detect traffic violations using rule-based and vision-based methods

**Interfaces:**
```python
class ViolationDetectionModule:
    def detect_violations(track: Track, context: SceneContext) -> List[Violation]
    def validate_violation(violation: Violation) -> ValidationResult
```

**Data Structures:**
```python
@dataclass
class Violation:
    violation_id: str
    violation_type: ViolationType
    track_id: str
    camera_id: str
    timestamp: datetime
    severity: Severity  # low, medium, high
    confidence: float
    evidence_frames: List[int]
    metadata: Dict[str, Any]
    
@dataclass
class SceneContext:
    camera_id: str
    traffic_signal_state: Optional[SignalState]
    speed_limit: Optional[int]
    restricted_zones: List[Polygon]
    lane_markings: List[Line]
```

**Violation Types:**

**1. Red Light Violation**
- **Detection Method:** Rule-based
- **Logic:**
  1. Detect traffic signal state (red/yellow/green) using separate classifier
  2. Define stop line position in camera calibration
  3. Track vehicle trajectory
  4. Violation if: signal is red AND vehicle crosses stop line
- **Evidence:** 3 frames (before stop line, at stop line, after stop line)
- **Confidence:** High (>0.95) if signal state and position are clear

**2. Speed Violation**
- **Detection Method:** Optical flow + camera calibration
- **Logic:**
  1. Calibrate camera to get real-world coordinates
  2. Track vehicle position across frames
  3. Compute distance traveled and time elapsed
  4. Calculate speed: speed = distance / time
  5. Violation if: speed > speed_limit + tolerance (10%)
- **Evidence:** 2-second video clip showing vehicle movement
- **Confidence:** Medium (0.7-0.9) due to calibration uncertainty

**3. Restricted Zone Entry**
- **Detection Method:** Geofencing
- **Logic:**
  1. Define restricted zones as polygons in camera view
  2. Check if vehicle centroid enters restricted polygon
  3. Violation if: vehicle enters and dwells for >2 seconds
- **Evidence:** Entry frame + 5-second clip
- **Confidence:** High (>0.9) if zone boundaries are clear

**4. No Visible Plate**
- **Detection Method:** ANPR failure
- **Logic:**
  1. Vehicle detected and tracked for >5 seconds
  2. ANPR attempted on multiple frames
  3. All attempts fail (confidence <0.5)
  4. Violation if: vehicle is not motorcycle/bicycle (plates required)
- **Evidence:** Best 3 frames showing vehicle without visible plate
- **Confidence:** Medium (0.7-0.85) due to possible occlusion

**False Positive Mitigation:**
- Require violation to persist for minimum duration (2-3 seconds)
- Multi-frame validation
- Confidence thresholds tuned per violation type
- Human validation before enforcement action

### 7. Evidence Recording Module

**Purpose:** Capture and store video evidence for violations and detections

**Interfaces:**
```python
class EvidenceRecordingModule:
    def create_evidence_snippet(violation: Violation, buffer: VideoBuffer) -> Evidence
    def store_evidence(evidence: Evidence) -> str  # returns storage URL
    def retrieve_evidence(evidence_id: str) -> Evidence
    def verify_integrity(evidence_id: str) -> bool
```

**Data Structures:**
```python
@dataclass
class Evidence:
    evidence_id: str
    violation_id: Optional[str]
    track_id: str
    camera_id: str
    start_time: datetime
    end_time: datetime
    duration_seconds: float
    video_url: str
    thumbnail_url: str
    metadata: EvidenceMetadata
    checksum: str  # SHA-256 hash for integrity
    
@dataclass
class EvidenceMetadata:
    resolution: Tuple[int, int]
    fps: int
    codec: str
    file_size_bytes: int
    location: GeoLocation
    weather_conditions: Optional[str]
    lighting_conditions: str  # day, night, dusk, dawn
```

**Recording Pipeline:**

1. **Circular Buffer:**
   - Maintain 30-second rolling buffer of raw video per camera
   - Buffer stored in RAM for fast access
   - Continuously overwrite oldest frames

2. **Snippet Extraction:**
   - When violation detected, extract frames from buffer
   - Default: 5 seconds before + 5 seconds after violation
   - Include 1-second pre-roll for context

3. **Video Encoding:**
   - Codec: H.264 (hardware-accelerated on Jetson)
   - Resolution: 720p (downscale from camera if needed)
   - Frame rate: 15 fps (sufficient for evidence)
   - Bitrate: 2 Mbps (balance quality and storage)
   - Container: MP4 for compatibility

4. **Privacy Filtering:**
   - Apply face blurring to non-suspect individuals
   - Blur license plates of vehicles not involved in violation
   - Use lightweight face detection (MTCNN or RetinaFace)
   - Processing time: <2 seconds per snippet

5. **Metadata Embedding:**
   - Embed metadata in video file (MP4 metadata track)
   - Include: timestamp, location, camera ID, violation type
   - Watermark with evidence ID for authenticity

6. **Integrity Protection:**
   - Compute SHA-256 hash of video file
   - Sign hash with edge device private key
   - Store signature for later verification

7. **Storage:**
   - Local: Store on edge device SSD (24-hour retention)
   - Regional: Upload to fog node (7-day retention)
   - Cloud: Archive to MinIO/S3 (3-year retention for violations)

**Storage Optimization:**
- Compression: H.264 with CRF 23 (good quality, reasonable size)
- Deduplication: Check if similar evidence already exists
- Tiered storage: Hot (SSD) → Warm (HDD) → Cold (S3 Glacier)
- Estimated storage: ~50 MB per violation snippet


### 8. Officer Input Module

**Purpose:** Accept and process vehicle descriptions from officers via voice or text

**Interfaces:**
```python
class OfficerInputModule:
    def process_voice_input(audio: AudioData, officer_id: str) -> SearchCriteria
    def process_text_input(text: str, officer_id: str) -> SearchCriteria
    def create_search_session(criteria: SearchCriteria) -> Session
    def update_search_criteria(session_id: str, criteria: SearchCriteria) -> bool
```

**Data Structures:**
```python
@dataclass
class SearchCriteria:
    plate_number: Optional[str]
    color: Optional[str]
    vehicle_type: Optional[str]
    make_model: Optional[str]
    partial_plate: Optional[str]
    search_radius_km: float
    priority: Priority  # low, medium, high, urgent
    
@dataclass
class Session:
    session_id: str
    officer_id: str
    created_at: datetime
    criteria: SearchCriteria
    status: SessionStatus  # active, paused, completed
    matches: List[Match]
```

**Voice Input Processing:**

1. **Speech-to-Text:**
   - Model: Whisper (OpenAI) or Google Speech-to-Text API
   - Language: English (Indian accent), Hindi, Kannada
   - Streaming mode for real-time transcription
   - Accuracy target: >90% for Indian English

2. **Natural Language Understanding:**
   - Extract vehicle attributes from transcribed text
   - Example: "Red Honda City with plate starting KA 01"
   - Parse using regex patterns and NLP (spaCy)
   - Handle variations: "red color", "red colored", "in red"

3. **Validation:**
   - Ensure at least one identifying attribute provided
   - Validate plate format if provided
   - Confirm with officer before initiating search

**Text Input Processing:**
- Structured form with dropdowns and text fields
- Auto-complete for make/model
- Plate format validation with real-time feedback
- Support partial plate (e.g., "KA 01 AB ****")

**Offline Support:**
- Queue inputs locally if network unavailable
- Sync to cloud when connectivity restored
- Local notification when matches found offline

### 9. Validation Workflow Module

**Purpose:** Manage human-in-the-loop review and validation of detections and violations

**Interfaces:**
```python
class ValidationWorkflowModule:
    def add_to_queue(item: ValidationItem) -> str
    def get_queue(officer_id: str, filters: QueueFilters) -> List[ValidationItem]
    def validate_item(item_id: str, decision: Decision, officer_id: str) -> bool
    def escalate_item(item_id: str, reason: str) -> bool
```

**Data Structures:**
```python
@dataclass
class ValidationItem:
    item_id: str
    item_type: ItemType  # detection, violation
    created_at: datetime
    priority: Priority
    confidence: float
    evidence: Evidence
    metadata: Dict[str, Any]
    status: ValidationStatus  # pending, approved, rejected, escalated
    
@dataclass
class Decision:
    approved: bool
    notes: Optional[str]
    tags: List[str]
    confidence_override: Optional[float]
```

**Workflow States:**

```
┌─────────┐
│ Created │
└────┬────┘
     │
     ▼
┌─────────────┐
│   Pending   │◄──────┐
└──┬──────┬───┘       │
   │      │           │
   │      └───────────┤ (Escalate)
   │                  │
   ▼                  ▼
┌──────────┐    ┌────────────┐
│ Approved │    │ Supervisor │
└──────────┘    │   Queue    │
                └──┬─────────┘
┌──────────┐       │
│ Rejected │◄──────┘
└──────────┘
```

**Queue Management:**

1. **Prioritization:**
   - High-confidence items (>0.9): Low priority
   - Medium-confidence items (0.7-0.9): Medium priority
   - Low-confidence items (<0.7): High priority (review first)
   - Urgent searches: Highest priority

2. **Assignment:**
   - Round-robin assignment to available officers
   - Load balancing based on officer workload
   - Specialized queues for different violation types

3. **Escalation:**
   - Auto-escalate if unreviewed for 24 hours
   - Officer can manually escalate complex cases
   - Supervisor queue for escalated items

4. **Batch Review:**
   - Group similar items for efficient review
   - Keyboard shortcuts for rapid validation
   - Bulk approve/reject with filters

**User Interface:**
- Split view: Evidence video on left, metadata on right
- Playback controls: play, pause, frame-by-frame
- Annotation tools: draw on frames, add notes
- Quick actions: Approve (A), Reject (R), Escalate (E)
- Confidence indicator: Visual gauge showing AI confidence

### 10. Audit Logging Module

**Purpose:** Record all system actions immutably for accountability and compliance

**Interfaces:**
```python
class AuditLoggingModule:
    def log_action(action: AuditAction) -> str
    def query_logs(query: LogQuery) -> List[AuditLog]
    def export_logs(query: LogQuery, format: ExportFormat) -> str
    def verify_log_integrity(log_id: str) -> bool
```

**Data Structures:**
```python
@dataclass
class AuditLog:
    log_id: str
    timestamp: datetime
    actor_id: str  # officer ID or system component
    actor_type: ActorType  # human, system
    action_type: ActionType
    resource_type: ResourceType
    resource_id: str
    details: Dict[str, Any]
    ip_address: Optional[str]
    location: Optional[GeoLocation]
    previous_hash: str  # for blockchain-like integrity
    current_hash: str
    
@dataclass
class LogQuery:
    start_time: datetime
    end_time: datetime
    actor_id: Optional[str]
    action_types: Optional[List[ActionType]]
    resource_types: Optional[List[ResourceType]]
```

**Action Types:**
- USER_LOGIN, USER_LOGOUT
- SEARCH_CREATED, SEARCH_UPDATED
- DETECTION_CREATED, DETECTION_VALIDATED
- VIOLATION_CREATED, VIOLATION_VALIDATED
- EVIDENCE_ACCESSED, EVIDENCE_DOWNLOADED
- CONFIG_CHANGED, MODEL_UPDATED
- DATA_EXPORTED, DATA_DELETED

**Integrity Protection:**

Each log entry includes:
1. Hash of previous log entry (blockchain-style)
2. Hash of current log entry
3. Digital signature from logging service

This creates an immutable chain where tampering is detectable.

**Storage:**
- Primary: PostgreSQL with append-only table
- Backup: Write to immutable object storage (S3 with versioning)
- Retention: 7 years minimum
- Indexing: Elasticsearch for fast search

**Compliance Features:**
- Automatic log rotation and archival
- Encrypted storage (AES-256)
- Access controls (only authorized personnel)
- Audit trail of audit log access (meta-logging)

## Data Models

### Core Entities

**Camera:**
```python
@dataclass
class Camera:
    camera_id: str
    location: GeoLocation
    installation_date: datetime
    status: CameraStatus  # active, inactive, maintenance
    rtsp_url: str
    calibration: CameraCalibration
    edge_device_id: str
    
@dataclass
class CameraCalibration:
    intrinsic_matrix: np.ndarray  # 3x3
    distortion_coefficients: np.ndarray
    homography_matrix: np.ndarray  # for ground plane projection
    speed_calibration_factor: float
```

**Officer:**
```python
@dataclass
class Officer:
    officer_id: str
    name: str
    badge_number: str
    rank: str
    station: str
    role: Role  # officer, supervisor, admin
    permissions: List[Permission]
    created_at: datetime
    last_login: datetime
```

**Vehicle:**
```python
@dataclass
class Vehicle:
    vehicle_id: str
    plate_number: Optional[str]
    color: str
    vehicle_type: VehicleType
    make_model: Optional[str]
    first_seen: datetime
    last_seen: datetime
    total_sightings: int
    violations: List[str]  # violation IDs
    flagged: bool
    flag_reason: Optional[str]
```

### Database Schema

**PostgreSQL Tables:**

```sql
-- Officers
CREATE TABLE officers (
    officer_id UUID PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    badge_number VARCHAR(50) UNIQUE NOT NULL,
    rank VARCHAR(50),
    station VARCHAR(255),
    role VARCHAR(50) NOT NULL,
    created_at TIMESTAMP NOT NULL,
    last_login TIMESTAMP
);

-- Cameras
CREATE TABLE cameras (
    camera_id UUID PRIMARY KEY,
    location_lat DECIMAL(10, 8),
    location_lon DECIMAL(11, 8),
    installation_date DATE,
    status VARCHAR(50),
    rtsp_url TEXT,
    edge_device_id UUID,
    calibration JSONB
);

-- Vehicles
CREATE TABLE vehicles (
    vehicle_id UUID PRIMARY KEY,
    plate_number VARCHAR(20),
    color VARCHAR(50),
    vehicle_type VARCHAR(50),
    make_model VARCHAR(100),
    first_seen TIMESTAMP,
    last_seen TIMESTAMP,
    total_sightings INTEGER,
    flagged BOOLEAN DEFAULT FALSE,
    flag_reason TEXT
);

-- Detections
CREATE TABLE detections (
    detection_id UUID PRIMARY KEY,
    camera_id UUID REFERENCES cameras(camera_id),
    vehicle_id UUID REFERENCES vehicles(vehicle_id),
    timestamp TIMESTAMP NOT NULL,
    confidence DECIMAL(3, 2),
    bounding_box JSONB,
    attributes JSONB,
    track_id VARCHAR(100)
);

-- Violations
CREATE TABLE violations (
    violation_id UUID PRIMARY KEY,
    violation_type VARCHAR(50) NOT NULL,
    vehicle_id UUID REFERENCES vehicles(vehicle_id),
    camera_id UUID REFERENCES cameras(camera_id),
    timestamp TIMESTAMP NOT NULL,
    severity VARCHAR(20),
    confidence DECIMAL(3, 2),
    evidence_id UUID,
    status VARCHAR(50),
    validated_by UUID REFERENCES officers(officer_id),
    validated_at TIMESTAMP
);

-- Evidence
CREATE TABLE evidence (
    evidence_id UUID PRIMARY KEY,
    violation_id UUID REFERENCES violations(violation_id),
    camera_id UUID REFERENCES cameras(camera_id),
    start_time TIMESTAMP,
    end_time TIMESTAMP,
    video_url TEXT,
    thumbnail_url TEXT,
    checksum VARCHAR(64),
    metadata JSONB
);

-- Audit Logs
CREATE TABLE audit_logs (
    log_id UUID PRIMARY KEY,
    timestamp TIMESTAMP NOT NULL,
    actor_id UUID,
    actor_type VARCHAR(50),
    action_type VARCHAR(100),
    resource_type VARCHAR(100),
    resource_id UUID,
    details JSONB,
    ip_address INET,
    previous_hash VARCHAR(64),
    current_hash VARCHAR(64)
);

-- Search Sessions
CREATE TABLE search_sessions (
    session_id UUID PRIMARY KEY,
    officer_id UUID REFERENCES officers(officer_id),
    created_at TIMESTAMP,
    criteria JSONB,
    status VARCHAR(50)
);
```

**Indexes:**
```sql
CREATE INDEX idx_detections_timestamp ON detections(timestamp);
CREATE INDEX idx_detections_camera ON detections(camera_id);
CREATE INDEX idx_violations_timestamp ON violations(timestamp);
CREATE INDEX idx_violations_status ON violations(status);
CREATE INDEX idx_audit_logs_timestamp ON audit_logs(timestamp);
CREATE INDEX idx_audit_logs_actor ON audit_logs(actor_id);
CREATE INDEX idx_vehicles_plate ON vehicles(plate_number);
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property Reflection and Consolidation

After analyzing all 120 acceptance criteria, several redundancies were identified and consolidated:

- Performance properties (latency, throughput) consolidated into comprehensive performance properties
- Metadata completeness properties combined where they test the same concept
- Confidence score properties unified across different modules
- Retention and archival properties merged where they test similar behaviors
- Logging properties consolidated to avoid testing the same audit mechanism multiple times

The following properties represent the unique, non-redundant set of correctness guarantees for UrbanGuard-AI.

### Input and Search Properties

**Property 1: Voice input accuracy threshold**
*For any* voice input sample with known ground truth text, the speech-to-text conversion accuracy should be at least 90% for Indian English accents.
**Validates: Requirements 1.1**

**Property 2: Text input attribute acceptance**
*For any* valid vehicle description containing color, make, model, or partial plate number, the system should accept the input without rejection.
**Validates: Requirements 1.2**

**Property 3: Input validation requires identifying attribute**
*For any* vehicle description submission, if no identifying attributes (plate, color, type, make/model) are provided, the system should reject the input.
**Validates: Requirements 1.3**

**Property 4: Session creation for valid descriptions**
*For any* valid vehicle description submitted, the system should create a search session and return a unique session identifier.
**Validates: Requirements 1.4**

**Property 5: Offline input queueing and sync**
*For any* officer input submitted while network connectivity is unavailable, the input should be queued locally and synced to the cloud when connectivity is restored.
**Validates: Requirements 1.5**

### Detection and Tracking Properties

**Property 6: Detection latency bound**
*For any* vehicle entering a camera's field of view, the system should detect the vehicle within 200 milliseconds.
**Validates: Requirements 2.1**

**Property 7: Unique tracking ID assignment**
*For any* detected vehicle, the system should assign a unique Tracking_ID that persists across consecutive frames of the same track.
**Validates: Requirements 2.2**

**Property 8: Cross-camera re-identification**
*For any* vehicle moving between camera zones, the system should attempt to re-identify and maintain the same Tracking_ID based on appearance and temporal constraints.
**Validates: Requirements 2.3**

**Property 9: Low-confidence detection flagging**
*For any* detection with confidence score below 0.7, the system should flag the detection for manual review.
**Validates: Requirements 2.4**

**Property 10: Minimum frame processing rate**
*For any* camera feed, the system should process video streams at minimum 15 frames per second.
**Validates: Requirements 2.5**

**Property 11: Concurrent vehicle tracking capacity**
*For any* camera feed with up to 50 vehicles present simultaneously, the system should track all vehicles without dropping tracks.
**Validates: Requirements 2.6**

### ANPR Properties

**Property 12: ANPR accuracy threshold**
*For any* vehicle image where the license plate is visible, the ANPR should extract the plate number with minimum 85% character-level accuracy.
**Validates: Requirements 3.1**

**Property 13: Confidence score provision**
*For any* plate recognition attempt, the ANPR should provide a confidence score between 0.0 and 1.0.
**Validates: Requirements 3.2**

**Property 14: Multi-frame retry for low confidence**
*For any* plate recognition with confidence below 0.8, the system should capture and process multiple frames before finalizing the recognition.
**Validates: Requirements 3.3**

**Property 15: Indian plate format recognition**
*For any* valid Indian license plate format (XX ## XX #### or XX ## XXX ####), the ANPR should successfully recognize the format and extract components.
**Validates: Requirements 3.4**

**Property 16: Image enhancement in poor lighting**
*For any* frame with poor lighting conditions (luminance below threshold), the ANPR should apply image enhancement before recognition.
**Validates: Requirements 3.5**

**Property 17: Partial plate extraction and flagging**
*For any* partially obscured license plate, the ANPR should extract visible characters and flag the detection as partial.
**Validates: Requirements 3.6**

### Cross-Camera Matching Properties

**Property 18: Cross-camera search initiation**
*For any* suspect vehicle detected at one camera node, the system should initiate search for matching vehicles at all connected camera nodes within the search radius.
**Validates: Requirements 4.1**

**Property 19: Weighted attribute matching**
*For any* pair of vehicle profiles being compared, the matching score should be computed using weighted combination of plate number (0.5), color (0.2), vehicle type (0.15), and make/model (0.15).
**Validates: Requirements 4.2**

**Property 20: Alert generation threshold**
*For any* cross-camera match with confidence score exceeding 0.75, the system should create an alert for the officer.
**Validates: Requirements 4.3**

**Property 21: Movement timeline construction**
*For any* vehicle tracked across multiple cameras, the system should construct a timeline containing all sightings with timestamps and locations in chronological order.
**Validates: Requirements 4.4**

**Property 22: Cross-camera matching latency**
*For any* initial vehicle detection, the system should complete cross-camera matching within 5 seconds.
**Validates: Requirements 4.5**

**Property 23: Caching under high network latency**
*For any* detection occurring when network latency exceeds 2 seconds, the edge device should cache the detection locally and perform delayed matching.
**Validates: Requirements 4.6**

### Violation Detection Properties

**Property 24: Red light violation detection**
*For any* vehicle that crosses the stop line while the traffic signal is red, the system should detect the violation and create a Violation_Event.
**Validates: Requirements 5.1**

**Property 25: Speed violation detection**
*For any* vehicle whose estimated speed exceeds the speed limit by more than the tolerance threshold, the system should detect the violation.
**Validates: Requirements 5.2**

**Property 26: Restricted zone violation detection**
*For any* vehicle that enters and dwells in a restricted zone for more than 2 seconds, the system should detect the violation.
**Validates: Requirements 5.3**

**Property 27: Missing plate violation flagging**
*For any* non-motorcycle, non-bicycle vehicle detected without a visible license plate for more than 5 seconds, the system should flag this as a potential violation.
**Validates: Requirements 5.4**

**Property 28: Violation severity assignment**
*For any* detected violation, the system should assign a severity level (low, medium, high) based on the violation type according to predefined mappings.
**Validates: Requirements 5.5**

**Property 29: Violation false positive rate bound**
*For any* test dataset of violations with ground truth labels, the system's false positive rate should not exceed 3%.
**Validates: Requirements 5.6**

### Evidence Management Properties

**Property 30: Evidence snippet timing**
*For any* violation event, the captured evidence snippet should start 5 seconds before the violation timestamp and end 5 seconds after.
**Validates: Requirements 6.1**

**Property 31: Evidence metadata completeness**
*For any* evidence snippet created, the metadata should include timestamp, location, camera ID, and violation type.
**Validates: Requirements 6.2**

**Property 32: Evidence video specifications**
*For any* stored evidence snippet, the video should have minimum 720p resolution and 15 fps frame rate.
**Validates: Requirements 6.4**

**Property 33: Storage archival trigger**
*For any* edge device where storage capacity reaches 85%, the system should archive oldest evidence to cloud storage and free local space.
**Validates: Requirements 6.5**

**Property 34: Evidence integrity verification**
*For any* evidence snippet access, the system should verify integrity by computing and comparing cryptographic checksums.
**Validates: Requirements 6.6**

### Validation Workflow Properties

**Property 35: Automatic queue addition**
*For any* detection event or violation event created, the system should automatically add it to the validation queue.
**Validates: Requirements 7.1**

**Property 36: Validation display completeness**
*For any* event under review, the system should display the evidence snippet, all metadata, and confidence scores.
**Validates: Requirements 7.2**

**Property 37: Approval state transition**
*For any* event approved by an officer, the system should mark it as validated and make it available for enforcement action.
**Validates: Requirements 7.3**

**Property 38: Rejection state transition**
*For any* event rejected by an officer, the system should mark it as false positive and remove it from active alerts.
**Validates: Requirements 7.4**

**Property 39: Auto-escalation for unreviewed events**
*For any* event that remains unreviewed for 24 hours, the system should escalate it to the supervisor queue.
**Validates: Requirements 7.5**

**Property 40: Annotation capability**
*For any* validation action, the system should allow officers to add notes and annotations.
**Validates: Requirements 7.6**

### Audit Logging Properties

**Property 41: Officer action logging completeness**
*For any* officer action, the system should create an audit log entry containing officer ID, timestamp, action type, and affected entities.
**Validates: Requirements 8.1**

**Property 42: Event creation logging**
*For any* detection event or violation event created, the system should create an audit log entry with all associated metadata.
**Validates: Requirements 8.2**

**Property 43: Evidence access logging**
*For any* evidence snippet access or modification, the system should log the access with user identity and purpose.
**Validates: Requirements 8.3**

**Property 44: Audit log immutability**
*For any* audit log entry, the system should store it in append-only format that prevents modification or deletion.
**Validates: Requirements 8.4**

**Property 45: Audit query performance**
*For any* audit query for date ranges up to 90 days, the system should retrieve logs within 10 seconds.
**Validates: Requirements 8.5**

**Property 46: Audit log retention duration**
*For any* audit log entry, the system should retain it for minimum 7 years.
**Validates: Requirements 8.6, 14.2**

### Performance Properties

**Property 47: Search response latency**
*For any* vehicle search submitted by an officer, the system should return initial results within 3 seconds.
**Validates: Requirements 9.1**

**Property 48: End-to-end detection latency**
*For any* video frame processed, the edge device should maintain maximum 500 milliseconds latency from capture to detection completion.
**Validates: Requirements 9.2**

**Property 49: Alert delivery latency**
*For any* alert generated, the system should deliver the notification to officers within 2 seconds.
**Validates: Requirements 9.3**

**Property 50: Evidence streaming latency**
*For any* evidence snippet playback request, the system should begin streaming within 1 second.
**Validates: Requirements 9.4**

**Property 51: Performance under concurrent load**
*For any* edge cluster processing up to 100 concurrent camera feeds, the system should maintain all performance targets (detection latency, FPS, alert latency).
**Validates: Requirements 9.5**

### Availability and Reliability Properties

**Property 52: System uptime requirement**
*For any* monthly measurement period, the system should maintain minimum 99.5% uptime.
**Validates: Requirements 10.1**

**Property 53: Edge device failover time**
*For any* edge device failure, the system should automatically failover to backup processing within 30 seconds.
**Validates: Requirements 10.2**

**Property 54: Offline operation continuity**
*For any* cloud connectivity loss, the edge device should continue local processing and queue data for synchronization.
**Validates: Requirements 10.3, 18.1**

**Property 55: Camera unavailability alerting**
*For any* camera node that becomes unavailable, the system should alert administrators within 1 minute.
**Validates: Requirements 10.4**

**Property 56: Health check frequency**
*For any* system component, automated health checks should be performed every 5 minutes.
**Validates: Requirements 10.5**

**Property 57: Rolling update support**
*For any* system maintenance requiring updates, the system should support rolling updates without complete service interruption.
**Validates: Requirements 10.6**

### Security and Privacy Properties

**Property 58: Data encryption in transit**
*For any* video data transmission, the system should encrypt all data using TLS 1.3 or higher.
**Validates: Requirements 11.1**

**Property 59: Data encryption at rest**
*For any* video data stored, the system should encrypt it using AES-256 encryption.
**Validates: Requirements 11.2**

**Property 60: Multi-factor authentication requirement**
*For any* officer access attempt, the system should require multi-factor authentication.
**Validates: Requirements 11.3**

**Property 61: Privacy protection through blurring**
*For any* video containing non-suspect individuals, the system should blur faces and license plates of uninvolved parties before storage.
**Validates: Requirements 11.4**

**Property 62: Role-based access control**
*For any* user attempting to access a resource, the system should enforce role-based access control and deny access if permissions are insufficient.
**Validates: Requirements 11.5**

**Property 63: Breach detection and alerting**
*For any* detected data breach, the system should alert administrators within 5 minutes and log all access attempts.
**Validates: Requirements 11.6**

### Scalability Properties

**Property 64: Minimum camera node capacity**
*For any* deployment, the system should support simultaneous operation of minimum 500 camera nodes.
**Validates: Requirements 12.1**

**Property 65: Dynamic camera integration**
*For any* new camera node added, the system should integrate it without requiring system-wide reconfiguration.
**Validates: Requirements 12.2**

**Property 66: Auto-scaling under load**
*For any* processing load increase, the cloud service should auto-scale compute resources to maintain performance targets.
**Validates: Requirements 12.3**

**Property 67: Concurrent tracking capacity**
*For any* deployment, the system should support minimum 10,000 concurrent vehicle tracking sessions across all cameras.
**Validates: Requirements 12.4**

**Property 68: Performance at scale**
*For any* deployment scaled to 1,000 camera nodes, the system should maintain all performance targets.
**Validates: Requirements 12.6**

### Model Accuracy Properties

**Property 69: Vehicle detection precision**
*For any* test dataset with ground truth labels across diverse lighting and weather conditions, the system should achieve minimum 90% precision for vehicle detection.
**Validates: Requirements 13.1**

**Property 70: ANPR accuracy threshold**
*For any* test dataset of Indian license plates with ground truth labels, the ANPR should achieve minimum 85% character-level accuracy.
**Validates: Requirements 13.2**

**Property 71: Violation detection recall**
*For any* test dataset of traffic violations (red light, speeding, restricted zone) with ground truth labels, the system should achieve minimum 95% recall.
**Validates: Requirements 13.3**

**Property 72: Accuracy degradation alerting**
*For any* model whose accuracy degrades below defined thresholds, the system should alert administrators for model retraining.
**Validates: Requirements 13.4**

**Property 73: Condition-specific accuracy tracking**
*For any* detection or recognition operation, the system should track accuracy metrics separately for day, night, rain, and fog conditions.
**Validates: Requirements 13.5**

**Property 74: Confidence score provision for all detections**
*For any* detection (vehicle, plate, violation), the system should provide a confidence score to enable threshold-based filtering.
**Validates: Requirements 13.6**

### Data Retention Properties

**Property 75: Violation evidence retention**
*For any* validated violation evidence snippet, the system should retain it for minimum 3 years.
**Validates: Requirements 14.1**

**Property 76: Secure deletion after retention**
*For any* data whose retention period has expired, the system should securely delete it using multi-pass overwriting.
**Validates: Requirements 14.3**

**Property 77: Evidence archival and retrieval**
*For any* evidence snippet older than 90 days, the system should archive it to cold storage with retrieval time under 1 hour.
**Validates: Requirements 14.4**

**Property 78: Deletion request completion**
*For any* data deletion request by authorized personnel, the system should complete deletion within 48 hours and log the action.
**Validates: Requirements 14.5**

**Property 79: Raw video retention limit**
*For any* raw video stream not associated with a violation or investigation, the system should retain it for maximum 30 days.
**Validates: Requirements 14.6**

### Integration and Interoperability Properties

**Property 80: REST API availability**
*For any* external system integration request, the system should provide functional REST APIs for accessing law enforcement data.
**Validates: Requirements 15.1**

**Property 81: Vahan integration**
*For any* vehicle registration query, the system should integrate with the Vahan system and retrieve registration data.
**Validates: Requirements 15.2**

**Property 82: Standard format export**
*For any* violation data export request, the system should export data in standard formats (JSON, CSV).
**Validates: Requirements 15.3**

**Property 83: Webhook notification support**
*For any* alert generated, the system should support webhook notifications to external systems if configured.
**Validates: Requirements 15.4**

**Property 84: ONVIF protocol support**
*For any* ONVIF-compliant camera, the system should successfully integrate and receive video streams.
**Validates: Requirements 15.5**

**Property 85: OpenAPI documentation conformance**
*For any* API endpoint, the system should provide documentation conforming to OpenAPI 3.0 specification.
**Validates: Requirements 15.6**

### Edge Device Management Properties

**Property 86: Remote firmware update without interruption**
*For any* edge device firmware update, the system should apply the update remotely without service interruption.
**Validates: Requirements 16.1**

**Property 87: Remote configuration latency**
*For any* edge device configuration change, the system should apply changes remotely within 5 minutes.
**Validates: Requirements 16.2**

**Property 88: Health metrics monitoring**
*For any* edge device, the system should monitor CPU, memory, storage, and temperature metrics.
**Validates: Requirements 16.3**

**Property 89: Health threshold alerting**
*For any* edge device health metric exceeding threshold, the system should generate a maintenance alert.
**Validates: Requirements 16.4**

**Property 90: Remote diagnostics capability**
*For any* edge device, the system should support remote diagnostics and log collection.
**Validates: Requirements 16.5**

**Property 91: Offline device alerting**
*For any* edge device offline for more than 10 minutes, the system should alert administrators.
**Validates: Requirements 16.6**

### Ethical AI Properties

**Property 92: Accuracy reporting by category**
*For any* model performance evaluation, the system should measure and report accuracy across different vehicle categories.
**Validates: Requirements 17.2**

**Property 93: Prohibition of facial recognition**
*For any* vehicle identification operation, the system should not use facial recognition or demographic profiling.
**Validates: Requirements 17.3**

**Property 94: Bias detection flagging**
*For any* detection where bias is detected in model predictions, the system should flag affected detections for manual review.
**Validates: Requirements 17.4**

**Property 95: Transparency reporting**
*For any* reporting period, the system should provide transparency reports showing detection accuracy across different conditions and locations.
**Validates: Requirements 17.5**

### Offline Operation Properties

**Property 96: Offline buffer capacity**
*For any* edge device operating offline, the local buffer should have capacity to store minimum 24 hours of detections and violations.
**Validates: Requirements 18.2**

**Property 97: Post-reconnection sync latency**
*For any* edge device reconnecting after offline period, buffered data should sync to cloud service within 10 minutes.
**Validates: Requirements 18.3**

**Property 98: Offline critical alert delivery**
*For any* critical alert generated while offline, the edge device should deliver the alert to officers via local channels.
**Validates: Requirements 18.4**

**Property 99: Offline status indication**
*For any* edge device operating offline, the system should indicate offline status to officers through UI indicators.
**Validates: Requirements 18.5**

**Property 100: Extended offline alerting**
*For any* edge device offline for more than 4 hours, the system should alert local administrators.
**Validates: Requirements 18.6**

### User Experience Properties

**Property 101: First-time action contextual help**
*For any* officer performing an action for the first time, the system should display contextual help tooltips.
**Validates: Requirements 19.2**

**Property 102: Error message clarity**
*For any* error encountered by an officer, the system should provide clear error messages with corrective guidance.
**Validates: Requirements 19.4**

**Property 103: Multi-language support**
*For any* user interface element, the system should support display in English, Hindi, and Kannada.
**Validates: Requirements 19.5**

### Forensic and Investigation Properties

**Property 104: Historical timeline retrieval**
*For any* historical data query with specified date range, the system should retrieve vehicle movement timelines.
**Validates: Requirements 20.1**

**Property 105: Multi-vehicle correlation**
*For any* incident involving multiple vehicles, the system should correlate their movements and identify spatial-temporal intersections.
**Validates: Requirements 20.2**

**Property 106: Spatial query support**
*For any* spatial query specifying geographic area and time window, the system should return all vehicles present in that area during that time.
**Validates: Requirements 20.3**

**Property 107: Forensic report completeness**
*For any* forensic report generated, the system should include all evidence snippets, timestamps, and confidence scores.
**Validates: Requirements 20.4**

**Property 108: Chain-of-custody export**
*For any* investigation data export, the system should include chain-of-custody documentation in legally admissible format.
**Validates: Requirements 20.5**

**Property 109: Historical query performance**
*For any* historical data query for 30-day periods, the system should complete the query within 30 seconds.
**Validates: Requirements 20.6**

