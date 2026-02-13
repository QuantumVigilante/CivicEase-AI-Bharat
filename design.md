# CivicEase - Technical Design Document

## 1. System Architecture

### 1.1 High-Level Architecture

```
┌─────────────────┐
│  Mobile Client  │
│ (React Native)  │
└────────┬────────┘
         │ HTTPS
         ▼
┌─────────────────────────────────────────┐
│         API Gateway (AWS)               │
└────────┬────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│      Lambda Functions (Serverless)      │
│  ┌──────────┬──────────┬─────────────┐  │
│  │ Document │  Voice   │    Q&A      │  │
│  │Processor │ Handler  │  Handler    │  │
│  └──────────┴──────────┴─────────────┘  │
└────┬────────┬────────────┬──────────────┘
     │        │            │
     ▼        ▼            ▼
┌─────────┐ ┌──────────┐ ┌──────────────┐
│ Bedrock │ │Transcribe│ │    Polly     │
│(Claude) │ │          │ │  (Neural)    │
└─────────┘ └──────────┘ └──────────────┘
     │
     ▼
┌─────────────────┐
│   S3 Storage    │
│  (Documents)    │
└─────────────────┘
```

### 1.2 Architecture Principles

- **Serverless-First**: Use AWS Lambda to minimize operational overhead and scale automatically
- **Event-Driven**: Asynchronous processing for non-blocking user experience
- **Stateless**: Each request is independent, enabling horizontal scaling
- **Security by Design**: Encryption, minimal data retention, principle of least privilege

## 2. Component Design

### 2.1 Mobile Client (React Native)

**Responsibilities**:
- Camera integration for document capture
- Audio recording and playback
- UI/UX for low-literacy users
- Local caching of processed documents
- Network request management

**Key Libraries**:
- `react-native-camera`: Document capture
- `react-native-sound`: Audio playback
- `react-native-fs`: Local file management
- `axios`: HTTP client for API calls
- `react-native-localize`: Language detection

**Screens**:
1. **Language Selection**: First-time setup
2. **Home Screen**: Large "Capture Document" button with voice guidance
3. **Camera View**: Document capture with framing guides
4. **Processing Screen**: Loading indicator with progress updates
5. **Document View**: Image with play/pause audio controls
6. **Q&A Interface**: Voice input button with visual feedback
7. **History**: List of recent documents

### 2.2 API Gateway

**Configuration**:
- REST API endpoints
- Request throttling (100 requests/second per user)
- API key authentication
- CORS configuration for mobile clients
- Request/response logging

**Endpoints**:
```
POST /api/v1/documents/process
POST /api/v1/documents/query
GET  /api/v1/documents/{id}
DELETE /api/v1/documents/{id}
GET  /api/v1/health
```

### 2.3 Lambda Functions

#### 2.3.1 Document Processor Lambda

**Trigger**: API Gateway POST /documents/process

**Input**:
```json
{
  "image": "base64_encoded_image",
  "language": "ta",
  "userId": "user_123"
}
```

**Process Flow**:
1. Validate and decode image
2. Upload to S3 with expiration policy (24 hours)
3. Call Bedrock with multimodal prompt
4. Extract text, layout, and document type
5. Simplify and translate content
6. Generate audio using Polly
7. Store metadata in DynamoDB
8. Return response with audio URL

**Output**:
```json
{
  "documentId": "doc_456",
  "documentType": "prescription",
  "audioUrl": "https://s3.../audio.mp3",
  "text": "simplified_translated_text",
  "expiresAt": "2026-02-15T10:30:00Z"
}
```

**Configuration**:
- Memory: 2048 MB
- Timeout: 30 seconds
- Environment Variables: S3_BUCKET, BEDROCK_MODEL_ID

#### 2.3.2 Voice Query Handler Lambda

**Trigger**: API Gateway POST /documents/query

**Input**:
```json
{
  "documentId": "doc_456",
  "audioQuery": "base64_encoded_audio",
  "language": "ta"
}
```

**Process Flow**:
1. Transcribe audio using Amazon Transcribe
2. Retrieve document metadata and image from S3
3. Call Bedrock with document context and query
4. Generate answer with spatial information
5. Convert answer to speech using Polly
6. Return audio response and visual highlights

**Output**:
```json
{
  "answer": "You need to sign at the bottom right corner",
  "audioUrl": "https://s3.../answer.mp3",
  "highlights": [
    {"x": 450, "y": 800, "width": 200, "height": 50}
  ]
}
```

**Configuration**:
- Memory: 1024 MB
- Timeout: 20 seconds

#### 2.3.3 Cleanup Lambda

