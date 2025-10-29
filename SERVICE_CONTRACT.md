# Google Calendar Creation Agent Application - 서비스 계약서

## 1. 서비스 개요

### 1.1 서비스 명
**Google Calendar Creation Agent Application**

### 1.2 서비스 설명
자연어 입력을 통해 Google Calendar 이벤트를 자동으로 생성하는 AI 에이전트 기반 애플리케이션입니다. 사용자는 대화형 인터페이스를 통해 일정을 설명하면, AI 에이전트가 이를 해석하여 Google Calendar에 이벤트를 자동 생성합니다.

### 1.3 서비스 목표
- 자연어 처리를 통한 직관적인 일정 생성
- Google Calendar API와의 완벽한 통합
- 사용자 친화적인 대시보드 제공
- 안전하고 확장 가능한 시스템 구축

### 1.4 대상 사용자
- 개인 사용자: 일정 관리를 간소화하려는 사용자
- 비즈니스 사용자: 회의 및 이벤트 일정을 효율적으로 관리하려는 전문가
- 팀 관리자: 팀 일정을 조율하고 관리하는 관리자

### 1.5 주요 사용 사례
1. **빠른 일정 생성**: "내일 오후 3시에 팀 미팅 잡아줘" → AI가 자동으로 일정 생성
2. **복잡한 일정 처리**: "다음 주 월요일부터 금요일까지 매일 오전 9시에 데일리 스탠드업 미팅 생성해줘"
3. **일정 수정**: "금요일 회의를 1시간 늦춰줘"
4. **반복 일정**: "매주 수요일 오후 2시에 리뷰 미팅"

---

## 2. 아키텍처 설계

### 2.1 시스템 아키텍처 개요

```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[React Dashboard]
        UI_COMP[UI Components]
    end
    
    subgraph "Backend Layer"
        API[FastAPI Server]
        AUTH[Authentication Service]
        CALENDAR[Calendar Service]
    end
    
    subgraph "AI Agent Layer"
        AGENT[LangChain Agent]
        NLP[NLP Processor]
        INTENT[Intent Parser]
    end
    
    subgraph "External Services"
        GOOGLE[Google Calendar API]
        OAUTH[Google OAuth 2.0]
    end
    
    subgraph "Data Layer"
        DB[(PostgreSQL)]
        CACHE[(Redis)]
    end
    
    UI --> API
    UI_COMP --> UI
    API --> AUTH
    API --> CALENDAR
    API --> AGENT
    AGENT --> NLP
    AGENT --> INTENT
    CALENDAR --> GOOGLE
    AUTH --> OAUTH
    AUTH --> DB
    CALENDAR --> DB
    AGENT --> CACHE
    
    style UI fill:#e1f5ff
    style API fill:#fff4e1
    style AGENT fill:#f3e1ff
    style DB fill:#e1ffe1
```

### 2.2 컴포넌트 구조

#### 2.2.1 Frontend 컴포넌트
- **Dashboard**: 메인 대시보드 화면
- **ChatInterface**: AI 에이전트와의 대화 인터페이스
- **CalendarView**: 생성된 일정 보기
- **EventList**: 이벤트 목록 및 관리
- **AuthFlow**: 로그인 및 인증 흐름

#### 2.2.2 Backend 컴포넌트
- **API Gateway**: 요청 라우팅 및 검증
- **Authentication Service**: 사용자 인증 및 권한 관리
- **Calendar Service**: Google Calendar API 통합
- **Agent Service**: AI 에이전트 관리
- **Database Service**: 데이터 영속성 관리

#### 2.2.3 Agent 컴포넌트
- **Intent Classifier**: 사용자 의도 분류
- **Entity Extractor**: 날짜, 시간, 장소 등 엔티티 추출
- **Calendar Tool**: Google Calendar 작업 수행
- **Conversation Manager**: 대화 컨텍스트 관리

### 2.3 기술 스택

#### Frontend
- **Framework**: React 18+ with TypeScript
- **State Management**: Redux Toolkit / Zustand
- **UI Library**: Material-UI (MUI) v5
- **API Client**: Axios with React Query
- **Routing**: React Router v6
- **Form Management**: React Hook Form
- **Date Handling**: date-fns

#### Backend
- **Framework**: FastAPI (Python 3.11+)
- **Database**: PostgreSQL 15+
- **Cache**: Redis 7+
- **ORM**: SQLAlchemy 2.0
- **Validation**: Pydantic v2
- **Authentication**: JWT + OAuth2
- **API Documentation**: OpenAPI (Swagger)

#### AI Agent
- **Framework**: LangChain 0.1+
- **LLM**: OpenAI GPT-4 / Claude 3
- **NLP**: spaCy for entity extraction
- **Memory**: Redis for conversation context
- **Tools**: LangChain Google Calendar Tool

#### DevOps
- **Containerization**: Docker
- **Orchestration**: Kubernetes / Docker Compose
- **CI/CD**: GitHub Actions
- **Monitoring**: Prometheus + Grafana
- **Logging**: ELK Stack (Elasticsearch, Logstash, Kibana)

### 2.4 데이터 흐름

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant API
    participant Agent
    participant GoogleAPI
    participant Database
    
    User->>Frontend: "내일 오후 3시 미팅"
    Frontend->>API: POST /api/chat
    API->>Agent: Process natural language
    Agent->>Agent: Extract entities
    Agent->>Agent: Classify intent
    Agent->>API: Return parsed event data
    API->>GoogleAPI: Create calendar event
    GoogleAPI-->>API: Event created
    API->>Database: Save event record
    Database-->>API: Saved
    API-->>Frontend: Success response
    Frontend-->>User: "일정이 생성되었습니다"
```

---

## 3. Frontend 사양

### 3.1 UI/UX 요구사항

#### 디자인 원칙
- **직관성**: 사용자가 별도의 학습 없이 사용 가능
- **반응성**: 모바일, 태블릿, 데스크톱 모두 지원
- **접근성**: WCAG 2.1 AA 수준 준수
- **일관성**: 통일된 디자인 시스템 적용

#### 테마
- **라이트 모드**: 기본 제공
- **다크 모드**: 사용자 설정 가능
- **색상 팔레트**:
  - Primary: #1976d2 (Blue)
  - Secondary: #dc004e (Pink)
  - Success: #4caf50 (Green)
  - Error: #f44336 (Red)

### 3.2 페이지 구조

#### 3.2.1 로그인 페이지 (`/login`)
```typescript
interface LoginPageProps {
  onGoogleLogin: () => Promise<void>;
  isLoading: boolean;
  error?: string;
}
```

**기능**:
- Google OAuth 로그인 버튼
- 로그인 상태 표시
- 에러 메시지 표시

#### 3.2.2 대시보드 페이지 (`/dashboard`)
```typescript
interface DashboardPageProps {
  user: User;
  recentEvents: CalendarEvent[];
  upcomingEvents: CalendarEvent[];
}
```

**레이아웃**:
```
+----------------------------------+
|  Header (Logo, User Menu)        |
+----------------------------------+
|  Sidebar  |  Main Content        |
|           |  - Chat Interface    |
|  - Home   |  - Calendar View     |
|  - Events |  - Statistics        |
|  - Settings|                     |
+----------------------------------+
```

#### 3.2.3 채팅 인터페이스 (`/dashboard/chat`)
```typescript
interface ChatInterfaceProps {
  messages: Message[];
  onSendMessage: (text: string) => Promise<void>;
  isProcessing: boolean;
}

