# Sahayak.AI - System Design Document

## Project Overview

**Project:** Sahayak.AI - Offline-first Multimodal AI Agent  
**Target:** Amazon AI for Bharat Hackathon  
**Architecture:** Distributed, offline-capable system with AI-driven automation

---

## 1. High-Level Architecture

### System Overview

Sahayak.AI employs a hybrid cloud-edge architecture that prioritizes offline functionality while leveraging AWS AI services when connectivity is available. The system is designed as a progressive web application with native mobile capabilities.

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                             │
├─────────────────────────────────────────────────────────────────┤
│  Next.js PWA Frontend                                          │
│  ├── React Components (Voice UI, Form Interface)               │
│  ├── Service Worker (Offline Caching)                          │
│  ├── WebRTC (P2P Communication)                                │
│  └── IndexedDB (Local Storage)                                 │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      EDGE PROCESSING LAYER                      │
├─────────────────────────────────────────────────────────────────┤
│  Local AI Processing                                           │
│  ├── Cached Bedrock Models (Quantized)                         │
│  ├── Local Vector Database (FAISS)                             │
│  ├── Offline Speech Processing                                 │
│  └── RPA Engine (Puppeteer/Playwright)                         │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                       AWS CLOUD LAYER                          │
├─────────────────────────────────────────────────────────────────┤
│  Amazon Bedrock (Nova Micro)    │  Amazon Transcribe           │
│  ├── Multimodal Analysis        │  ├── Real-time STT           │
│  ├── Form Understanding         │  └── Multi-language Support  │
│  └── Intent Recognition         │                              │
│                                 │                              │
│  Amazon Polly                   │  AWS IoT Core                │
│  ├── Neural TTS                 │  ├── Device Management       │
│  ├── SSML Support               │  ├── Message Routing         │
│  └── Voice Caching              │  └── Offline Sync Queue      │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                       DATA LAYER                               │
├─────────────────────────────────────────────────────────────────┤
│  MongoDB Atlas                                                 │
│  ├── User Profiles & Sessions                                  │
│  ├── Government Schemes Database                               │
│  ├── Form Templates & Mappings                                 │
│  └── Trust Ledger Records                                      │
└─────────────────────────────────────────────────────────────────┘
```

### Component Interactions

1. **Frontend → Edge Processing:** Next.js communicates with local RPA engine for form automation
2. **Edge → Cloud:** Opportunistic sync with AWS services when online
3. **Cloud → Data:** AWS services interact with MongoDB for persistent storage
4. **P2P Mesh:** Devices communicate directly via WebRTC/BLE for offline sync

---

## 2. The "Shadow Filling" Logic

### Multimodal DOM Interpretation Engine

The Shadow Filling system uses Amazon Bedrock's multimodal capabilities to understand and interact with legacy government websites that lack modern APIs.

#### 2.1 Visual DOM Analysis Pipeline

```
Screen Capture → Bedrock Vision → Element Classification → Action Planning → Execution
```

#### 2.2 Technical Implementation

```javascript
// Simplified Shadow Filling Architecture
class ShadowFillingEngine {
  constructor() {
    this.browser = new HeadlessBrowser();
    this.bedrockClient = new BedrockClient();
    this.actionQueue = [];
  }

  async analyzeAndFill(url, userData) {
    // Step 1: Navigate and capture
    const page = await this.browser.newPage();
    await page.goto(url);
    const screenshot = await page.screenshot();
    
    // Step 2: Bedrock multimodal analysis
    const analysis = await this.bedrockClient.analyzeForm({
      image: screenshot,
      context: "Government form filling",
      userData: userData
    });
    
    // Step 3: Generate action sequence
    const actions = this.planActions(analysis);
    
    // Step 4: Execute with validation
    return await this.executeActions(page, actions);
  }
  