**Trigger**: CloudWatch Events (scheduled daily)

**Process**:
- Query DynamoDB for expired documents
- Delete associated S3 objects
- Remove DynamoDB entries
- Log cleanup statistics

### 2.4 Amazon Bedrock Integration

**Model**: Claude 3.5 Sonnet (Multimodal)

**Document Processing Prompt Template**:
```
You are an AI assistant helping rural Indian citizens understand official documents.

Document Image: [IMAGE]
Target Language: {language}
User Profile: Low literacy, speaks {language} fluently

Tasks:
1. Extract all text from the document
2. Identify document type (prescription, form, notice, certificate, etc.)
3. Identify key information (dates, amounts, names, instructions)
4. Translate to {language}
5. Simplify complex terms into everyday language
6. Structure the explanation as a natural conversation

Example simplification:
- "Administer 500mg twice daily" → "Take this pill two times every day - once in morning, once at night"
- "Affix signature in the designated space" → "Sign your name in the box at the bottom"

Provide output in JSON format:
{
  "documentType": "...",
  "simplifiedText": "...",
  "keyInfo": {...}
}
```

**Q&A Prompt Template**:
```
Document Image: [IMAGE]
Document Context: {extracted_text}
User Question: {transcribed_query}
Language: {language}

Analyze the document and answer the user's question. If the question is about location ("where"), provide coordinates.

Output JSON:
{
  "answer": "natural language answer in {language}",
  "coordinates": [{"x": ..., "y": ..., "width": ..., "height": ...}]
}
```

### 2.5 Amazon Transcribe Integration

**Configuration**:
- Language: Auto-detect from supported Indian languages
- Audio Format: PCM, 16kHz
- Custom Vocabulary: Medical and legal terms in regional languages

**Supported Languages**:
- hi-IN (Hindi)
- ta-IN (Tamil)
- te-IN (Telugu)
- mr-IN (Marathi)
- bn-IN (Bengali)
- gu-IN (Gujarati)

### 2.6 Amazon Polly Integration

**Configuration**:
- Engine: Neural
- Output Format: MP3
- Sample Rate: 24kHz

**Voice Selection by Language**:
- Hindi: Kajal (Neural)
- Tamil: Custom neural voice (if available)
- Telugu: Custom neural voice
- Other languages: Best available neural voice

**SSML Enhancement**:
```xml
<speak>
  <prosody rate="slow">
    {simplified_text}
  </prosody>
  <break time="500ms"/>
  <emphasis level="strong">Important:</emphasis>
  {key_information}
</speak>
```

### 2.7 Data Storage

#### S3 Bucket Structure
```
civicease-documents/
├── images/
│   └── {userId}/
│       └── {documentId}.jpg
└── audio/
    └── {userId}/
        ├── {documentId}_full.mp3
        └── {documentId}_answer_{queryId}.mp3
```

**Lifecycle Policy**:
- Transition to Glacier: N/A
- Expiration: 24 hours
- Versioning: Disabled

#### DynamoDB Tables

**Documents Table**:
```
Primary Key: documentId (String)
Attributes:
- userId (String)
- createdAt (Number, timestamp)
- expiresAt (Number, timestamp, TTL)
- documentType (String)
- language (String)
- imageUrl (String)
- audioUrl (String)
- simplifiedText (String)
- status (String: processing|completed|failed)

GSI: userId-createdAt-index
```

**Queries Table**:
```
Primary Key: queryId (String)
Attributes:
- documentId (String)
- userId (String)
- query (String)
- answer (String)
- audioUrl (String)
- createdAt (Number)

GSI: documentId-createdAt-index
```

## 3. Security Design

### 3.1 Authentication & Authorization

**Phase 1 (MVP)**: Anonymous usage with device-based identifiers
- Generate UUID on first app launch
- No user registration required
- Rate limiting per device ID

**Phase 2**: Optional user accounts
- AWS Cognito for user management
- Social login (Google, Facebook)
- Phone number verification

### 3.2 Data Protection

**In Transit**:
- TLS 1.3 for all API communications
- Certificate pinning in mobile app

**At Rest**:
- S3 server-side encryption (SSE-S3)
- DynamoDB encryption at rest
- Encrypted audio files

**Data Minimization**:
- No PII collection in MVP
- Automatic deletion after 24 hours
- User-initiated deletion available

### 3.3 API Security

- API Gateway throttling
- AWS WAF for DDoS protection
- Request signing
- Input validation and sanitization

## 4. Performance Optimization

### 4.1 Latency Reduction