interface Message {
  id: string;
  role: 'user' | 'assistant' | 'system';
  content: string;
  timestamp: Date;
  metadata?: {
    eventCreated?: CalendarEvent;
    error?: string;
  };
}
```

**기능**:
- 실시간 메시지 전송
- 생성된 이벤트 미리보기
- 이벤트 수정 및 확인 인터페이스
- 대화 히스토리 저장

#### 3.2.4 캘린더 뷰 (`/dashboard/calendar`)
```typescript
interface CalendarViewProps {
  events: CalendarEvent[];
  selectedDate: Date;
  onDateChange: (date: Date) => void;
  onEventClick: (event: CalendarEvent) => void;
  view: 'month' | 'week' | 'day';
}
```

**기능**:
- 월/주/일 뷰 전환
- 이벤트 클릭 시 상세 정보
- 이벤트 드래그 앤 드롭 수정
- 새 이벤트 빠른 생성

### 3.3 컴포넌트 계층 구조

```
App
├── AuthProvider
│   ├── LoginPage
│   └── ProtectedRoute
│       └── DashboardLayout
│           ├── Header
│           │   ├── Logo
│           │   ├── Navigation
│           │   └── UserMenu
│           ├── Sidebar
│           │   ├── NavItem[]
│           │   └── QuickActions
│           └── MainContent
│               ├── ChatPage
│               │   ├── MessageList
│               │   │   └── MessageItem[]
│               │   ├── InputArea
│               │   └── EventPreview
│               ├── CalendarPage
│               │   ├── CalendarGrid
│               │   ├── EventList
│               │   └── EventDetailsModal
│               └── SettingsPage
│                   ├── ProfileSettings
│                   ├── CalendarSettings
│                   └── NotificationSettings
```

### 3.4 상태 관리

#### Redux Store 구조
```typescript
interface RootState {
  auth: AuthState;
  chat: ChatState;
  calendar: CalendarState;
  ui: UIState;
}

interface AuthState {
  user: User | null;
  accessToken: string | null;
  refreshToken: string | null;
  isAuthenticated: boolean;
  isLoading: boolean;
}

interface ChatState {
  messages: Message[];
  currentConversationId: string | null;
  isProcessing: boolean;
  error: string | null;
}

interface CalendarState {
  events: CalendarEvent[];
  selectedDate: Date;
  view: CalendarView;
  isLoading: boolean;
  syncStatus: 'synced' | 'syncing' | 'error';
}

interface UIState {
  theme: 'light' | 'dark';
  sidebarOpen: boolean;
  notifications: Notification[];
}
```

### 3.5 API 연동 지점

```typescript
// API Service
class ApiService {
  // Authentication
  async login(googleToken: string): Promise<AuthResponse>;
  async refreshToken(refreshToken: string): Promise<AuthResponse>;
  async logout(): Promise<void>;
  
  // Chat
  async sendMessage(message: string, conversationId?: string): Promise<ChatResponse>;
  async getConversationHistory(conversationId: string): Promise<Message[]>;
  
  // Calendar
  async getEvents(startDate: Date, endDate: Date): Promise<CalendarEvent[]>;
  async createEvent(event: CreateEventRequest): Promise<CalendarEvent>;
  async updateEvent(eventId: string, updates: Partial<CalendarEvent>): Promise<CalendarEvent>;
  async deleteEvent(eventId: string): Promise<void>;
  async syncCalendar(): Promise<SyncResponse>;
  
  // User
  async getCurrentUser(): Promise<User>;
  async updateUserSettings(settings: Partial<UserSettings>): Promise<User>;
}
```

---

## 4. Backend 사양

### 4.1 API 엔드포인트

#### 4.1.1 인증 API

**POST /api/auth/login**
```typescript
// Request
{
  "googleToken": "string",  // Google OAuth token
  "redirectUri": "string"
}

// Response (200 OK)
{
  "accessToken": "string",
  "refreshToken": "string",
  "user": {
    "id": "string",
    "email": "string",
    "name": "string",
    "picture": "string"
  },
  "expiresIn": 3600
}

// Error (401 Unauthorized)
{
  "error": "invalid_token",
  "message": "Invalid Google token"
}
```

**POST /api/auth/refresh**
```typescript
// Request
{
  "refreshToken": "string"
}

// Response (200 OK)
{
  "accessToken": "string",
  "expiresIn": 3600
}
```

**POST /api/auth/logout**
```typescript
// Request Header
Authorization: Bearer {accessToken}

// Response (204 No Content)
```

#### 4.1.2 채팅 API

**POST /api/chat**
```typescript
// Request
{
  "message": "string",           // User message
  "conversationId": "string?",   // Optional, for continuing conversation
  "timezone": "string"           // User timezone (e.g., "Asia/Seoul")
}

// Response (200 OK)
{
  "conversationId": "string",
  "response": "string",          // Agent's response
  "action": {
    "type": "create_event" | "update_event" | "delete_event" | "none",
    "event"?: {
      "title": "string",
      "description": "string",
      "startTime": "2024-11-01T15:00:00Z",
      "endTime": "2024-11-01T16:00:00Z",
      "location": "string",
      "attendees": ["email1@example.com"]
    },
    "confirmation": {
      "required": boolean,
      "message": "string"
    }
  },
  "timestamp": "2024-10-29T10:00:00Z"
}

// Response (422 Unprocessable Entity) - Ambiguous request
{
  "conversationId": "string",
  "response": "죄송합니다. 정확한 날짜와 시간을 알려주시겠어요?",
  "clarificationNeeded": {
    "missingFields": ["startTime", "title"],
    "suggestions": ["내일", "다음 주", "특정 날짜 지정"]
  }
}
```

**GET /api/chat/history/{conversationId}**
```typescript
// Response (200 OK)
{
  "conversationId": "string",
  "messages": [
    {
      "id": "string",
      "role": "user" | "assistant",
      "content": "string",
      "timestamp": "2024-10-29T10:00:00Z",
      "metadata": {}
    }
  ],
  "createdAt": "2024-10-29T10:00:00Z",
  "updatedAt": "2024-10-29T10:05:00Z"
}
```

#### 4.1.3 캘린더 API

**GET /api/calendar/events**
```typescript
// Query Parameters
?startDate=2024-11-01&endDate=2024-11-30&timezone=Asia/Seoul

// Response (200 OK)
{
  "events": [
    {
      "id": "string",
      "googleEventId": "string",
      "title": "string",
      "description": "string",
      "startTime": "2024-11-01T15:00:00+09:00",
      "endTime": "2024-11-01T16:00:00+09:00",
      "location": "string",
      "attendees": [
        {
          "email": "string",
          "name": "string",
          "status": "accepted" | "declined" | "tentative" | "needsAction"
        }
      ],
      "createdBy": "agent" | "user",
      "createdAt": "2024-10-29T10:00:00Z",
      "updatedAt": "2024-10-29T10:00:00Z"
    }
  ],
  "total": 10,
  "syncedAt": "2024-10-29T10:00:00Z"
}
```

**POST /api/calendar/events**
```typescript
// Request
{
  "title": "string",
  "description": "string",
  "startTime": "2024-11-01T15:00:00+09:00",
  "endTime": "2024-11-01T16:00:00+09:00",
  "location": "string",
  "attendees": ["email@example.com"],
  "reminders": [
    {
      "method": "email" | "popup",
      "minutes": 30
    }
  ],
  "recurrence": {
    "frequency": "daily" | "weekly" | "monthly",
    "interval": 1,
    "until": "2024-12-31"
  }
}

// Response (201 Created)
{
  "id": "string",
  "googleEventId": "string",
  ...
}

// Error (400 Bad Request)
{
  "error": "validation_error",
  "message": "Invalid date range",
  "details": {
    "field": "endTime",
    "issue": "End time must be after start time"
  }
}
```

**PATCH /api/calendar/events/{eventId}**
```typescript
// Request (partial update)
{
  "title": "string",
  "startTime": "2024-11-01T16:00:00+09:00"
}