  planActions(analysis) {
    return analysis.formFields.map(field => ({
      type: field.inputType,
      selector: field.domSelector,
      value: this.mapUserData(field.semanticMeaning),
      confidence: field.confidence
    }));
  }
}
```

#### 2.3 DOM Element Classification

The system uses a multi-stage approach:

1. **Visual Recognition:** Bedrock identifies form elements, buttons, and input fields
2. **Semantic Understanding:** Maps visual elements to semantic meaning (name, address, etc.)
3. **Context Awareness:** Understands form flow and dependencies
4. **Validation Logic:** Verifies successful input and handles errors

#### 2.4 Error Handling and Recovery

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Action Failed │───▶│  Retry Logic    │───▶│  Human Fallback │
│                 │    │  - Screenshot   │    │  - Voice Guide  │
│                 │    │  - Re-analyze   │    │  - Manual Steps │
│                 │    │  - Adjust Plan  │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

---

## 3. Offline Mesh Architecture

### Store-and-Forward Mechanism

The offline mesh architecture enables data synchronization in areas with poor connectivity using a combination of AWS IoT Core and peer-to-peer networking.

#### 3.1 Network Topology

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Device A  │────▶│   Device B  │────▶│   Device C  │
│  (Online)   │     │ (Relay Node)│     │  (Offline)  │
└─────────────┘     └─────────────┘     └─────────────┘
       │                    │                    │
       ▼                    ▼                    ▼
┌─────────────────────────────────────────────────────┐
│              AWS IoT Core Message Bus               │
│  ├── Device Shadows (State Sync)                   │
│  ├── Message Routing Rules                         │
│  └── Offline Message Queue                         │
└─────────────────────────────────────────────────────┘
```

#### 3.2 Data Synchronization Protocol

```javascript
// Mesh Sync Implementation
class MeshSyncManager {
  constructor() {
    this.iotClient = new AWS.IoTData();
    this.localQueue = new IndexedDBQueue();
    this.peerConnections = new Map();
  }

  async syncData(data, priority = 'normal') {
    const syncPacket = {
      id: generateUUID(),
      timestamp: Date.now(),
      data: data,
      priority: priority,
      hops: 0,
      maxHops: 5
    };

    // Try direct cloud sync first
    if (this.isOnline()) {
      await this.cloudSync(syncPacket);
    } else {
      // Queue for peer-to-peer sync
      await this.localQueue.enqueue(syncPacket);
      this.broadcastToPeers(syncPacket);
    }
  }

  async handlePeerMessage(packet) {
    // Prevent loops and limit hops
    if (packet.hops >= packet.maxHops) return;
    
    // Store locally and forward
    await this.localQueue.enqueue(packet);
    packet.hops++;
    this.broadcastToPeers(packet);
  }
}
```

#### 3.3 AWS IoT Core Integration

**Device Management:**
- Each device registers with IoT Core using X.509 certificates
- Device shadows maintain sync state and connectivity status
- Message routing rules distribute data based on geographic regions

**Message Flow:**
1. **Uplink:** Device → IoT Core → MongoDB Atlas
2. **Downlink:** MongoDB Atlas → IoT Core → Device
3. **Peer-to-Peer:** Device A → Device B (via WebRTC/BLE)

#### 3.4 Conflict Resolution

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  Local Version  │    │ Remote Version  │    │ Merged Version  │
│  Timestamp: T1  │───▶│ Timestamp: T2   │───▶│ Latest: max(T1,T2)│
│  User: Alice    │    │ User: Bob       │    │ Conflict: Flag  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

---

## 4. Database Schema

### MongoDB Collections Design

#### 4.1 User Profile Schema

```javascript
// users collection
{
  _id: ObjectId,
  userId: String, // Unique identifier
  profile: {
    name: String,
    phoneNumber: String, // Primary identifier
    preferredLanguage: String,
    location: {
      state: String,
      district: String,
      village: String,
      coordinates: [Number, Number] // [longitude, latitude]
    },
    documents: {
      aadhar: {
        number: String, // Encrypted
        verified: Boolean,
        extractedData: Object
      },
      rationCard: {
        number: String, // Encrypted
        category: String, // APL/BPL/AAY
        familyMembers: Number
      }
    },
    demographics: {
      age: Number,
      gender: String,
      occupation: String,
      income: Number,
      familySize: Number
    }
  },
  preferences: {
    voiceSpeed: Number,
    autoFillEnabled: Boolean,
    offlineMode: Boolean
  },
  trustScore: Number, // 0-100
  createdAt: Date,
  updatedAt: Date,
  lastSyncAt: Date
}
```

#### 4.2 Government Schemes Schema