- CloudFront CDN for audio file delivery
- Lambda provisioned concurrency during peak hours
- DynamoDB on-demand capacity mode
- Image compression before upload (client-side)

### 4.2 Cost Optimization

- Bedrock request batching where possible
- S3 Intelligent-Tiering (future)
- Lambda memory optimization based on profiling
- Polly speech marks caching for common phrases

### 4.3 Caching Strategy

**Client-Side**:
- Cache processed documents locally (last 10)
- Cache audio files for offline playback
- Cache language preferences

**Server-Side**:
- CloudFront caching for audio files (24 hours)
- DynamoDB DAX for frequent queries (future)

## 5. Monitoring & Observability

### 5.1 Metrics

**Application Metrics**:
- Documents processed per hour
- Average processing time
- Error rate by component
- API response times
- User session duration

**Business Metrics**:
- Daily/Monthly active users
- Documents per user
- Language distribution
- Document type distribution
- Query success rate

### 5.2 Logging

**CloudWatch Logs**:
- Lambda execution logs
- API Gateway access logs
- Error logs with stack traces
- Audit logs for data access

**Log Retention**: 30 days

### 5.3 Alerting

**Critical Alerts**:
- Lambda error rate > 5%
- API Gateway 5xx errors > 1%
- S3 upload failures
- Bedrock API throttling

**Warning Alerts**:
- Processing time > 15 seconds
- Cost exceeding budget threshold
- Storage approaching limits

## 6. Deployment Strategy

### 6.1 Infrastructure as Code

**Tool**: AWS CDK (TypeScript)

**Stacks**:
- NetworkStack: VPC, subnets (if needed)
- StorageStack: S3, DynamoDB
- ComputeStack: Lambda functions
- APIStack: API Gateway
- MonitoringStack: CloudWatch dashboards, alarms

### 6.2 CI/CD Pipeline

**Tool**: GitHub Actions

**Stages**:
1. **Build**: Compile Lambda functions, run tests
2. **Test**: Unit tests, integration tests
3. **Deploy to Staging**: Deploy to staging environment
4. **E2E Tests**: Run end-to-end tests
5. **Deploy to Production**: Manual approval, blue-green deployment

### 6.3 Environment Strategy

- **Development**: Local development with LocalStack
- **Staging**: Full AWS environment with test data
- **Production**: Production environment with monitoring

## 7. Error Handling

### 7.1 Client-Side Errors

- Network timeout: Retry with exponential backoff
- Image capture failure: Provide guidance (lighting, focus)
- Audio recording failure: Check permissions, suggest retry

### 7.2 Server-Side Errors

- Bedrock throttling: Queue requests, inform user
- Transcribe failure: Suggest speaking more clearly
- S3 upload failure: Retry with different region
- General errors: User-friendly messages in local language

### 7.3 Graceful Degradation

- If Polly unavailable: Return text-only response
- If Bedrock unavailable: Use fallback OCR + translation
- If Transcribe unavailable: Suggest typing query (future feature)

## 8. Testing Strategy

### 8.1 Unit Tests

- Lambda function logic
- Utility functions
- React Native components

### 8.2 Integration Tests

- API Gateway → Lambda integration
- Lambda → AWS service integration
- End-to-end document processing flow

### 8.3 User Acceptance Testing

- Test with actual target users
- Validate translations with native speakers
- Usability testing with low-literacy users
- Field testing in rural areas

## 9. Scalability Considerations

### 9.1 Horizontal Scaling

- Lambda auto-scales by default
- API Gateway handles high throughput
- DynamoDB on-demand scaling

### 9.2 Vertical Scaling

- Increase Lambda memory as needed
- Optimize Bedrock model selection
- Use Bedrock batch inference for bulk processing

### 9.3 Geographic Distribution

**Phase 1**: Single region (ap-south-1, Mumbai)

**Phase 2**: Multi-region deployment
- CloudFront for global CDN
- Regional Lambda deployments
- DynamoDB Global Tables

## 10. Compliance & Regulations

### 10.1 Data Residency

- Store all data in India (ap-south-1 region)
- Comply with Indian data localization requirements

### 10.2 Privacy Regulations

- Comply with Digital Personal Data Protection Act (DPDPA)
- Provide data deletion mechanisms
- Transparent privacy policy in local languages

### 10.3 Accessibility

- Follow WCAG 2.1 guidelines where applicable
- Voice-first interface for low-literacy users
- High contrast mode for visual impairments

## 11. Future Technical Enhancements

- On-device AI models for offline processing
- WebRTC for real-time voice interaction
- GraphQL API for flexible queries
- Blockchain for document verification
- Federated learning for privacy-preserving model improvements