// Response (200 OK)
{
  "id": "string",
  "googleEventId": "string",
  ...updated event
}
```

**DELETE /api/calendar/events/{eventId}**
```typescript
// Response (204 No Content)

// Error (404 Not Found)
{
  "error": "event_not_found",
  "message": "Event with id 'xxx' not found"
}
```

**POST /api/calendar/sync**
```typescript
// Response (200 OK)
{
  "status": "success",
  "eventsAdded": 5,
  "eventsUpdated": 3,
  "eventsDeleted": 1,
  "syncedAt": "2024-10-29T10:00:00Z"
}
```

#### 4.1.4 사용자 API

**GET /api/users/me**
```typescript
// Response (200 OK)
{
  "id": "string",
  "email": "string",
  "name": "string",
  "picture": "string",
  "settings": {
    "timezone": "Asia/Seoul",
    "language": "ko",
    "defaultEventDuration": 60,
    "workingHours": {
      "start": "09:00",
      "end": "18:00"
    }
  },
  "createdAt": "2024-10-29T10:00:00Z"
}
```

**PATCH /api/users/me/settings**
```typescript
// Request
{
  "timezone": "Asia/Seoul",
  "language": "ko",
  "defaultEventDuration": 30
}

// Response (200 OK)
{
  ...updated user
}
```

### 4.2 데이터 모델

#### 4.2.1 User 모델
```python
from sqlalchemy import Column, String, DateTime, JSON
from sqlalchemy.orm import relationship
from datetime import datetime
import uuid

class User(Base):
    __tablename__ = "users"
    
    id = Column(String(36), primary_key=True, default=lambda: str(uuid.uuid4()))
    google_id = Column(String(255), unique=True, nullable=False, index=True)
    email = Column(String(255), unique=True, nullable=False, index=True)
    name = Column(String(255), nullable=False)
    picture = Column(String(500), nullable=True)
    access_token = Column(String(500), nullable=True)  # Encrypted
    refresh_token = Column(String(500), nullable=True)  # Encrypted
    settings = Column(JSON, default={
        "timezone": "UTC",
        "language": "en",
        "defaultEventDuration": 60,
        "workingHours": {"start": "09:00", "end": "18:00"}
    })
    created_at = Column(DateTime, default=datetime.utcnow, nullable=False)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    last_login = Column(DateTime, nullable=True)
    
    # Relationships
    events = relationship("CalendarEvent", back_populates="user", cascade="all, delete-orphan")
    conversations = relationship("Conversation", back_populates="user", cascade="all, delete-orphan")
    
    # Indexes
    __table_args__ = (
        Index('idx_user_email', 'email'),
        Index('idx_user_google_id', 'google_id'),
    )
```

#### 4.2.2 CalendarEvent 모델
```python
from sqlalchemy import Column, String, DateTime, Text, JSON, ForeignKey, Enum
from sqlalchemy.orm import relationship
import enum

class EventSource(str, enum.Enum):
    AGENT = "agent"
    USER = "user"
    SYNC = "sync"

class CalendarEvent(Base):
    __tablename__ = "calendar_events"
    
    id = Column(String(36), primary_key=True, default=lambda: str(uuid.uuid4()))
    user_id = Column(String(36), ForeignKey("users.id"), nullable=False, index=True)
    google_event_id = Column(String(255), unique=True, nullable=False, index=True)
    
    title = Column(String(500), nullable=False)
    description = Column(Text, nullable=True)
    location = Column(String(500), nullable=True)
    
    start_time = Column(DateTime, nullable=False, index=True)
    end_time = Column(DateTime, nullable=False, index=True)
    timezone = Column(String(50), default="UTC")
    
    attendees = Column(JSON, default=[])  # [{email, name, status}]
    reminders = Column(JSON, default=[])  # [{method, minutes}]
    recurrence = Column(JSON, nullable=True)  # {frequency, interval, until}
    
    created_by = Column(Enum(EventSource), default=EventSource.AGENT)
    conversation_id = Column(String(36), ForeignKey("conversations.id"), nullable=True)
    
    created_at = Column(DateTime, default=datetime.utcnow, nullable=False)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    synced_at = Column(DateTime, nullable=True)
    
    # Relationships
    user = relationship("User", back_populates="events")
    conversation = relationship("Conversation", back_populates="events")
    
    # Indexes
    __table_args__ = (
        Index('idx_event_user_dates', 'user_id', 'start_time', 'end_time'),
        Index('idx_event_google_id', 'google_event_id'),
    )
```

#### 4.2.3 Conversation 모델
```python
class Conversation(Base):
    __tablename__ = "conversations"
    
    id = Column(String(36), primary_key=True, default=lambda: str(uuid.uuid4()))
    user_id = Column(String(36), ForeignKey("users.id"), nullable=False, index=True)
    
    title = Column(String(500), nullable=True)  # Auto-generated from first message
    status = Column(String(20), default="active")  # active, completed, archived
    
    context = Column(JSON, default={})  # Store conversation context for agent
    message_count = Column(Integer, default=0)
    
    created_at = Column(DateTime, default=datetime.utcnow, nullable=False)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    # Relationships
    user = relationship("User", back_populates="conversations")
    messages = relationship("Message", back_populates="conversation", cascade="all, delete-orphan")
    events = relationship("CalendarEvent", back_populates="conversation")
    
    # Indexes
    __table_args__ = (
        Index('idx_conversation_user', 'user_id', 'updated_at'),
    )
```

#### 4.2.4 Message 모델
```python
class MessageRole(str, enum.Enum):
    USER = "user"
    ASSISTANT = "assistant"
    SYSTEM = "system"

class Message(Base):
    __tablename__ = "messages"
    
    id = Column(String(36), primary_key=True, default=lambda: str(uuid.uuid4()))
    conversation_id = Column(String(36), ForeignKey("conversations.id"), nullable=False, index=True)
    
    role = Column(Enum(MessageRole), nullable=False)
    content = Column(Text, nullable=False)
    
    metadata = Column(JSON, default={})  # Event data, errors, etc.
    tokens_used = Column(Integer, nullable=True)
    
    created_at = Column(DateTime, default=datetime.utcnow, nullable=False, index=True)
    
    # Relationships
    conversation = relationship("Conversation", back_populates="messages")
    
    # Indexes
    __table_args__ = (
        Index('idx_message_conversation', 'conversation_id', 'created_at'),
    )
```

### 4.3 데이터베이스 스키마

```sql
-- Users table
CREATE TABLE users (
    id VARCHAR(36) PRIMARY KEY,
    google_id VARCHAR(255) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    picture VARCHAR(500),
    access_token VARCHAR(500),
    refresh_token VARCHAR(500),
    settings JSONB DEFAULT '{"timezone": "UTC", "language": "en", "defaultEventDuration": 60}'::jsonb,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP
);

CREATE INDEX idx_user_email ON users(email);
CREATE INDEX idx_user_google_id ON users(google_id);