```javascript
// schemes collection
{
  _id: ObjectId,
  schemeId: String,
  name: {
    en: String,
    hi: String,
    [localLanguage]: String
  },
  description: {
    en: String,
    hi: String,
    [localLanguage]: String
  },
  eligibility: {
    criteria: [
      {
        field: String, // "age", "income", "category"
        operator: String, // "gte", "lte", "eq", "in"
        value: Mixed,
        weight: Number // For scoring
      }
    ],
    documents: [String], // Required document types
    geographicScope: {
      states: [String],
      districts: [String]
    }
  },
  benefits: {
    type: String, // "monetary", "subsidy", "service"
    amount: Number,
    description: Object // Multi-language
  },
  applicationProcess: {
    portalUrl: String,
    formMapping: {
      fields: [
        {
          semanticName: String, // "applicant_name"
          domSelector: String, // CSS selector
          inputType: String, // "text", "select", "file"
          required: Boolean
        }
      ]
    },
    documents: [String],
    processingTime: String
  },
  vectorEmbedding: [Number], // For similarity search
  isActive: Boolean,
  createdAt: Date,
  updatedAt: Date
}
```

#### 4.3 Transaction Ledger Schema

```javascript
// transactions collection
{
  _id: ObjectId,
  transactionId: String,
  userId: String,
  schemeId: String,
  type: String, // "application", "status_check", "grievance"
  status: String, // "pending", "submitted", "approved", "rejected"
  data: {
    formData: Object, // Submitted form data
    documents: [String], // File references
    portalResponse: Object
  },
  trustProof: {
    audioReceipt: String, // Audio file reference
    cryptographicHash: String,
    timestamp: Date,
    witnessSignatures: [String] // Volunteer verifications
  },
  timeline: [
    {
      status: String,
      timestamp: Date,
      actor: String, // "system", "user", "volunteer"
      notes: String
    }
  ],
  createdAt: Date,
  updatedAt: Date
}
```

#### 4.4 Indexing Strategy

```javascript
// Performance-critical indexes
db.users.createIndex({ "profile.phoneNumber": 1 }, { unique: true });
db.users.createIndex({ "profile.location.coordinates": "2dsphere" });
db.schemes.createIndex({ "vectorEmbedding": "vector" }); // Vector search
db.schemes.createIndex({ "eligibility.geographicScope.states": 1 });
db.transactions.createIndex({ "userId": 1, "createdAt": -1 });
db.transactions.createIndex({ "transactionId": 1 }, { unique: true });
```

---

## 5. AWS Services Breakdown

### 5.1 Amazon Bedrock (Nova Micro)

**Primary Role:** Multimodal AI processing and form understanding

**Specific Functions:**
- **Visual DOM Analysis:** Interprets screenshots of government portals
- **Form Field Classification:** Identifies input fields, buttons, and form structure
- **Intent Recognition:** Understands user voice commands and requests
- **Content Generation:** Creates contextual guidance in local languages

**Integration Pattern:**
```javascript
const bedrockClient = new BedrockRuntimeClient({
  region: "us-east-1",
  credentials: fromCognitoIdentityPool({
    identityPoolId: "us-east-1:xxx-xxx-xxx"
  })
});

const response = await bedrockClient.send(new InvokeModelCommand({
  modelId: "amazon.nova-micro-v1:0",
  contentType: "application/json",
  body: JSON.stringify({
    messages: [{
      role: "user",
      content: [
        { type: "text", text: "Analyze this government form" },
        { type: "image", source: { bytes: screenshotBuffer } }
      ]
    }],
    max_tokens: 1000,
    temperature: 0.1
  })
}));
```

### 5.2 Amazon Transcribe

**Primary Role:** Real-time speech-to-text conversion

**Specific Functions:**
- **Multi-language STT:** Supports Hindi and 10+ regional languages
- **Real-time Processing:** Streaming transcription for voice commands
- **Custom Vocabulary:** Government terminology and local dialect support
- **Confidence Scoring:** Quality assessment for transcription accuracy

**Configuration:**
```javascript
const transcribeClient = new TranscribeStreamingClient({
  region: "ap-south-1"
});

const params = {
  LanguageCode: "hi-IN", // Hindi (India)
  MediaSampleRateHertz: 16000,
  MediaEncoding: "pcm",
  VocabularyName: "government-terms-hindi",
  EnableChannelIdentification: false
};
```

### 5.3 Amazon Polly

**Primary Role:** Text-to-speech synthesis for user guidance

**Specific Functions:**
- **Neural Voice Synthesis:** High-quality, natural-sounding voices
- **Multi-language TTS:** Hindi, English, and regional language support
- **SSML Processing:** Advanced pronunciation control and emphasis
- **Voice Caching:** Optimized delivery of common phrases and instructions