-- Calendar events table
CREATE TABLE calendar_events (
    id VARCHAR(36) PRIMARY KEY,
    user_id VARCHAR(36) NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    google_event_id VARCHAR(255) UNIQUE NOT NULL,
    title VARCHAR(500) NOT NULL,
    description TEXT,
    location VARCHAR(500),
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP NOT NULL,
    timezone VARCHAR(50) DEFAULT 'UTC',
    attendees JSONB DEFAULT '[]'::jsonb,
    reminders JSONB DEFAULT '[]'::jsonb,
    recurrence JSONB,
    created_by VARCHAR(20) DEFAULT 'agent',
    conversation_id VARCHAR(36) REFERENCES conversations(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    synced_at TIMESTAMP
);

CREATE INDEX idx_event_user_dates ON calendar_events(user_id, start_time, end_time);
CREATE INDEX idx_event_google_id ON calendar_events(google_event_id);

-- Conversations table
CREATE TABLE conversations (
    id VARCHAR(36) PRIMARY KEY,
    user_id VARCHAR(36) NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(500),
    status VARCHAR(20) DEFAULT 'active',
    context JSONB DEFAULT '{}'::jsonb,
    message_count INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_conversation_user ON conversations(user_id, updated_at);

-- Messages table
CREATE TABLE messages (
    id VARCHAR(36) PRIMARY KEY,
    conversation_id VARCHAR(36) NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    role VARCHAR(20) NOT NULL,
    content TEXT NOT NULL,
    metadata JSONB DEFAULT '{}'::jsonb,
    tokens_used INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_message_conversation ON messages(conversation_id, created_at);
```

### 4.4 인증 및 권한

#### JWT 토큰 구조
```python
# Access Token (1 hour expiry)
{
  "sub": "user_id",
  "email": "user@example.com",
  "type": "access",
  "iat": 1698566400,
  "exp": 1698570000
}

# Refresh Token (30 days expiry)
{
  "sub": "user_id",
  "type": "refresh",
  "iat": 1698566400,
  "exp": 1701158400
}
```

#### 인증 미들웨어
```python
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from jose import JWTError, jwt

security = HTTPBearer()

async def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security),
    db: Session = Depends(get_db)
) -> User:
    """
    Validates JWT token and returns current user
    """
    token = credentials.credentials
    
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        user_id: str = payload.get("sub")
        token_type: str = payload.get("type")
        
        if user_id is None or token_type != "access":
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail="Invalid authentication credentials"
            )
    except JWTError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Could not validate credentials"
        )
    
    user = db.query(User).filter(User.id == user_id).first()
    if user is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="User not found"
        )
    
    return user
```

### 4.5 비즈니스 로직

#### Calendar Service
```python
from google.oauth2.credentials import Credentials
from googleapiclient.discovery import build

class CalendarService:
    def __init__(self, user: User):
        self.user = user
        self.credentials = self._get_credentials()
        self.service = build('calendar', 'v3', credentials=self.credentials)
    
    def _get_credentials(self) -> Credentials:
        """Get Google API credentials from user tokens"""
        return Credentials(
            token=decrypt_token(self.user.access_token),
            refresh_token=decrypt_token(self.user.refresh_token),
            token_uri="https://oauth2.googleapis.com/token",
            client_id=GOOGLE_CLIENT_ID,
            client_secret=GOOGLE_CLIENT_SECRET
        )
    
    async def create_event(self, event_data: dict) -> dict:
        """
        Create a Google Calendar event
        
        Args:
            event_data: Event details (title, startTime, endTime, etc.)
            
        Returns:
            Created event from Google Calendar API
            
        Raises:
            GoogleAPIError: If event creation fails
        """
        try:
            event = {
                'summary': event_data['title'],
                'description': event_data.get('description', ''),
                'location': event_data.get('location', ''),
                'start': {
                    'dateTime': event_data['startTime'],
                    'timeZone': event_data.get('timezone', 'UTC'),
                },
                'end': {
                    'dateTime': event_data['endTime'],
                    'timeZone': event_data.get('timezone', 'UTC'),
                },
                'attendees': [
                    {'email': email} for email in event_data.get('attendees', [])
                ],
                'reminders': {
                    'useDefault': False,
                    'overrides': event_data.get('reminders', [
                        {'method': 'popup', 'minutes': 30}
                    ]),
                },
            }
            
            if 'recurrence' in event_data:
                event['recurrence'] = self._format_recurrence(event_data['recurrence'])
            
            created_event = self.service.events().insert(
                calendarId='primary',
                body=event
            ).execute()
            
            return created_event
            
        except Exception as e:
            logger.error(f"Failed to create event: {str(e)}")
            raise GoogleAPIError(f"Failed to create calendar event: {str(e)}")
    
    async def update_event(self, event_id: str, updates: dict) -> dict:
        """Update an existing Google Calendar event"""
        try:
            # Get existing event
            event = self.service.events().get(
                calendarId='primary',
                eventId=event_id
            ).execute()
            
            # Apply updates
            if 'title' in updates:
                event['summary'] = updates['title']
            if 'startTime' in updates:
                event['start']['dateTime'] = updates['startTime']
            if 'endTime' in updates:
                event['end']['dateTime'] = updates['endTime']
            # ... more update logic
            
            # Update event
            updated_event = self.service.events().update(
                calendarId='primary',
                eventId=event_id,
                body=event
            ).execute()
            
            return updated_event
            
        except Exception as e:
            logger.error(f"Failed to update event: {str(e)}")
            raise GoogleAPIError(f"Failed to update calendar event: {str(e)}")
    
    async def delete_event(self, event_id: str) -> None:
        """Delete a Google Calendar event"""
        try:
            self.service.events().delete(
                calendarId='primary',
                eventId=event_id
            ).execute()
        except Exception as e:
            logger.error(f"Failed to delete event: {str(e)}")
            raise GoogleAPIError(f"Failed to delete calendar event: {str(e)}")
    
    async def list_events(
        self,
        start_date: datetime,
        end_date: datetime
    ) -> List[dict]:
        """List events in date range"""
        try:
            events_result = self.service.events().list(
                calendarId='primary',
                timeMin=start_date.isoformat() + 'Z',
                timeMax=end_date.isoformat() + 'Z',
                singleEvents=True,
                orderBy='startTime'
            ).execute()
            
            return events_result.get('items', [])
            
        except Exception as e:
            logger.error(f"Failed to list events: {str(e)}")
            raise GoogleAPIError(f"Failed to list calendar events: {str(e)}")
```

---

## 5. AI Agent 사양

### 5.1 Agent 목적
자연어 입력을 해석하여 Google Calendar 이벤트를 생성, 수정, 삭제하는 대화형 AI 에이전트

### 5.2 Agent 기능

#### 5.2.1 핵심 기능
1. **자연어 이해 (NLU)**
   - 사용자 의도 파악 (생성, 수정, 삭제, 조회)
   - 엔티티 추출 (날짜, 시간, 장소, 참석자)
   - 모호성 처리 및 명확화 질문

2. **날짜/시간 파싱**
   - 상대적 표현: "내일", "다음 주", "2주 후"
   - 절대적 표현: "2024년 11월 1일", "11/1"
   - 시간 표현: "오후 3시", "15:00", "3pm"
   - 기간 표현: "1시간", "30분"

3. **이벤트 생성**
   - 필수 정보 확인 (제목, 날짜/시간)
   - 선택 정보 수집 (장소, 참석자, 설명)
   - 반복 일정 처리

4. **대화 관리**
   - 컨텍스트 유지
   - 다단계 대화 처리
   - 확인 및 수정 프로세스

### 5.3 Agent 아키텍처

```python
from langchain.agents import initialize_agent, Tool
from langchain.chat_models import ChatOpenAI
from langchain.memory import ConversationBufferMemory
from langchain.prompts import MessagesPlaceholder

class CalendarAgent:
    def __init__(self, user: User, db: Session):
        self.user = user
        self.db = db
        self.calendar_service = CalendarService(user)
        
        # Initialize LLM
        self.llm = ChatOpenAI(
            model="gpt-4",
            temperature=0.7,
            max_tokens=1000
        )
        
        # Initialize memory
        self.memory = ConversationBufferMemory(
            memory_key="chat_history",
            return_messages=True
        )
        
        # Initialize tools
        self.tools = self._create_tools()
        
        # Initialize agent
        self.agent = initialize_agent(
            tools=self.tools,
            llm=self.llm,
            agent="chat-conversational-react-description",
            memory=self.memory,
            verbose=True,
            handle_parsing_errors=True
        )
    
    def _create_tools(self) -> List[Tool]:
        """Create tools for the agent"""
        return [
            Tool(
                name="create_calendar_event",
                func=self._create_event_tool,
                description="""
                Creates a new calendar event. Input should be a JSON string with:
                - title (required): Event title
                - startTime (required): ISO format datetime
                - endTime (required): ISO format datetime
                - description (optional): Event description
                - location (optional): Event location
                - attendees (optional): List of email addresses
                
                Example: {
                    "title": "Team Meeting",
                    "startTime": "2024-11-01T15:00:00+09:00",
                    "endTime": "2024-11-01T16:00:00+09:00",
                    "location": "Conference Room A"
                }
                """
            ),
            Tool(
                name="update_calendar_event",
                func=self._update_event_tool,
                description="""
                Updates an existing calendar event. Input should be JSON with:
                - eventId (required): Event ID to update
                - updates (required): Fields to update
                
                Example: {
                    "eventId": "abc123",
                    "updates": {"startTime": "2024-11-01T16:00:00+09:00"}
                }
                """
            ),
            Tool(
                name="delete_calendar_event",
                func=self._delete_event_tool,
                description="""
                Deletes a calendar event. Input should be the event ID as a string.
                """
            ),
            Tool(
                name="search_calendar_events",
                func=self._search_events_tool,
                description="""
                Searches for calendar events. Input should be JSON with:
                - query (optional): Search query
                - startDate (optional): Start date filter
                - endDate (optional): End date filter
                
                Example: {
                    "query": "meeting",
                    "startDate": "2024-11-01",
                    "endDate": "2024-11-30"
                }
                """
            ),
            Tool(
                name="parse_datetime",
                func=self._parse_datetime_tool,
                description="""
                Parses natural language date/time expressions into ISO format.
                Input: Natural language string (e.g., "tomorrow at 3pm", "next Monday")
                Output: ISO format datetime string
                
                Examples:
                - "tomorrow at 3pm" -> "2024-10-30T15:00:00+09:00"
                - "next week Monday" -> "2024-11-04T09:00:00+09:00"
                """
            ),
            Tool(
                name="get_current_datetime",
                func=self._get_current_datetime_tool,
                description="""
                Gets the current date and time in the user's timezone.
                No input required.
                """
            ),
        ]
    
    async def process_message(self, message: str, conversation_id: str = None) -> dict:
        """
        Process user message and return agent response
        
        Args:
            message: User's natural language input
            conversation_id: Optional conversation ID for context
            
        Returns:
            Dictionary with agent response and actions
        """
        try:
            # Load conversation history if exists
            if conversation_id:
                await self._load_conversation_history(conversation_id)
            
            # Process message with agent
            response = await self.agent.arun(input=message)
            
            # Parse agent response
            result = self._parse_agent_response(response)
            
            # Save conversation
            if not conversation_id:
                conversation_id = await self._create_conversation()
            
            await self._save_message(conversation_id, "user", message)
            await self._save_message(conversation_id, "assistant", response)
            
            return {
                "conversationId": conversation_id,
                "response": result["response"],
                "action": result.get("action"),
                "timestamp": datetime.utcnow().isoformat()
            }
            
        except Exception as e:
            logger.error(f"Agent processing error: {str(e)}")
            return {
                "conversationId": conversation_id,
                "response": "죄송합니다. 요청을 처리하는 중 오류가 발생했습니다. 다시 시도해 주세요.",
                "error": str(e),
                "timestamp": datetime.utcnow().isoformat()
            }
    
    def _create_event_tool(self, input_str: str) -> str:
        """Tool function for creating calendar events"""
        try:
            event_data = json.loads(input_str)
            
            # Validate required fields
            if not event_data.get('title'):
                return json.dumps({"error": "Title is required"})
            if not event_data.get('startTime'):
                return json.dumps({"error": "Start time is required"})
            if not event_data.get('endTime'):
                return json.dumps({"error": "End time is required"})
            
            # Create event via calendar service
            result = asyncio.run(self.calendar_service.create_event(event_data))
            
            # Save to database
            db_event = CalendarEvent(
                user_id=self.user.id,
                google_event_id=result['id'],
                title=event_data['title'],
                description=event_data.get('description'),
                start_time=parser.parse(event_data['startTime']),
                end_time=parser.parse(event_data['endTime']),
                location=event_data.get('location'),
                created_by=EventSource.AGENT
            )
            self.db.add(db_event)
            self.db.commit()
            
            return json.dumps({
                "success": True,
                "eventId": result['id'],
                "message": f"이벤트 '{event_data['title']}'이(가) 생성되었습니다."
            })
            
        except Exception as e:
            logger.error(f"Event creation error: {str(e)}")
            return json.dumps({"error": str(e)})
    
    def _parse_datetime_tool(self, input_str: str) -> str:
        """Parse natural language datetime"""
        try:
            # Use dateparser or custom parser
            from dateparser import parse as dateparse
            
            user_tz = self.user.settings.get('timezone', 'UTC')
            parsed_dt = dateparse(
                input_str,
                settings={
                    'TIMEZONE': user_tz,
                    'RETURN_AS_TIMEZONE_AWARE': True,
                    'RELATIVE_BASE': datetime.now(pytz.timezone(user_tz))
                }
            )
            
            if parsed_dt:
                return parsed_dt.isoformat()
            else:
                return json.dumps({
                    "error": "Could not parse datetime",
                    "input": input_str
                })
                
        except Exception as e:
            return json.dumps({"error": str(e)})
```

### 5.4 Agent 프롬프트

```python
SYSTEM_PROMPT = """
You are a helpful AI assistant that helps users manage their Google Calendar.
Your primary goal is to understand user requests and create, update, or delete calendar events.

Current date and time: {current_datetime}
User timezone: {user_timezone}

Guidelines:
1. Always be polite and helpful
2. If information is missing, ask clarifying questions
3. Confirm actions before executing them
4. Parse dates and times accurately considering the user's timezone
5. Handle ambiguous requests by asking for clarification
6. Provide clear feedback about what actions were taken
7. If an error occurs, explain it in user-friendly language

Available tools:
- create_calendar_event: Create a new event
- update_calendar_event: Modify an existing event
- delete_calendar_event: Remove an event
- search_calendar_events: Find events
- parse_datetime: Convert natural language to datetime
- get_current_datetime: Get current time

Examples:
User: "내일 오후 3시에 팀 미팅 잡아줘"
Assistant: parse_datetime를 사용하여 "내일 오후 3시"를 파싱하고, 
create_calendar_event를 사용하여 이벤트를 생성합니다.
"네, 내일 (2024년 11월 1일) 오후 3시에 '팀 미팅' 일정을 생성했습니다."

User: "다음 주 월요일부터 금요일까지 매일 오전 9시에 데일리 스탠드업"
Assistant: 반복 일정으로 인식하고 각 날짜에 대해 이벤트를 생성합니다.
"네, 다음 주 월요일(11/4)부터 금요일(11/8)까지 매일 오전 9시에 
'데일리 스탠드업' 일정을 생성했습니다."

Remember: Always confirm before creating events and provide clear feedback.
"""
```

### 5.5 대화 흐름 설계

```mermaid
graph TD
    START[User Input] --> PARSE[Parse Intent]
    PARSE --> CHECK{Has Required Info?}
    
    CHECK -->|Yes| CONFIRM[Confirm with User]
    CHECK -->|No| ASK[Ask Clarifying Questions]
    
    ASK --> USER_RESPONSE[User Response]
    USER_RESPONSE --> PARSE
    
    CONFIRM --> USER_CONFIRM{User Confirms?}
    USER_CONFIRM -->|Yes| EXECUTE[Execute Action]
    USER_CONFIRM -->|No| MODIFY[Modify Details]
    
    MODIFY --> CONFIRM
    
    EXECUTE --> SUCCESS{Success?}
    SUCCESS -->|Yes| FEEDBACK_OK[Success Feedback]
    SUCCESS -->|No| FEEDBACK_ERROR[Error Feedback]
    
    FEEDBACK_OK --> END[End]
    FEEDBACK_ERROR --> ASK_RETRY[Ask to Retry]
    ASK_RETRY --> START