**Voice Configuration:**
```javascript
const pollyClient = new PollyClient({ region: "ap-south-1" });

const synthesizeParams = {
  Text: `<speak>
    <prosody rate="slow" volume="loud">
      आपका फॉर्म सफलतापूर्वक भरा गया है।
      <break time="1s"/>
      अब सबमिट बटन दबाएं।
    </prosody>
  </speak>`,
  OutputFormat: "mp3",
  VoiceId: "Aditi", // Hindi neural voice
  TextType: "ssml",
  Engine: "neural"
};
```

### 5.4 AWS IoT Core

**Primary Role:** Device connectivity and offline synchronization

**Specific Functions:**
- **Device Management:** Certificate-based authentication and provisioning
- **Message Routing:** Intelligent message distribution based on device location
- **Device Shadows:** State synchronization for offline devices
- **Rules Engine:** Automated message processing and routing to MongoDB

**Device Shadow Example:**
```json
{
  "state": {
    "desired": {
      "syncPending": true,
      "lastUpdate": "2024-01-15T10:30:00Z"
    },
    "reported": {
      "connectivity": "offline",
      "batteryLevel": 85,
      "location": {
        "lat": 28.6139,
        "lng": 77.2090
      },
      "queuedTransactions": 3
    }
  },
  "metadata": {
    "desired": {
      "syncPending": {
        "timestamp": 1642248600
      }
    }
  }
}
```

### 5.5 Service Integration Flow

```
User Voice Input
       │
       ▼
Amazon Transcribe ──────┐
       │                │
       ▼                ▼
Intent Processing   Text Processing
(Bedrock)          (Local/Cached)
       │                │
       ▼                ▼
Action Planning ────────┘
       │
       ▼
RPA Execution
       │
       ▼
Result Synthesis
       │
       ▼
Amazon Polly ──────────▶ Audio Response
       │
       ▼
AWS IoT Core ──────────▶ Sync to Cloud
```

---

## 6. Data Flow Architecture

### 6.1 End-to-End User Journey

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ Voice Input │───▶│ Transcribe  │───▶│ Intent      │───▶│ Action      │
│ (User)      │    │ (AWS)       │    │ (Bedrock)   │    │ Planning    │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
                                                                 │
┌─────────────┐    ┌─────────────┐    ┌─────────────┐           ▼
│ Audio       │◀───│ Polly       │◀───│ Response    │    ┌─────────────┐
│ Response    │    │ (AWS)       │    │ Generation  │    │ RPA         │
└─────────────┘    └─────────────┘    └─────────────┘    │ Execution   │
                                             ▲           └─────────────┘
                                             │                   │
┌─────────────┐    ┌─────────────┐          │                   ▼
│ Trust       │◀───│ MongoDB     │◀─────────┘            ┌─────────────┐
│ Ledger      │    │ Atlas       │                       │ Form        │
└─────────────┘    └─────────────┘                       │ Submission  │
                                                          └─────────────┘
```

### 6.2 Offline-First Data Strategy

**Local Storage Hierarchy:**
1. **IndexedDB:** Primary offline storage for user data and transactions
2. **Service Worker Cache:** Static assets and API responses
3. **Memory Cache:** Frequently accessed data and AI model outputs
4. **Persistent Storage:** Long-term document and audio storage

**Sync Priority Levels:**
- **Critical:** User transactions and form submissions
- **High:** Document updates and scheme eligibility changes
- **Medium:** User preferences and profile updates
- **Low:** Analytics data and usage statistics

---

## 7. Security and Privacy Design

### 7.1 Data Protection Strategy

- **End-to-End Encryption:** All sensitive data encrypted using AES-256
- **Field-Level Encryption:** MongoDB field-level encryption for PII
- **Zero-Knowledge Architecture:** Server cannot decrypt user documents
- **Local Processing:** Sensitive operations performed on-device when possible

### 7.2 Trust and Verification

- **Cryptographic Receipts:** Each transaction generates immutable proof
- **Multi-Party Verification:** Volunteer network validates critical transactions
- **Audit Trail:** Complete transaction history with tamper-evident logging
- **Reputation System:** Community-driven trust scoring for volunteers

---

*This design document provides the technical foundation for implementing Sahayak.AI as a robust, scalable, and secure platform for digital inclusion in rural India.*