```

---

## 6. 비기능적 요구사항

### 6.1 성능 요구사항

#### 6.1.1 응답 시간
- **API 응답**: 95%의 요청이 200ms 이내
- **Agent 처리**: 간단한 요청 2초 이내, 복잡한 요청 5초 이내
- **Google Calendar 동기화**: 10초 이내
- **페이지 로드**: 초기 로드 3초 이내, 후속 로드 1초 이내

#### 6.1.2 처리량
- **동시 사용자**: 최소 1,000명
- **API 요청**: 초당 100 요청 처리
- **Agent 대화**: 동시에 50개 세션 처리

#### 6.1.3 성능 최적화 전략
```python
# Database query optimization
from sqlalchemy.orm import joinedload

# Eager loading to avoid N+1 queries
events = db.query(CalendarEvent).options(
    joinedload(CalendarEvent.user),
    joinedload(CalendarEvent.conversation)
).filter(CalendarEvent.user_id == user_id).all()

# Caching strategy
from redis import Redis
import json

class CacheService:
    def __init__(self):
        self.redis = Redis(host='redis', port=6379, decode_responses=True)
    
    def get_user_events(self, user_id: str, start_date: str, end_date: str):
        """Get cached events or fetch from DB"""
        cache_key = f"events:{user_id}:{start_date}:{end_date}"
        cached = self.redis.get(cache_key)
        
        if cached:
            return json.loads(cached)
        
        # Fetch from database
        events = fetch_events_from_db(user_id, start_date, end_date)
        
        # Cache for 5 minutes
        self.redis.setex(cache_key, 300, json.dumps(events))
        
        return events
```

### 6.2 보안 요구사항

#### 6.2.1 인증 및 권한
- **OAuth 2.0**: Google OAuth를 통한 사용자 인증
- **JWT 토큰**: Access token (1시간), Refresh token (30일)
- **HTTPS**: 모든 통신 암호화
- **CORS**: 허용된 도메인만 접근 가능

#### 6.2.2 데이터 보호
```python
from cryptography.fernet import Fernet

class EncryptionService:
    def __init__(self):
        self.key = os.getenv('ENCRYPTION_KEY').encode()
        self.cipher = Fernet(self.key)
    
    def encrypt_token(self, token: str) -> str:
        """Encrypt sensitive tokens before storing"""
        return self.cipher.encrypt(token.encode()).decode()
    
    def decrypt_token(self, encrypted_token: str) -> str:
        """Decrypt tokens for use"""
        return self.cipher.decrypt(encrypted_token.encode()).decode()

# Environment variable validation
from pydantic import BaseSettings

class Settings(BaseSettings):
    DATABASE_URL: str
    GOOGLE_CLIENT_ID: str
    GOOGLE_CLIENT_SECRET: str
    JWT_SECRET_KEY: str
    ENCRYPTION_KEY: str
    OPENAI_API_KEY: str
    
    class Config:
        env_file = ".env"
        case_sensitive = True
```

#### 6.2.3 API 보안
```python
from fastapi import Security, HTTPException
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from slowapi import Limiter
from slowapi.util import get_remote_address

# Rate limiting
limiter = Limiter(key_func=get_remote_address)

@app.post("/api/chat")
@limiter.limit("30/minute")  # 30 requests per minute per IP
async def chat_endpoint(
    request: Request,
    message: ChatRequest,
    current_user: User = Depends(get_current_user)
):
    # Validate input
    if len(message.message) > 1000:
        raise HTTPException(status_code=400, detail="Message too long")
    
    # Sanitize input
    sanitized_message = sanitize_input(message.message)
    
    # Process request
    ...
```

### 6.3 확장성 요구사항

#### 6.3.1 수평적 확장
```yaml
# Kubernetes deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: calendar-agent-api
spec:
  replicas: 3  # Start with 3 replicas
  selector:
    matchLabels:
      app: calendar-agent-api
  template:
    metadata:
      labels:
        app: calendar-agent-api
    spec:
      containers:
      - name: api
        image: calendar-agent-api:latest
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: app-secrets
              key: database-url
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: calendar-agent-api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: calendar-agent-api
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

#### 6.3.2 데이터베이스 확장
- **읽기 복제본**: 읽기 작업 분산
- **연결 풀링**: PgBouncer 사용
- **파티셔닝**: 날짜 기반 테이블 파티셔닝

```sql
-- Partition events table by date
CREATE TABLE calendar_events_2024_11 PARTITION OF calendar_events
    FOR VALUES FROM ('2024-11-01') TO ('2024-12-01');

CREATE TABLE calendar_events_2024_12 PARTITION OF calendar_events
    FOR VALUES FROM ('2024-12-01') TO ('2025-01-01');
```

### 6.4 가용성 요구사항

#### 6.4.1 목표
- **Uptime**: 99.9% (연간 8.76시간 다운타임)
- **RPO (Recovery Point Objective)**: 1시간
- **RTO (Recovery Time Objective)**: 30분

#### 6.4.2 백업 전략
```yaml
# Database backup CronJob
apiVersion: batch/v1
kind: CronJob
metadata:
  name: postgres-backup
spec:
  schedule: "0 */6 * * *"  # Every 6 hours
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: backup
            image: postgres:15
            command:
            - /bin/sh
            - -c
            - pg_dump $DATABASE_URL | gzip > /backup/db_$(date +%Y%m%d_%H%M%S).sql.gz
            volumeMounts:
            - name: backup-volume
              mountPath: /backup
```

### 6.5 모니터링 및 로깅

#### 6.5.1 로깅 전략
```python
import logging
from pythonjsonlogger import jsonlogger

# Structured logging
logger = logging.getLogger()

logHandler = logging.StreamHandler()
formatter = jsonlogger.JsonFormatter(
    fmt='%(asctime)s %(name)s %(levelname)s %(message)s'
)
logHandler.setFormatter(formatter)
logger.addHandler(logHandler)
logger.setLevel(logging.INFO)

# Usage
logger.info("Event created", extra={
    "user_id": user.id,
    "event_id": event.id,
    "action": "create_event",
    "duration_ms": 150
})
```

#### 6.5.2 모니터링 메트릭
```python
from prometheus_client import Counter, Histogram, Gauge

# Define metrics
api_requests_total = Counter(
    'api_requests_total',
    'Total API requests',
    ['method', 'endpoint', 'status']
)

api_request_duration = Histogram(
    'api_request_duration_seconds',
    'API request duration',
    ['method', 'endpoint']
)

active_users = Gauge(
    'active_users',
    'Number of active users'
)

agent_processing_time = Histogram(
    'agent_processing_time_seconds',
    'Agent processing time',
    ['intent']
)

# Middleware for metrics collection
@app.middleware("http")
async def metrics_middleware(request: Request, call_next):
    start_time = time.time()
    
    response = await call_next(request)
    
    duration = time.time() - start_time
    
    api_requests_total.labels(
        method=request.method,
        endpoint=request.url.path,
        status=response.status_code
    ).inc()
    
    api_request_duration.labels(
        method=request.method,
        endpoint=request.url.path
    ).observe(duration)
    
    return response
```

#### 6.5.3 알림 규칙
```yaml
# Prometheus alerting rules
groups:
- name: calendar_agent_alerts
  rules:
  - alert: HighErrorRate
    expr: rate(api_requests_total{status=~"5.."}[5m]) > 0.05
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "High error rate detected"
      description: "Error rate is {{ $value }} requests/second"
  
  - alert: SlowAPIResponse
    expr: histogram_quantile(0.95, api_request_duration_seconds) > 1.0
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "Slow API responses"
      description: "95th percentile response time is {{ $value }}s"
  
  - alert: DatabaseConnectionPoolExhausted
    expr: pg_stat_activity_count > 90
    for: 2m
    labels:
      severity: critical
    annotations:
      summary: "Database connection pool near exhaustion"
```

### 6.6 테스트 요구사항

#### 6.6.1 단위 테스트
```python
import pytest
from datetime import datetime, timedelta

class TestCalendarService:
    @pytest.fixture
    def calendar_service(self, mock_user):
        return CalendarService(mock_user)
    
    @pytest.mark.asyncio
    async def test_create_event_success(self, calendar_service):
        """Test successful event creation"""
        event_data = {
            "title": "Test Meeting",
            "startTime": "2024-11-01T15:00:00+09:00",
            "endTime": "2024-11-01T16:00:00+09:00"
        }
        
        result = await calendar_service.create_event(event_data)
        
        assert result["id"] is not None
        assert result["summary"] == "Test Meeting"
    
    @pytest.mark.asyncio
    async def test_create_event_invalid_time_range(self, calendar_service):
        """Test event creation with invalid time range"""
        event_data = {
            "title": "Test Meeting",
            "startTime": "2024-11-01T16:00:00+09:00",
            "endTime": "2024-11-01T15:00:00+09:00"  # End before start
        }
        
        with pytest.raises(ValidationError):
            await calendar_service.create_event(event_data)

class TestCalendarAgent:
    @pytest.fixture
    def agent(self, mock_user, mock_db):
        return CalendarAgent(mock_user, mock_db)
    
    @pytest.mark.asyncio
    async def test_parse_simple_request(self, agent):
        """Test parsing simple calendar request"""
        message = "내일 오후 3시에 팀 미팅"
        
        result = await agent.process_message(message)
        
        assert result["action"]["type"] == "create_event"
        assert "팀 미팅" in result["action"]["event"]["title"]
    
    @pytest.mark.asyncio
    async def test_handle_ambiguous_request(self, agent):
        """Test handling ambiguous request"""
        message = "미팅 잡아줘"  # Missing date and time
        
        result = await agent.process_message(message)
        
        assert result["action"]["confirmation"]["required"] is True
        assert "날짜" in result["response"] or "시간" in result["response"]
```

#### 6.6.2 통합 테스트
```python
from fastapi.testclient import TestClient

class TestAPIIntegration:
    @pytest.fixture
    def client(self):
        return TestClient(app)
    
    @pytest.fixture
    def auth_headers(self, test_user):
        token = create_access_token(test_user.id)
        return {"Authorization": f"Bearer {token}"}
    
    def test_create_event_flow(self, client, auth_headers):
        """Test complete event creation flow"""
        # Send chat message
        response = client.post(
            "/api/chat",
            json={
                "message": "내일 오후 3시에 팀 미팅",
                "timezone": "Asia/Seoul"
            },
            headers=auth_headers
        )
        
        assert response.status_code == 200
        data = response.json()
        assert data["action"]["type"] == "create_event"
        
        conversation_id = data["conversationId"]
        
        # Confirm event creation
        response = client.post(
            "/api/chat",
            json={
                "message": "네, 생성해주세요",
                "conversationId": conversation_id,
                "timezone": "Asia/Seoul"
            },
            headers=auth_headers
        )
        
        assert response.status_code == 200
        
        # Verify event in calendar
        response = client.get(
            "/api/calendar/events",
            params={
                "startDate": "2024-11-01",
                "endDate": "2024-11-30"
            },
            headers=auth_headers
        )
        
        assert response.status_code == 200
        events = response.json()["events"]
        assert any("팀 미팅" in event["title"] for event in events)
```

#### 6.6.3 E2E 테스트
```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

class TestE2E:
    @pytest.fixture
    def driver(self):
        driver = webdriver.Chrome()
        yield driver
        driver.quit()
    
    def test_login_and_create_event(self, driver):
        """Test complete user flow: login and create event"""
        # Navigate to app
        driver.get("http://localhost:3000")
        
        # Click Google login
        login_button = WebDriverWait(driver, 10).until(
            EC.element_to_be_clickable((By.ID, "google-login-button"))
        )
        login_button.click()
        
        # Handle Google OAuth (mock in test environment)
        # ...
        
        # Wait for dashboard
        WebDriverWait(driver, 10).until(
            EC.presence_of_element_located((By.ID, "dashboard"))
        )
        
        # Navigate to chat
        chat_button = driver.find_element(By.ID, "chat-nav-item")
        chat_button.click()
        
        # Type message
        input_field = driver.find_element(By.ID, "chat-input")
        input_field.send_keys("내일 오후 3시에 팀 미팅")
        
        # Send message
        send_button = driver.find_element(By.ID, "send-button")
        send_button.click()
        
        # Wait for response
        WebDriverWait(driver, 10).until(
            EC.presence_of_element_located((By.CLASS_NAME, "agent-response"))
        )
        
        # Verify event preview
        event_preview = driver.find_element(By.CLASS_NAME, "event-preview")
        assert "팀 미팅" in event_preview.text
```

#### 6.6.4 테스트 커버리지 목표
- **Unit Tests**: 80% 이상 코드 커버리지
- **Integration Tests**: 주요 API 엔드포인트 100% 커버
- **E2E Tests**: 핵심 사용자 플로우 커버

---

## 7. 배포 및 운영

### 7.1 배포 아키텍처

```yaml
# docker-compose.yml for local development
version: '3.8'

services:
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      - REACT_APP_API_URL=http://localhost:8000
    depends_on:
      - api
  
  api:
    build: ./backend
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://user:pass@postgres:5432/calendar_agent
      - REDIS_URL=redis://redis:6379
    depends_on:
      - postgres
      - redis
    volumes:
      - ./backend:/app
  
  postgres:
    image: postgres:15
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
      - POSTGRES_DB=calendar_agent
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
  
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
  
  prometheus:
    image: prom/prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"
  
  grafana:
    image: grafana/grafana
    ports:
      - "3001:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin

volumes:
  postgres_data:
```

### 7.2 CI/CD 파이프라인

```yaml
# .github/workflows/main.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.11'
    
    - name: Install dependencies
      run: |
        pip install -r backend/requirements.txt
        pip install pytest pytest-cov
    
    - name: Run tests
      run: |
        cd backend
        pytest --cov=. --cov-report=xml
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3
  
  build:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Build Docker images
      run: |
        docker build -t calendar-agent-api:latest ./backend
        docker build -t calendar-agent-frontend:latest ./frontend
    
    - name: Push to registry
      run: |
        echo ${{ secrets.DOCKER_PASSWORD }} | docker login -u ${{ secrets.DOCKER_USERNAME }} --password-stdin
        docker push calendar-agent-api:latest
        docker push calendar-agent-frontend:latest
  
  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
    - name: Deploy to Kubernetes
      run: |
        kubectl apply -f k8s/
        kubectl rollout status deployment/calendar-agent-api
```

### 7.3 환경 설정

```bash
# .env.example
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/calendar_agent
DATABASE_POOL_SIZE=20
DATABASE_MAX_OVERFLOW=10

# Redis
REDIS_URL=redis://localhost:6379
REDIS_MAX_CONNECTIONS=50

# Google OAuth
GOOGLE_CLIENT_ID=your_client_id
GOOGLE_CLIENT_SECRET=your_client_secret
GOOGLE_REDIRECT_URI=http://localhost:3000/auth/callback

# JWT
JWT_SECRET_KEY=your_secret_key_here
JWT_ALGORITHM=HS256
JWT_ACCESS_TOKEN_EXPIRE_MINUTES=60
JWT_REFRESH_TOKEN_EXPIRE_DAYS=30

# Encryption
ENCRYPTION_KEY=your_encryption_key_here

# OpenAI
OPENAI_API_KEY=your_openai_api_key
OPENAI_MODEL=gpt-4

# Application
APP_ENV=production
LOG_LEVEL=INFO
ALLOWED_ORIGINS=http://localhost:3000,https://yourdomain.com

# Monitoring
SENTRY_DSN=your_sentry_dsn
PROMETHEUS_PORT=9090
```

---

## 8. 성공 기준

### 8.1 기술적 성공 기준
- [ ] 모든 API 엔드포인트 정상 작동
- [ ] Agent가 90% 이상의 간단한 요청 정확히 처리
- [ ] 95%의 API 요청이 200ms 이내 응답
- [ ] 99.9% 가동률 달성
- [ ] 단위 테스트 커버리지 80% 이상

### 8.2 비즈니스 성공 기준
- [ ] 사용자가 3번의 클릭/입력 이내 일정 생성
- [ ] 사용자 만족도 4.0/5.0 이상
- [ ] 일정 생성 성공률 95% 이상
- [ ] 월간 활성 사용자(MAU) 목표 달성

### 8.3 사용성 성공 기준
- [ ] 신규 사용자가 5분 이내 첫 일정 생성
- [ ] 모바일 반응형 디자인 완벽 지원
- [ ] WCAG 2.1 AA 접근성 기준 충족
- [ ] 브라우저 호환성 (Chrome, Firefox, Safari, Edge)

---

## 9. 제약사항 및 가정

### 9.1 기술적 제약사항
- Google Calendar API 할당량 제한 (사용자당 일일 10,000 요청)
- OpenAI API 비용 및 rate limit
- 무료 티어 사용 시 리소스 제한

### 9.2 비즈니스 제약사항
- Google Workspace 사용자만 대상 (초기)
- 한국어 및 영어만 지원 (초기)
- 개인 캘린더만 지원 (공유 캘린더 미지원)

### 9.3 가정사항
- 사용자가 Google 계정을 보유
- 사용자가 Google Calendar 사용 중
- 안정적인 인터넷 연결
- 최신 브라우저 사용

---

## 10. 향후 개선 사항

### 10.1 Phase 2 기능
- 다중 캘린더 지원 (개인, 업무, 팀)
- 캘린더 공유 및 협업 기능
- 이메일/슬랙 통합
- 스마트 일정 추천
- 회의실 예약 통합

### 10.2 Phase 3 기능
- 음성 입력 지원
- 모바일 앱 (iOS, Android)
- 다국어 지원 확대
- 고급 분석 및 인사이트
- 타임존 자동 조정

### 10.3 기술 개선
- GraphQL API 도입
- WebSocket을 통한 실시간 업데이트
- 머신러닝 기반 일정 패턴 학습
- 오프라인 모드 지원

---

## 11. 용어 정의

| 용어 | 정의 |
|-----|------|
| **Agent** | 자연어를 이해하고 캘린더 작업을 수행하는 AI 시스템 |
| **Event** | Google Calendar의 일정/이벤트 |
| **Conversation** | 사용자와 Agent 간의 대화 세션 |
| **Intent** | 사용자의 의도 (생성, 수정, 삭제, 조회 등) |
| **Entity** | 날짜, 시간, 장소 등 추출된 정보 |
| **OAuth** | Google 계정 인증을 위한 표준 프로토콜 |
| **JWT** | JSON Web Token, 사용자 인증 토큰 |

---

## 12. 참고 문서

### 12.1 외부 API 문서
- [Google Calendar API](https://developers.google.com/calendar/api/guides/overview)
- [Google OAuth 2.0](https://developers.google.com/identity/protocols/oauth2)
- [OpenAI API](https://platform.openai.com/docs)
- [LangChain Documentation](https://python.langchain.com/docs/get_started/introduction)

### 12.2 기술 문서
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [React Documentation](https://react.dev/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Redis Documentation](https://redis.io/docs/)

---

## 부록 A: API 전체 명세

### A.1 전체 엔드포인트 목록

| 메서드 | 경로 | 설명 | 인증 필요 |
|--------|------|------|----------|
| POST | /api/auth/login | Google OAuth 로그인 | No |
| POST | /api/auth/refresh | 토큰 갱신 | No |
| POST | /api/auth/logout | 로그아웃 | Yes |
| POST | /api/chat | 메시지 전송 | Yes |
| GET | /api/chat/history/:id | 대화 내역 조회 | Yes |
| GET | /api/calendar/events | 이벤트 목록 조회 | Yes |
| POST | /api/calendar/events | 이벤트 생성 | Yes |
| GET | /api/calendar/events/:id | 이벤트 상세 조회 | Yes |
| PATCH | /api/calendar/events/:id | 이벤트 수정 | Yes |
| DELETE | /api/calendar/events/:id | 이벤트 삭제 | Yes |
| POST | /api/calendar/sync | 캘린더 동기화 | Yes |
| GET | /api/users/me | 현재 사용자 정보 | Yes |
| PATCH | /api/users/me/settings | 사용자 설정 수정 | Yes |

### A.2 에러 코드

| 코드 | 메시지 | 설명 |
|------|--------|------|
| 400 | BAD_REQUEST | 잘못된 요청 형식 |
| 401 | UNAUTHORIZED | 인증 실패 |
| 403 | FORBIDDEN | 권한 없음 |
| 404 | NOT_FOUND | 리소스를 찾을 수 없음 |
| 422 | UNPROCESSABLE_ENTITY | 요청은 유효하나 처리 불가 |
| 429 | TOO_MANY_REQUESTS | Rate limit 초과 |
| 500 | INTERNAL_SERVER_ERROR | 서버 내부 오류 |
| 503 | SERVICE_UNAVAILABLE | 서비스 일시 중단 |

---

## 부록 B: 데이터베이스 ERD

```mermaid
erDiagram
    USERS ||--o{ CALENDAR_EVENTS : creates
    USERS ||--o{ CONVERSATIONS : has
    CONVERSATIONS ||--o{ MESSAGES : contains
    CONVERSATIONS ||--o{ CALENDAR_EVENTS : generates
    
    USERS {
        string id PK
        string google_id UK
        string email UK
        string name
        string picture
        string access_token
        string refresh_token
        json settings
        timestamp created_at
        timestamp updated_at
        timestamp last_login
    }
    
    CALENDAR_EVENTS {
        string id PK
        string user_id FK
        string google_event_id UK
        string title
        text description
        string location
        timestamp start_time
        timestamp end_time
        string timezone
        json attendees
        json reminders
        json recurrence
        string created_by
        string conversation_id FK
        timestamp created_at
        timestamp updated_at
        timestamp synced_at
    }
    
    CONVERSATIONS {
        string id PK
        string user_id FK
        string title
        string status
        json context
        int message_count
        timestamp created_at
        timestamp updated_at
    }
    
    MESSAGES {
        string id PK
        string conversation_id FK
        string role
        text content
        json metadata
        int tokens_used
        timestamp created_at
    }
```

---

## 계약 승인

이 서비스 계약서는 Google Calendar Creation Agent Application의 개발 및 배포를 위한 완전한 사양을 정의합니다.

**계약 일자**: 2024-10-29

**버전**: 1.0

**승인 필요 사항**:
- [ ] 서비스 개요 및 목표
- [ ] 아키텍처 설계
- [ ] Frontend 사양
- [ ] Backend 사양
- [ ] AI Agent 사양
- [ ] 비기능적 요구사항
- [ ] 배포 및 운영 계획

---

**문서 끝**
