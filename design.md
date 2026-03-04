# AI Data Analysis Platform Website Layer - Design Document

## Overview

### Purpose

The AI Data Analysis Platform Website Layer serves as the user-facing interface for an intelligent data analysis system. This layer provides a web-based interface where users can upload datasets, ask natural language questions about their data, and receive AI-generated insights with visualizations. The website layer acts as an intermediary between end users and the Agentic_Core backend, which handles the actual AI processing and data analysis.

### System Context

The website layer consists of two primary components:

1. **Frontend Application**: A React-based (Next.js) single-page application that provides the user interface
2. **Website API**: A FastAPI backend that handles authentication, data persistence, and communication with the Agentic_Core

The Agentic_Core is treated as a black box microservice that accepts analysis requests and returns streaming results. The website layer is responsible for:
- User authentication and authorization
- Data source management and file uploads
- Query history and result persistence
- Real-time streaming of analysis results
- Feedback collection and user preferences
- PII detection warnings and data privacy

### Key Design Principles

1. **Separation of Concerns**: Clear boundaries between frontend, website API, and agentic core
2. **Real-time Responsiveness**: Streaming results via Server-Sent Events (SSE) for immediate feedback
3. **Security First**: JWT-based authentication, input validation, rate limiting, and PII detection
4. **Scalability**: Stateless API design, efficient database indexing, and cloud storage for files
5. **User Experience**: Intuitive interface, progressive disclosure, and responsive design


## Architecture

### System Architecture Overview

```mermaid
graph TB
    User[User Browser]
    Frontend[Next.js Frontend<br/>React + Tailwind + shadcn/ui]
    WebAPI[Website API<br/>FastAPI Python]
    DB[(PostgreSQL<br/>Database)]
    S3[S3/Object Storage<br/>File Storage]
    AgenticCore[Agentic_Core<br/>Black Box Microservice]
    
    User -->|HTTPS| Frontend
    Frontend -->|REST API + SSE| WebAPI
    WebAPI -->|SQL| DB
    WebAPI -->|Upload/Download| S3
    WebAPI -->|Internal API| AgenticCore
    AgenticCore -.->|Streaming Response| WebAPI
    WebAPI -.->|SSE Stream| Frontend
    
    style AgenticCore fill:#333,stroke:#666,color:#fff
    style Frontend fill:#61dafb,stroke:#333
    style WebAPI fill:#009688,stroke:#333
    style DB fill:#336791,stroke:#333,color:#fff
    style S3 fill:#ff9900,stroke:#333
```

### Technology Stack

#### Frontend Stack
- **Framework**: Next.js 14+ (React 18+)
  - Server-side rendering for SEO and initial load performance
  - App Router for modern routing patterns
  - API routes for BFF (Backend for Frontend) patterns if needed
- **Styling**: Tailwind CSS 3+
  - Utility-first CSS for rapid development
  - Responsive design out of the box
- **Component Library**: shadcn/ui
  - Accessible, customizable components
  - Built on Radix UI primitives
- **State Management**: Zustand
  - Lightweight, simple API
  - Better TypeScript support than Redux
  - Minimal boilerplate
- **Data Fetching**: TanStack Query (React Query)
  - Caching and synchronization
  - Automatic refetching
  - Optimistic updates
- **Visualization**: Plotly.js
  - Interactive charts and graphs
  - Support for JSON-based chart definitions
  - PNG/SVG export capabilities
- **Real-time**: EventSource API (SSE)
  - Native browser support
  - Automatic reconnection
  - Simple implementation

#### Backend Stack
- **Framework**: FastAPI (Python 3.11+)
  - High performance (async/await)
  - Automatic OpenAPI documentation
  - Built-in validation with Pydantic
  - Native async support for streaming
- **Database ORM**: SQLAlchemy 2.0+
  - Async support
  - Type-safe queries
  - Migration support via Alembic
- **Authentication**: python-jose + passlib
  - JWT token generation and validation
  - Secure password hashing (bcrypt)
- **File Storage**: boto3 (AWS SDK)
  - S3-compatible object storage
  - Presigned URLs for secure uploads
- **Validation**: Pydantic v2
  - Request/response validation
  - Type safety
  - Automatic serialization
- **ASGI Server**: Uvicorn
  - High-performance async server
  - WebSocket and SSE support

#### Infrastructure
- **Database**: PostgreSQL 15+
  - JSONB support for flexible data
  - Full-text search capabilities
  - Robust indexing
- **Object Storage**: AWS S3 or compatible
  - Scalable file storage
  - CDN integration
- **Caching**: Redis (optional, for rate limiting and sessions)
  - Fast in-memory storage
  - Pub/sub for real-time features


### Component Architecture

#### Frontend Component Hierarchy

```
App (Next.js Layout)
├── AuthProvider (Authentication Context)
├── ThemeProvider (Dark/Light Mode)
└── QueryClientProvider (React Query)
    ├── PublicLayout
    │   ├── LandingPage
    │   ├── LoginPage
    │   └── SignupPage
    └── AuthenticatedLayout
        ├── Header
        │   ├── Logo
        │   ├── Navigation
        │   └── UserMenu
        ├── Sidebar (Optional)
        │   ├── DataSourcesList
        │   └── RecentQueries
        └── MainContent
            ├── DashboardPage
            │   ├── WelcomeCard
            │   ├── QuickActions
            │   └── RecentActivity
            ├── QueryPage
            │   ├── DataSourceSelector
            │   ├── QueryInput
            │   ├── StreamingResults
            │   │   ├── ThinkingIndicator
            │   │   ├── TextResponse
            │   │   └── VisualizationRenderer
            │   └── FeedbackPanel
            ├── DataSourcesPage
            │   ├── DataSourceList
            │   ├── AddDataSourceModal
            │   └── FileUploadZone
            ├── HistoryPage
            │   ├── QueryHistoryList
            │   ├── FilterControls
            │   └── ResultDetailModal
            ├── SettingsPage
            │   ├── ProfileSettings
            │   ├── APIKeyManagement
            │   └── PreferencesForm
            └── AdminPage (Admin Only)
                ├── UserManagement
                └── SystemMetrics
```

#### Backend Service Architecture

```
FastAPI Application
├── main.py (Application Entry)
├── api/
│   ├── routes/
│   │   ├── auth.py (Login, Signup, Token Refresh)
│   │   ├── queries.py (Submit Query, Stream Results)
│   │   ├── datasources.py (CRUD Operations)
│   │   ├── history.py (Query History)
│   │   ├── feedback.py (Submit Feedback)
│   │   ├── files.py (Upload, Download)
│   │   └── users.py (Profile, Preferences)
│   └── dependencies.py (Auth, DB Session)
├── core/
│   ├── config.py (Settings)
│   ├── security.py (JWT, Password Hashing)
│   └── agentic_client.py (Agentic_Core Communication)
├── models/
│   ├── user.py (SQLAlchemy Models)
│   ├── query.py
│   ├── datasource.py
│   └── feedback.py
├── schemas/
│   ├── user.py (Pydantic Schemas)
│   ├── query.py
│   ├── datasource.py
│   └── response.py
├── services/
│   ├── auth_service.py (Business Logic)
│   ├── query_service.py
│   ├── datasource_service.py
│   └── file_service.py
└── middleware/
    ├── rate_limit.py
    ├── cors.py
    └── error_handler.py
```


## Components and Interfaces

### Frontend Routes and Pages

| Route | Component | Purpose | Auth Required |
|-------|-----------|---------|---------------|
| `/` | LandingPage | Marketing page with feature overview | No |
| `/login` | LoginPage | User authentication | No |
| `/signup` | SignupPage | User registration | No |
| `/dashboard` | DashboardPage | Main user dashboard with overview | Yes |
| `/query` | QueryPage | Interactive query interface with streaming | Yes |
| `/datasources` | DataSourcesPage | Manage data connections and uploads | Yes |
| `/history` | HistoryPage | View past queries and results | Yes |
| `/settings` | SettingsPage | User preferences and API keys | Yes |
| `/admin` | AdminPage | System administration | Yes (Admin) |

### Key Frontend Components

#### QueryInput Component
```typescript
interface QueryInputProps {
  onSubmit: (query: string, dataSourceId: string) => void;
  isStreaming: boolean;
  selectedDataSource?: DataSource;
}

// Features:
// - Multi-line text input with auto-resize
// - Data source selector dropdown
// - Submit button with loading state
// - Character count indicator
// - Example queries suggestions
```

#### StreamingResults Component
```typescript
interface StreamingResultsProps {
  queryId: string;
  onComplete: (result: QueryResult) => void;
  onError: (error: Error) => void;
}

// Features:
// - SSE connection management
// - Progressive text rendering
// - Visualization rendering (Plotly JSON)
// - Thinking indicator animation
// - Error handling and retry
// - Export options (PNG, SVG, JSON)
```

#### VisualizationRenderer Component
```typescript
interface VisualizationRendererProps {
  plotlyJson?: PlotlyChart;
  imageUrl?: string;
  imageFormat?: 'png' | 'svg';
  title?: string;
}

// Features:
// - Plotly.js integration for JSON charts
// - Image rendering for PNG/SVG
// - Interactive controls (zoom, pan)
// - Download/export functionality
// - Responsive sizing
```

#### DataSourceSelector Component
```typescript
interface DataSourceSelectorProps {
  dataSources: DataSource[];
  selectedId?: string;
  onChange: (dataSourceId: string) => void;
  onAdd: () => void;
}

// Features:
// - Dropdown with search
// - Data source type icons
// - Connection status indicators
// - Quick add button
```

#### FeedbackPanel Component
```typescript
interface FeedbackPanelProps {
  resultId: string;
  onSubmit: (feedback: Feedback) => void;
}

// Features:
// - Star rating (1-5)
// - Text comment field
// - Submit button
// - Thank you confirmation
```


### Backend API Endpoints

#### Authentication Endpoints

| Method | Path | Request Body | Response | Description |
|--------|------|--------------|----------|-------------|
| POST | `/api/v1/auth/signup` | `{email, password, name}` | `{user, access_token, refresh_token}` | Create new user account |
| POST | `/api/v1/auth/login` | `{email, password}` | `{access_token, refresh_token, user}` | Authenticate user |
| POST | `/api/v1/auth/refresh` | `{refresh_token}` | `{access_token}` | Refresh access token |
| POST | `/api/v1/auth/logout` | - | `{message}` | Invalidate refresh token |
| GET | `/api/v1/auth/me` | - | `{user}` | Get current user info |

**Request/Response Schemas:**

```python
# Signup Request
class SignupRequest(BaseModel):
    email: EmailStr
    password: str = Field(min_length=8)
    name: str = Field(min_length=1, max_length=100)

# Login Request
class LoginRequest(BaseModel):
    email: EmailStr
    password: str

# Auth Response
class AuthResponse(BaseModel):
    access_token: str
    refresh_token: str
    token_type: str = "bearer"
    user: UserResponse

# User Response
class UserResponse(BaseModel):
    id: UUID
    email: str
    name: str
    role: str
    created_at: datetime
```

#### Query Endpoints

| Method | Path | Request Body | Response | Description |
|--------|------|--------------|----------|-------------|
| POST | `/api/v1/queries` | `{query_text, datasource_id}` | `{query_id, status}` | Submit new query |
| GET | `/api/v1/queries/{query_id}/stream` | - | SSE Stream | Stream query results |
| GET | `/api/v1/queries/{query_id}` | - | `{query, result}` | Get query details |
| GET | `/api/v1/queries` | Query params | `{queries[], total, page}` | List user queries |
| DELETE | `/api/v1/queries/{query_id}` | - | `{message}` | Delete query |

**Request/Response Schemas:**

```python
# Submit Query Request
class QueryRequest(BaseModel):
    query_text: str = Field(min_length=1, max_length=5000)
    datasource_id: UUID
    context: Optional[Dict[str, Any]] = None

# Query Response
class QueryResponse(BaseModel):
    id: UUID
    user_id: UUID
    query_text: str
    datasource_id: UUID
    status: str  # pending, processing, completed, failed
    created_at: datetime
    completed_at: Optional[datetime]

# Query Result Response
class QueryResultResponse(BaseModel):
    id: UUID
    query_id: UUID
    text_response: Optional[str]
    visualization: Optional[VisualizationData]
    metadata: Optional[Dict[str, Any]]
    created_at: datetime

# Visualization Data
class VisualizationData(BaseModel):
    type: str  # plotly_json, png, svg
    data: Union[Dict[str, Any], str]  # JSON or base64/URL
    title: Optional[str]
```

**SSE Stream Format:**

```json
// Event: thinking
{"type": "thinking", "message": "Analyzing your data..."}

// Event: text_chunk
{"type": "text_chunk", "content": "Based on the data, "}

// Event: visualization
{"type": "visualization", "data": {"plotly_json": {...}}}

// Event: complete
{"type": "complete", "result_id": "uuid"}

// Event: error
{"type": "error", "message": "Error description"}
```


#### Data Source Endpoints

| Method | Path | Request Body | Response | Description |
|--------|------|--------------|----------|-------------|
| POST | `/api/v1/datasources` | `{name, type, config}` | `{datasource}` | Create data source |
| GET | `/api/v1/datasources` | - | `{datasources[]}` | List user data sources |
| GET | `/api/v1/datasources/{id}` | - | `{datasource}` | Get data source details |
| PUT | `/api/v1/datasources/{id}` | `{name, config}` | `{datasource}` | Update data source |
| DELETE | `/api/v1/datasources/{id}` | - | `{message}` | Delete data source |
| POST | `/api/v1/datasources/{id}/test` | - | `{status, message}` | Test connection |

**Request/Response Schemas:**

```python
# Data Source Request
class DataSourceRequest(BaseModel):
    name: str = Field(min_length=1, max_length=200)
    type: str  # csv_upload, database, api
    config: Dict[str, Any]  # Type-specific configuration

# Data Source Response
class DataSourceResponse(BaseModel):
    id: UUID
    user_id: UUID
    name: str
    type: str
    status: str  # active, error, testing
    created_at: datetime
    updated_at: datetime
    metadata: Optional[Dict[str, Any]]
```

#### File Upload Endpoints

| Method | Path | Request Body | Response | Description |
|--------|------|--------------|----------|-------------|
| POST | `/api/v1/files/upload` | Multipart form | `{file_id, datasource_id}` | Upload CSV/Excel file |
| GET | `/api/v1/files/{file_id}` | - | `{file_info}` | Get file metadata |
| GET | `/api/v1/files/{file_id}/download` | - | File stream | Download file |
| DELETE | `/api/v1/files/{file_id}` | - | `{message}` | Delete file |
| POST | `/api/v1/files/{file_id}/preview` | - | `{rows[], columns[]}` | Preview file data |

**Request/Response Schemas:**

```python
# File Upload Response
class FileUploadResponse(BaseModel):
    file_id: UUID
    datasource_id: UUID
    filename: str
    file_size: int
    mime_type: str
    upload_date: datetime
    pii_detected: bool
    pii_warnings: Optional[List[str]]

# File Info Response
class FileInfoResponse(BaseModel):
    id: UUID
    user_id: UUID
    filename: str
    file_size: int
    s3_key: str
    upload_date: datetime
    row_count: Optional[int]
    column_count: Optional[int]
```

#### Feedback Endpoints

| Method | Path | Request Body | Response | Description |
|--------|------|--------------|----------|-------------|
| POST | `/api/v1/feedback` | `{result_id, rating, comment}` | `{feedback}` | Submit feedback |
| GET | `/api/v1/feedback` | Query params | `{feedback[], total}` | List user feedback |
| GET | `/api/v1/feedback/{id}` | - | `{feedback}` | Get feedback details |

**Request/Response Schemas:**

```python
# Feedback Request
class FeedbackRequest(BaseModel):
    result_id: UUID
    rating: int = Field(ge=1, le=5)
    comment: Optional[str] = Field(max_length=2000)

# Feedback Response
class FeedbackResponse(BaseModel):
    id: UUID
    result_id: UUID
    user_id: UUID
    rating: int
    comment: Optional[str]
    created_at: datetime
```


#### User & Settings Endpoints

| Method | Path | Request Body | Response | Description |
|--------|------|--------------|----------|-------------|
| GET | `/api/v1/users/profile` | - | `{user}` | Get user profile |
| PUT | `/api/v1/users/profile` | `{name, email}` | `{user}` | Update profile |
| PUT | `/api/v1/users/password` | `{old_password, new_password}` | `{message}` | Change password |
| GET | `/api/v1/users/preferences` | - | `{preferences}` | Get preferences |
| PUT | `/api/v1/users/preferences` | `{theme, default_viz}` | `{preferences}` | Update preferences |
| POST | `/api/v1/users/api-keys` | `{name}` | `{api_key}` | Generate API key |
| GET | `/api/v1/users/api-keys` | - | `{api_keys[]}` | List API keys |
| DELETE | `/api/v1/users/api-keys/{id}` | - | `{message}` | Revoke API key |

**Request/Response Schemas:**

```python
# User Preferences
class UserPreferencesRequest(BaseModel):
    theme: Optional[str] = Field(pattern="^(light|dark|auto)$")
    default_viz_type: Optional[str]
    notifications_enabled: Optional[bool]

class UserPreferencesResponse(BaseModel):
    id: UUID
    user_id: UUID
    theme: str
    default_viz_type: Optional[str]
    notifications_enabled: bool
    updated_at: datetime

# API Key
class APIKeyResponse(BaseModel):
    id: UUID
    user_id: UUID
    name: str
    key_prefix: str  # First 8 chars for identification
    created_at: datetime
    last_used_at: Optional[datetime]
    revoked_at: Optional[datetime]
```

#### Admin Endpoints (Admin Role Only)

| Method | Path | Request Body | Response | Description |
|--------|------|--------------|----------|-------------|
| GET | `/api/v1/admin/users` | Query params | `{users[], total}` | List all users |
| GET | `/api/v1/admin/users/{id}` | - | `{user, stats}` | Get user details |
| PUT | `/api/v1/admin/users/{id}/role` | `{role}` | `{user}` | Update user role |
| DELETE | `/api/v1/admin/users/{id}` | - | `{message}` | Delete user |
| GET | `/api/v1/admin/metrics` | - | `{metrics}` | System metrics |

### Agentic_Core Communication Interface

The Website API communicates with Agentic_Core via an internal HTTP API. The Agentic_Core is treated as a black box.

**Internal API Contract:**

```python
# Request to Agentic_Core
POST /internal/analyze
Headers:
  X-API-Key: <internal_service_key>
  Content-Type: application/json

Body:
{
  "query_id": "uuid",
  "query_text": "What is the average sales by region?",
  "datasource": {
    "type": "csv",
    "location": "s3://bucket/file.csv",
    "schema": {...}
  },
  "user_context": {
    "user_id": "uuid",
    "preferences": {...}
  }
}

# Response from Agentic_Core (SSE Stream)
Event: thinking
Data: {"message": "Loading data..."}

Event: progress
Data: {"step": "analyzing", "percent": 50}

Event: text
Data: {"content": "The average sales by region are..."}

Event: visualization
Data: {
  "type": "plotly_json",
  "data": {...plotly chart definition...}
}

Event: complete
Data: {"status": "success"}

Event: error
Data: {"error": "Error message", "code": "ERROR_CODE"}
```

**Agentic Client Service:**

```python
class AgenticCoreClient:
    def __init__(self, base_url: str, api_key: str):
        self.base_url = base_url
        self.api_key = api_key
    
    async def submit_query(
        self,
        query_id: UUID,
        query_text: str,
        datasource: DataSourceConfig,
        user_context: Dict[str, Any]
    ) -> AsyncIterator[AgenticEvent]:
        """
        Submit query to Agentic_Core and yield streaming events.
        
        Yields:
            AgenticEvent objects (thinking, text, visualization, complete, error)
        """
        # Implementation handles SSE connection to Agentic_Core
        pass
```


## Data Models

### Database Schema

#### Entity Relationship Diagram

```mermaid
erDiagram
    users ||--o{ query_history : creates
    users ||--o{ datasources : owns
    users ||--o{ uploaded_files : uploads
    users ||--o{ feedback : submits
    users ||--o{ api_keys : generates
    users ||--o{ user_preferences : has
    
    datasources ||--o{ query_history : uses
    datasources ||--o{ uploaded_files : references
    
    query_history ||--o| results : produces
    results ||--o{ feedback : receives
    
    users {
        uuid id PK
        string email UK
        string password_hash
        string name
        string role
        timestamp created_at
        timestamp updated_at
        boolean is_active
    }
    
    query_history {
        uuid id PK
        uuid user_id FK
        uuid datasource_id FK
        text query_text
        string status
        timestamp created_at
        timestamp completed_at
        jsonb metadata
    }
    
    results {
        uuid id PK
        uuid query_id FK
        text text_response
        jsonb visualization_data
        jsonb metadata
        timestamp created_at
    }
    
    feedback {
        uuid id PK
        uuid result_id FK
        uuid user_id FK
        integer rating
        text comment
        timestamp created_at
    }
    
    datasources {
        uuid id PK
        uuid user_id FK
        string name
        string type
        jsonb connection_params
        string status
        timestamp created_at
        timestamp updated_at
        jsonb metadata
    }
    
    uploaded_files {
        uuid id PK
        uuid user_id FK
        uuid datasource_id FK
        string filename
        bigint file_size
        string s3_key
        string mime_type
        timestamp upload_date
        integer row_count
        integer column_count
        boolean pii_detected
        jsonb pii_warnings
    }
    
    user_preferences {
        uuid id PK
        uuid user_id FK
        string theme
        string default_viz_type
        boolean notifications_enabled
        jsonb custom_settings
        timestamp updated_at
    }
    
    api_keys {
        uuid id PK
        uuid user_id FK
        string name
        string key_hash
        string key_prefix
        timestamp created_at
        timestamp last_used_at
        timestamp revoked_at
    }
```


### Table Definitions

#### users

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    name VARCHAR(100) NOT NULL,
    role VARCHAR(20) NOT NULL DEFAULT 'user',
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT users_email_check CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}$'),
    CONSTRAINT users_role_check CHECK (role IN ('user', 'admin'))
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_created_at ON users(created_at DESC);
```

#### query_history

```sql
CREATE TABLE query_history (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    datasource_id UUID NOT NULL REFERENCES datasources(id) ON DELETE CASCADE,
    query_text TEXT NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'pending',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP WITH TIME ZONE,
    metadata JSONB,
    
    CONSTRAINT query_history_status_check CHECK (
        status IN ('pending', 'processing', 'completed', 'failed', 'cancelled')
    )
);

CREATE INDEX idx_query_history_user_id ON query_history(user_id);
CREATE INDEX idx_query_history_datasource_id ON query_history(datasource_id);
CREATE INDEX idx_query_history_created_at ON query_history(created_at DESC);
CREATE INDEX idx_query_history_status ON query_history(status);
CREATE INDEX idx_query_history_metadata ON query_history USING GIN(metadata);
```

#### results

```sql
CREATE TABLE results (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    query_id UUID NOT NULL REFERENCES query_history(id) ON DELETE CASCADE,
    text_response TEXT,
    visualization_data JSONB,
    metadata JSONB,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT results_query_id_unique UNIQUE(query_id)
);

CREATE INDEX idx_results_query_id ON results(query_id);
CREATE INDEX idx_results_created_at ON results(created_at DESC);
CREATE INDEX idx_results_visualization_data ON results USING GIN(visualization_data);
```

#### feedback

```sql
CREATE TABLE feedback (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    result_id UUID NOT NULL REFERENCES results(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    rating INTEGER NOT NULL,
    comment TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT feedback_rating_check CHECK (rating >= 1 AND rating <= 5)
);

CREATE INDEX idx_feedback_result_id ON feedback(result_id);
CREATE INDEX idx_feedback_user_id ON feedback(user_id);
CREATE INDEX idx_feedback_rating ON feedback(rating);
CREATE INDEX idx_feedback_created_at ON feedback(created_at DESC);
```

#### datasources

```sql
CREATE TABLE datasources (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    name VARCHAR(200) NOT NULL,
    type VARCHAR(50) NOT NULL,
    connection_params JSONB NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'active',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    metadata JSONB,
    
    CONSTRAINT datasources_type_check CHECK (
        type IN ('csv_upload', 'excel_upload', 'database', 'api', 'bigquery', 'snowflake')
    ),
    CONSTRAINT datasources_status_check CHECK (
        status IN ('active', 'error', 'testing', 'inactive')
    )
);

CREATE INDEX idx_datasources_user_id ON datasources(user_id);
CREATE INDEX idx_datasources_type ON datasources(type);
CREATE INDEX idx_datasources_status ON datasources(status);
CREATE INDEX idx_datasources_created_at ON datasources(created_at DESC);
```


#### uploaded_files

```sql
CREATE TABLE uploaded_files (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    datasource_id UUID REFERENCES datasources(id) ON DELETE SET NULL,
    filename VARCHAR(255) NOT NULL,
    file_size BIGINT NOT NULL,
    s3_key VARCHAR(500) NOT NULL UNIQUE,
    mime_type VARCHAR(100) NOT NULL,
    upload_date TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    row_count INTEGER,
    column_count INTEGER,
    pii_detected BOOLEAN DEFAULT false,
    pii_warnings JSONB,
    
    CONSTRAINT uploaded_files_file_size_check CHECK (file_size > 0)
);

CREATE INDEX idx_uploaded_files_user_id ON uploaded_files(user_id);
CREATE INDEX idx_uploaded_files_datasource_id ON uploaded_files(datasource_id);
CREATE INDEX idx_uploaded_files_upload_date ON uploaded_files(upload_date DESC);
CREATE INDEX idx_uploaded_files_s3_key ON uploaded_files(s3_key);
CREATE INDEX idx_uploaded_files_pii_detected ON uploaded_files(pii_detected);
```

#### user_preferences

```sql
CREATE TABLE user_preferences (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    theme VARCHAR(20) DEFAULT 'light',
    default_viz_type VARCHAR(50),
    notifications_enabled BOOLEAN DEFAULT true,
    custom_settings JSONB,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT user_preferences_user_id_unique UNIQUE(user_id),
    CONSTRAINT user_preferences_theme_check CHECK (theme IN ('light', 'dark', 'auto'))
);

CREATE INDEX idx_user_preferences_user_id ON user_preferences(user_id);
```

#### api_keys

```sql
CREATE TABLE api_keys (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    key_hash VARCHAR(255) NOT NULL UNIQUE,
    key_prefix VARCHAR(10) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    last_used_at TIMESTAMP WITH TIME ZONE,
    revoked_at TIMESTAMP WITH TIME ZONE,
    
    CONSTRAINT api_keys_name_length CHECK (LENGTH(name) > 0)
);

CREATE INDEX idx_api_keys_user_id ON api_keys(user_id);
CREATE INDEX idx_api_keys_key_hash ON api_keys(key_hash);
CREATE INDEX idx_api_keys_revoked_at ON api_keys(revoked_at) WHERE revoked_at IS NULL;
```

### Data Model Relationships

**One-to-Many Relationships:**
- `users` → `query_history`: A user can create many queries
- `users` → `datasources`: A user can own many data sources
- `users` → `uploaded_files`: A user can upload many files
- `users` → `feedback`: A user can submit feedback on many results
- `users` → `api_keys`: A user can generate multiple API keys
- `datasources` → `query_history`: A data source can be used in many queries
- `datasources` → `uploaded_files`: A data source can reference multiple files

**One-to-One Relationships:**
- `users` → `user_preferences`: Each user has one preferences record
- `query_history` → `results`: Each query produces one result

**Many-to-One Relationships:**
- `feedback` → `results`: Multiple users can provide feedback on the same result

### Data Integrity Rules

1. **Cascade Deletes:**
   - Deleting a user cascades to all their queries, data sources, files, feedback, and API keys
   - Deleting a query cascades to its result and associated feedback
   - Deleting a data source cascades to queries using it

2. **Soft Deletes:**
   - Users have `is_active` flag for soft deletion
   - API keys have `revoked_at` timestamp for soft revocation

3. **Constraints:**
   - Email must be valid format and unique
   - Ratings must be between 1 and 5
   - File sizes must be positive
   - Status fields use enums for data integrity


### State Management (Frontend)

#### Zustand Store Structure

```typescript
// Auth Store
interface AuthState {
  user: User | null;
  accessToken: string | null;
  refreshToken: string | null;
  isAuthenticated: boolean;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
  refreshAccessToken: () => Promise<void>;
  updateUser: (user: Partial<User>) => void;
}

// Query Store
interface QueryState {
  activeQuery: Query | null;
  streamingStatus: 'idle' | 'connecting' | 'streaming' | 'complete' | 'error';
  streamedContent: StreamChunk[];
  submitQuery: (text: string, datasourceId: string) => Promise<void>;
  clearQuery: () => void;
  addStreamChunk: (chunk: StreamChunk) => void;
}

// DataSource Store
interface DataSourceState {
  dataSources: DataSource[];
  selectedDataSource: DataSource | null;
  isLoading: boolean;
  fetchDataSources: () => Promise<void>;
  selectDataSource: (id: string) => void;
  addDataSource: (ds: DataSource) => void;
  removeDataSource: (id: string) => void;
}

// UI Store
interface UIState {
  theme: 'light' | 'dark' | 'auto';
  sidebarOpen: boolean;
  notifications: Notification[];
  setTheme: (theme: string) => void;
  toggleSidebar: () => void;
  addNotification: (notification: Notification) => void;
  removeNotification: (id: string) => void;
}
```

#### React Query Cache Keys

```typescript
// Query key factory
const queryKeys = {
  auth: {
    me: ['auth', 'me'] as const,
  },
  queries: {
    all: ['queries'] as const,
    list: (filters: QueryFilters) => ['queries', 'list', filters] as const,
    detail: (id: string) => ['queries', 'detail', id] as const,
  },
  dataSources: {
    all: ['datasources'] as const,
    list: () => ['datasources', 'list'] as const,
    detail: (id: string) => ['datasources', 'detail', id] as const,
  },
  history: {
    all: ['history'] as const,
    list: (page: number) => ['history', 'list', page] as const,
  },
  feedback: {
    all: ['feedback'] as const,
    byResult: (resultId: string) => ['feedback', 'result', resultId] as const,
  },
  preferences: {
    user: () => ['preferences', 'user'] as const,
  },
};
```


## Data Flow Diagrams

### Complete Request Lifecycle

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant WebAPI
    participant DB
    participant S3
    participant AgenticCore
    
    User->>Frontend: Enter query + select datasource
    Frontend->>Frontend: Validate input
    Frontend->>WebAPI: POST /api/v1/queries
    WebAPI->>WebAPI: Authenticate JWT
    WebAPI->>DB: Insert query_history record
    DB-->>WebAPI: query_id
    WebAPI-->>Frontend: {query_id, status: "pending"}
    
    Frontend->>WebAPI: GET /api/v1/queries/{id}/stream (SSE)
    WebAPI->>DB: Get datasource config
    DB-->>WebAPI: datasource details
    
    alt Datasource is file upload
        WebAPI->>S3: Get file location
        S3-->>WebAPI: S3 URL
    end
    
    WebAPI->>AgenticCore: POST /internal/analyze (SSE)
    
    loop Streaming Response
        AgenticCore-->>WebAPI: SSE event (thinking/text/viz)
        WebAPI->>DB: Update query status
        WebAPI-->>Frontend: Forward SSE event
        Frontend->>Frontend: Render streaming content
    end
    
    AgenticCore-->>WebAPI: SSE complete event
    WebAPI->>DB: Insert result record
    WebAPI->>DB: Update query status = "completed"
    WebAPI-->>Frontend: SSE complete event
    Frontend->>Frontend: Show feedback panel
    
    User->>Frontend: Submit feedback
    Frontend->>WebAPI: POST /api/v1/feedback
    WebAPI->>DB: Insert feedback record
    WebAPI-->>Frontend: Success response
```

### Authentication Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant WebAPI
    participant DB
    
    User->>Frontend: Enter email + password
    Frontend->>WebAPI: POST /api/v1/auth/login
    WebAPI->>DB: Query user by email
    DB-->>WebAPI: User record
    WebAPI->>WebAPI: Verify password hash
    WebAPI->>WebAPI: Generate JWT tokens
    WebAPI->>DB: Log login event (optional)
    WebAPI-->>Frontend: {access_token, refresh_token, user}
    Frontend->>Frontend: Store tokens in memory/localStorage
    Frontend->>Frontend: Redirect to dashboard
    
    Note over Frontend,WebAPI: Token Refresh Flow
    Frontend->>WebAPI: API request with expired token
    WebAPI-->>Frontend: 401 Unauthorized
    Frontend->>WebAPI: POST /api/v1/auth/refresh
    WebAPI->>WebAPI: Validate refresh token
    WebAPI->>WebAPI: Generate new access token
    WebAPI-->>Frontend: {access_token}
    Frontend->>Frontend: Update stored token
    Frontend->>WebAPI: Retry original request
```


### File Upload Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant WebAPI
    participant S3
    participant DB
    participant PIIDetector
    
    User->>Frontend: Select file (CSV/Excel)
    Frontend->>Frontend: Validate file (size, type)
    Frontend->>WebAPI: POST /api/v1/files/upload (multipart)
    WebAPI->>WebAPI: Authenticate user
    WebAPI->>WebAPI: Generate unique S3 key
    WebAPI->>S3: Upload file
    S3-->>WebAPI: Upload confirmation
    
    WebAPI->>PIIDetector: Scan file for PII
    PIIDetector-->>WebAPI: PII detection results
    
    alt PII Detected
        WebAPI->>DB: Insert file record (pii_detected=true)
        WebAPI-->>Frontend: {file_id, pii_warnings: [...]}
        Frontend->>Frontend: Show PII warning modal
        User->>Frontend: Confirm or cancel
        
        alt User confirms
            Frontend->>WebAPI: POST /api/v1/datasources
            WebAPI->>DB: Create datasource record
            DB-->>WebAPI: datasource_id
            WebAPI->>DB: Link file to datasource
            WebAPI-->>Frontend: {datasource}
        else User cancels
            Frontend->>WebAPI: DELETE /api/v1/files/{id}
            WebAPI->>S3: Delete file
            WebAPI->>DB: Delete file record
        end
    else No PII
        WebAPI->>DB: Insert file record (pii_detected=false)
        WebAPI->>DB: Create datasource record
        WebAPI-->>Frontend: {file_id, datasource_id}
        Frontend->>Frontend: Show success message
    end
```

### Query Streaming Flow (Detailed)

```mermaid
sequenceDiagram
    participant Frontend
    participant WebAPI
    participant AgenticCore
    participant DB
    
    Frontend->>WebAPI: GET /queries/{id}/stream
    WebAPI->>WebAPI: Validate auth & query ownership
    WebAPI->>DB: Get query & datasource details
    DB-->>WebAPI: Query data
    
    WebAPI->>AgenticCore: POST /internal/analyze (SSE)
    activate AgenticCore
    
    AgenticCore-->>WebAPI: event: thinking
    WebAPI->>DB: UPDATE query SET status='processing'
    WebAPI-->>Frontend: Forward: thinking event
    Frontend->>Frontend: Show "Analyzing..." animation
    
    AgenticCore-->>WebAPI: event: text_chunk
    WebAPI-->>Frontend: Forward: text_chunk
    Frontend->>Frontend: Append text to display
    
    AgenticCore-->>WebAPI: event: text_chunk
    WebAPI-->>Frontend: Forward: text_chunk
    Frontend->>Frontend: Append text to display
    
    AgenticCore-->>WebAPI: event: visualization
    WebAPI-->>Frontend: Forward: visualization
    Frontend->>Frontend: Render Plotly chart
    
    AgenticCore-->>WebAPI: event: complete
    deactivate AgenticCore
    
    WebAPI->>DB: INSERT INTO results (...)
    WebAPI->>DB: UPDATE query SET status='completed'
    WebAPI-->>Frontend: Forward: complete event
    Frontend->>Frontend: Show feedback panel
    Frontend->>Frontend: Enable export options
```


### PII Detection Warning Flow

```mermaid
flowchart TD
    A[User uploads file] --> B[File uploaded to S3]
    B --> C[PII Detection Service scans file]
    C --> D{PII Detected?}
    
    D -->|No| E[Create datasource automatically]
    E --> F[Show success message]
    
    D -->|Yes| G[Return PII warnings to frontend]
    G --> H[Display warning modal with details]
    H --> I{User Decision}
    
    I -->|Confirm| J[User acknowledges PII risk]
    J --> K[Create datasource with PII flag]
    K --> L[File available for queries]
    
    I -->|Cancel| M[Delete file from S3]
    M --> N[Remove file record from DB]
    N --> O[Show cancellation message]
    
    style D fill:#ff9800
    style G fill:#f44336
    style J fill:#4caf50
```

### Feedback Submission Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant WebAPI
    participant DB
    
    User->>Frontend: View query result
    Frontend->>Frontend: Display feedback panel
    User->>Frontend: Select rating (1-5 stars)
    User->>Frontend: Enter optional comment
    User->>Frontend: Click submit
    
    Frontend->>Frontend: Validate rating
    Frontend->>WebAPI: POST /api/v1/feedback
    Note right of Frontend: {result_id, rating, comment}
    
    WebAPI->>WebAPI: Authenticate user
    WebAPI->>DB: Verify result exists
    DB-->>WebAPI: Result found
    WebAPI->>DB: INSERT INTO feedback
    DB-->>WebAPI: Feedback ID
    
    WebAPI-->>Frontend: Success response
    Frontend->>Frontend: Show thank you message
    Frontend->>Frontend: Disable feedback form
    
    alt Error case
        WebAPI-->>Frontend: Error response
        Frontend->>Frontend: Show error message
        Frontend->>Frontend: Keep form enabled
    end
```


### Data Source Connection Flow

```mermaid
flowchart TD
    A[User clicks 'Add Data Source'] --> B{Select Type}
    
    B -->|CSV/Excel Upload| C[File Upload Flow]
    C --> D[Upload to S3]
    D --> E[PII Detection]
    E --> F[Create datasource record]
    
    B -->|Database Connection| G[Enter connection details]
    G --> H[Host, Port, Database, Credentials]
    H --> I[Test Connection]
    
    I --> J{Connection Success?}
    J -->|Yes| K[Save encrypted credentials]
    K --> F
    J -->|No| L[Show error message]
    L --> G
    
    B -->|API Connection| M[Enter API details]
    M --> N[API URL, Auth method, API key]
    N --> O[Test API endpoint]
    
    O --> P{API Success?}
    P -->|Yes| Q[Save API configuration]
    Q --> F
    P -->|No| R[Show error message]
    R --> M
    
    F --> S[Datasource available for queries]
    
    style E fill:#ff9800
    style J fill:#2196f3
    style P fill:#2196f3
```


## Error Handling

### Error Response Format

All API errors follow a consistent format:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": {
      "field": "Additional context"
    },
    "timestamp": "2024-01-15T10:30:00Z",
    "request_id": "uuid"
  }
}
```

### Error Categories and HTTP Status Codes

| Category | HTTP Status | Error Code | Description |
|----------|-------------|------------|-------------|
| Authentication | 401 | `AUTH_INVALID_CREDENTIALS` | Invalid email or password |
| Authentication | 401 | `AUTH_TOKEN_EXPIRED` | Access token has expired |
| Authentication | 401 | `AUTH_TOKEN_INVALID` | Token is malformed or invalid |
| Authorization | 403 | `AUTH_INSUFFICIENT_PERMISSIONS` | User lacks required permissions |
| Validation | 400 | `VALIDATION_ERROR` | Request validation failed |
| Validation | 400 | `VALIDATION_FILE_TOO_LARGE` | File exceeds size limit |
| Validation | 400 | `VALIDATION_INVALID_FILE_TYPE` | Unsupported file format |
| Resource | 404 | `RESOURCE_NOT_FOUND` | Requested resource doesn't exist |
| Resource | 409 | `RESOURCE_CONFLICT` | Resource already exists |
| Rate Limiting | 429 | `RATE_LIMIT_EXCEEDED` | Too many requests |
| Server | 500 | `INTERNAL_SERVER_ERROR` | Unexpected server error |
| Server | 503 | `SERVICE_UNAVAILABLE` | Service temporarily unavailable |
| Agentic | 502 | `AGENTIC_CORE_ERROR` | Error from Agentic_Core |
| Agentic | 504 | `AGENTIC_CORE_TIMEOUT` | Agentic_Core request timeout |

### Frontend Error Handling Strategy

#### Error Boundary Component

```typescript
class ErrorBoundary extends React.Component {
  // Catches React component errors
  // Displays fallback UI
  // Logs errors to monitoring service
}
```

#### API Error Handling

```typescript
// Axios interceptor for global error handling
axios.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      // Attempt token refresh
      // If refresh fails, redirect to login
    }
    
    if (error.response?.status === 429) {
      // Show rate limit message
      // Implement exponential backoff
    }
    
    // Show user-friendly error notification
    return Promise.reject(error);
  }
);
```

#### SSE Error Handling

```typescript
const eventSource = new EventSource(url);

eventSource.onerror = (error) => {
  if (eventSource.readyState === EventSource.CLOSED) {
    // Connection closed, attempt reconnection
    setTimeout(() => reconnect(), 1000);
  } else {
    // Temporary error, EventSource will auto-reconnect
    showNotification('Connection interrupted, reconnecting...');
  }
};

// Implement exponential backoff for reconnection
let reconnectAttempts = 0;
const maxReconnectAttempts = 5;
const reconnectDelay = Math.min(1000 * Math.pow(2, reconnectAttempts), 30000);
```

### Backend Error Handling

#### Exception Hierarchy

```python
class APIException(Exception):
    """Base exception for all API errors"""
    def __init__(self, code: str, message: str, status_code: int, details: dict = None):
        self.code = code
        self.message = message
        self.status_code = status_code
        self.details = details or {}

class AuthenticationError(APIException):
    """Authentication failures"""
    def __init__(self, message: str, code: str = "AUTH_INVALID_CREDENTIALS"):
        super().__init__(code, message, 401)

class AuthorizationError(APIException):
    """Authorization failures"""
    def __init__(self, message: str = "Insufficient permissions"):
        super().__init__("AUTH_INSUFFICIENT_PERMISSIONS", message, 403)

class ValidationError(APIException):
    """Request validation errors"""
    def __init__(self, message: str, details: dict = None):
        super().__init__("VALIDATION_ERROR", message, 400, details)

class ResourceNotFoundError(APIException):
    """Resource not found"""
    def __init__(self, resource: str, resource_id: str):
        super().__init__(
            "RESOURCE_NOT_FOUND",
            f"{resource} with id {resource_id} not found",
            404
        )

class AgenticCoreError(APIException):
    """Errors from Agentic_Core"""
    def __init__(self, message: str, original_error: dict = None):
        super().__init__("AGENTIC_CORE_ERROR", message, 502, original_error)
```

#### Global Exception Handler

```python
@app.exception_handler(APIException)
async def api_exception_handler(request: Request, exc: APIException):
    return JSONResponse(
        status_code=exc.status_code,
        content={
            "error": {
                "code": exc.code,
                "message": exc.message,
                "details": exc.details,
                "timestamp": datetime.utcnow().isoformat(),
                "request_id": request.state.request_id
            }
        }
    )

@app.exception_handler(Exception)
async def general_exception_handler(request: Request, exc: Exception):
    # Log unexpected errors
    logger.error(f"Unexpected error: {exc}", exc_info=True)
    
    return JSONResponse(
        status_code=500,
        content={
            "error": {
                "code": "INTERNAL_SERVER_ERROR",
                "message": "An unexpected error occurred",
                "timestamp": datetime.utcnow().isoformat(),
                "request_id": request.state.request_id
            }
        }
    )
```

### Validation Error Details

```python
# Pydantic validation errors are transformed to user-friendly format
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": {
      "email": ["Invalid email format"],
      "password": ["Password must be at least 8 characters"]
    }
  }
}
```

### Retry and Timeout Policies

#### Frontend Retry Policy

- **Query submission**: No automatic retry (user-initiated)
- **SSE connection**: Automatic reconnection with exponential backoff (max 5 attempts)
- **File upload**: No automatic retry (user-initiated)
- **API calls**: Retry on 5xx errors (max 3 attempts, exponential backoff)

#### Backend Timeout Policy

- **Database queries**: 30 seconds
- **S3 operations**: 60 seconds
- **Agentic_Core requests**: 5 minutes (streaming)
- **API endpoints**: 30 seconds (non-streaming)

#### Circuit Breaker Pattern

```python
# For Agentic_Core communication
class CircuitBreaker:
    def __init__(self, failure_threshold: int = 5, timeout: int = 60):
        self.failure_count = 0
        self.failure_threshold = failure_threshold
        self.timeout = timeout
        self.last_failure_time = None
        self.state = "closed"  # closed, open, half_open
    
    async def call(self, func, *args, **kwargs):
        if self.state == "open":
            if time.time() - self.last_failure_time > self.timeout:
                self.state = "half_open"
            else:
                raise ServiceUnavailableError("Circuit breaker is open")
        
        try:
            result = await func(*args, **kwargs)
            if self.state == "half_open":
                self.state = "closed"
                self.failure_count = 0
            return result
        except Exception as e:
            self.failure_count += 1
            self.last_failure_time = time.time()
            if self.failure_count >= self.failure_threshold:
                self.state = "open"
            raise
```

### Logging and Monitoring

#### Log Levels and Events

- **DEBUG**: Detailed diagnostic information
- **INFO**: General informational messages (requests, responses)
- **WARNING**: Warning messages (deprecated features, rate limits approaching)
- **ERROR**: Error messages (handled exceptions)
- **CRITICAL**: Critical errors (service failures, data corruption)

#### Key Metrics to Monitor

- Request rate and latency (p50, p95, p99)
- Error rate by endpoint and error code
- SSE connection duration and disconnection rate
- Database query performance
- Agentic_Core response time and error rate
- File upload success/failure rate
- Authentication success/failure rate
- PII detection rate


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Authentication Token Round-Trip

*For any* valid user credentials (email and password), authenticating should produce JWT tokens that can be used to successfully access protected endpoints, and refreshing with the refresh token should produce a new valid access token.

**Validates: Requirements 1.1, 1.3**

### Property 2: Invalid Authentication Rejection

*For any* invalid credentials (wrong password, non-existent email, malformed input, or invalid JWT token), the system should reject the authentication attempt and return an appropriate error response.

**Validates: Requirements 1.2, 10.1**

### Property 3: Query Submission Creates Record

*For any* valid query text and datasource ID, submitting a query should create a query_history record in the database with status "pending" and return a unique query ID.

**Validates: Requirements 2.1**

### Property 4: Query Streaming Completion Invariant

*For any* submitted query that completes successfully, the final state should have: (1) a result record in the database, (2) query status set to "completed", and (3) a completed_at timestamp.

**Validates: Requirements 2.2, 2.3**

### Property 5: File Upload Persistence

*For any* valid file upload (within size limits and supported format), the system should store the file in S3 and create a corresponding uploaded_files record with matching s3_key and file metadata.

**Validates: Requirements 3.1**

### Property 6: PII Detection Warning

*For any* uploaded file containing PII markers (email addresses, phone numbers, SSNs), the PII detection should identify them and set pii_detected=true with appropriate warnings before datasource creation.

**Validates: Requirements 3.2**

### Property 7: PII Confirmation Creates Flagged Datasource

*For any* file with detected PII, if the user confirms the warning, the system should create a datasource record with pii_detected=true and link it to the file.

**Validates: Requirements 3.3**

### Property 8: PII Cancellation Cleanup

*For any* file with detected PII, if the user cancels, the system should remove both the S3 object and the uploaded_files database record, leaving no trace of the upload.

**Validates: Requirements 3.4**

### Property 9: Datasource Connection Test Status

*For any* datasource configuration, after running a connection test, the datasource status should be either "active" (if test succeeds) or "error" (if test fails), never remaining in "testing" state.

**Validates: Requirements 4.1, 4.2, 4.3**

### Property 10: Feedback Persistence with Validation

*For any* feedback submission with a rating between 1 and 5, the system should create a feedback record linking the result_id and user_id, and reject any rating outside this range.

**Validates: Requirements 5.1, 5.2**

### Property 11: Query History Authorization

*For any* user requesting query history or a specific query, the system should return only queries where user_id matches the authenticated user, never exposing other users' queries.

**Validates: Requirements 6.1, 6.2**

### Property 12: API Key Generation Security

*For any* API key generation request, the system should: (1) return the plaintext key exactly once in the response, (2) store only a hash in the database, and (3) the stored hash should be verifiable against the plaintext key.

**Validates: Requirements 7.1**

### Property 13: API Key Revocation

*For any* API key, after revocation (setting revoked_at timestamp), any authentication attempt using that key should be rejected with a 401 error.

**Validates: Requirements 7.2**

### Property 14: User Preferences Round-Trip

*For any* valid user preferences update (theme, default_viz_type, notifications_enabled), updating preferences and then retrieving them should return the same values that were set.

**Validates: Requirements 8.1**

### Property 15: Rate Limit Enforcement

*For any* user or IP address, after exceeding the configured rate limit within the time window, subsequent requests should be rejected with HTTP 429 status until the window resets.

**Validates: Requirements 9.1**

### Property 16: File Size Limit Validation

*For any* file upload exceeding the configured size limit, the system should reject the upload before storing to S3 and return a validation error.

**Validates: Requirements 11.1**

### Property 17: Cascade Deletion Integrity

*For any* entity with foreign key relationships (user, query, datasource), deleting the parent entity should cascade delete all dependent records, maintaining referential integrity.

**Validates: Requirements 12.1, 20.1**

### Property 18: Plotly Visualization Rendering

*For any* valid Plotly JSON specification, the frontend should successfully render it as an interactive chart without errors.

**Validates: Requirements 14.1**

### Property 19: Agentic Core Error Propagation

*For any* error returned by Agentic_Core during query processing, the system should propagate the error to the user with appropriate context and mark the query status as "failed".

**Validates: Requirements 15.1**

### Property 20: Data Serialization Round-Trip

*For any* user, query, datasource, or result object, serializing to JSON and then deserializing should produce an equivalent object with all fields preserved.

**Validates: Requirements 17.1**

### Property 21: Email Format Validation

*For any* string that doesn't match valid email format (missing @, invalid domain, special characters), the email validation should reject it during signup or profile update.

**Validates: Requirements 18.1**

### Property 22: Password Hash Verification

*For any* password string, hashing the password and then verifying the hash against the original password should succeed, while verification against any different password should fail.

**Validates: Requirements 19.1**


## Testing Strategy

### Overview

The testing strategy employs a dual approach combining property-based testing for universal correctness guarantees with traditional unit and integration tests for specific scenarios and edge cases.

### Testing Pyramid

```
                    /\
                   /  \
                  / E2E \
                 /--------\
                /          \
               / Integration \
              /--------------\
             /                \
            /   Unit + Property \
           /____________________\
```

### Property-Based Testing

#### Framework Selection

- **Backend (Python)**: Hypothesis
  - Mature, well-documented library
  - Excellent integration with pytest
  - Automatic test case shrinking
  - Stateful testing support

- **Frontend (TypeScript)**: fast-check
  - TypeScript-first design
  - Comprehensive generators
  - Integration with Jest/Vitest
  - Replay and shrinking capabilities

#### Configuration

All property-based tests must run with minimum 100 iterations to ensure adequate coverage through randomization:

```python
# Backend (pytest + Hypothesis)
from hypothesis import given, settings
import hypothesis.strategies as st

@settings(max_examples=100)
@given(
    email=st.emails(),
    password=st.text(min_size=8, max_size=100)
)
def test_property_1_authentication_token_round_trip(email, password):
    """
    Feature: ai-data-analysis-platform-website
    Property 1: For any valid user credentials, authenticating should 
    produce JWT tokens that can be used to access protected endpoints.
    """
    # Test implementation
    pass
```

```typescript
// Frontend (Jest + fast-check)
import fc from 'fast-check';

describe('Property Tests', () => {
  it('Property 14: User preferences round-trip', () => {
    fc.assert(
      fc.property(
        fc.record({
          theme: fc.constantFrom('light', 'dark', 'auto'),
          default_viz_type: fc.option(fc.string()),
          notifications_enabled: fc.boolean(),
        }),
        async (preferences) => {
          // Feature: ai-data-analysis-platform-website
          // Property 14: Updating and retrieving preferences returns same values
          
          // Test implementation
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

#### Property Test Tag Format

Each property test must include a comment tag referencing the design document:

```
Feature: {feature_name}, Property {number}: {property_text}
```

Example:
```python
"""
Feature: ai-data-analysis-platform-website, Property 3: Query submission creates record
"""
```

### Unit Testing

#### Backend Unit Tests (pytest)

Focus areas:
- **Authentication logic**: Password hashing, JWT generation/validation
- **Validation functions**: Email format, file type, size limits
- **Database models**: Model methods, relationships
- **Service layer**: Business logic, error handling
- **Utility functions**: Data transformation, formatting

Example:
```python
def test_password_hashing():
    """Test password hashing produces different hashes for same password"""
    password = "test_password_123"
    hash1 = hash_password(password)
    hash2 = hash_password(password)
    
    assert hash1 != hash2  # Different salts
    assert verify_password(password, hash1)
    assert verify_password(password, hash2)
    assert not verify_password("wrong_password", hash1)

def test_email_validation_rejects_invalid():
    """Test email validation rejects common invalid formats"""
    invalid_emails = [
        "notanemail",
        "@example.com",
        "user@",
        "user @example.com",
        "user@.com",
    ]
    for email in invalid_emails:
        with pytest.raises(ValidationError):
            validate_email(email)

def test_file_size_limit():
    """Test file upload rejects files exceeding size limit"""
    max_size = 100 * 1024 * 1024  # 100MB
    oversized_file = Mock(size=max_size + 1)
    
    with pytest.raises(ValidationError, match="File too large"):
        validate_file_upload(oversized_file)
```

#### Frontend Unit Tests (Jest/Vitest)

Focus areas:
- **Component rendering**: Snapshot tests, prop handling
- **State management**: Zustand store actions and selectors
- **Utility functions**: Data formatting, validation
- **API client**: Request/response handling
- **Error handling**: Error boundary behavior

Example:
```typescript
describe('QueryInput Component', () => {
  it('disables submit button when query is empty', () => {
    render(<QueryInput onSubmit={jest.fn()} isStreaming={false} />);
    const submitButton = screen.getByRole('button', { name: /submit/i });
    expect(submitButton).toBeDisabled();
  });

  it('shows character count', () => {
    render(<QueryInput onSubmit={jest.fn()} isStreaming={false} />);
    const input = screen.getByRole('textbox');
    fireEvent.change(input, { target: { value: 'Test query' } });
    expect(screen.getByText(/10 characters/i)).toBeInTheDocument();
  });

  it('disables input during streaming', () => {
    render(<QueryInput onSubmit={jest.fn()} isStreaming={true} />);
    const input = screen.getByRole('textbox');
    expect(input).toBeDisabled();
  });
});

describe('Auth Store', () => {
  it('sets user and tokens on login', async () => {
    const { login } = useAuthStore.getState();
    await login('test@example.com', 'password123');
    
    const state = useAuthStore.getState();
    expect(state.isAuthenticated).toBe(true);
    expect(state.user).toBeDefined();
    expect(state.accessToken).toBeDefined();
  });

  it('clears state on logout', () => {
    const { logout } = useAuthStore.getState();
    logout();
    
    const state = useAuthStore.getState();
    expect(state.isAuthenticated).toBe(false);
    expect(state.user).toBeNull();
    expect(state.accessToken).toBeNull();
  });
});
```


### Integration Testing

#### Backend Integration Tests

Focus areas:
- **API endpoints**: Full request/response cycle
- **Database operations**: CRUD operations, transactions
- **S3 integration**: File upload/download
- **SSE streaming**: Event emission and connection handling
- **Agentic_Core communication**: Mock external service

Example:
```python
@pytest.mark.integration
async def test_query_submission_flow(client, db_session, mock_agentic_core):
    """Test complete query submission and streaming flow"""
    # Create user and datasource
    user = await create_test_user(db_session)
    datasource = await create_test_datasource(db_session, user.id)
    
    # Submit query
    response = await client.post(
        "/api/v1/queries",
        json={"query_text": "What is the average?", "datasource_id": str(datasource.id)},
        headers={"Authorization": f"Bearer {user.access_token}"}
    )
    assert response.status_code == 200
    query_id = response.json()["id"]
    
    # Verify database record
    query = await db_session.get(QueryHistory, query_id)
    assert query is not None
    assert query.status == "pending"
    
    # Stream results
    async with client.stream(
        "GET",
        f"/api/v1/queries/{query_id}/stream",
        headers={"Authorization": f"Bearer {user.access_token}"}
    ) as response:
        events = []
        async for line in response.aiter_lines():
            if line.startswith("data: "):
                events.append(json.loads(line[6:]))
        
        # Verify event sequence
        assert events[0]["type"] == "thinking"
        assert events[-1]["type"] == "complete"
    
    # Verify final state
    query = await db_session.get(QueryHistory, query_id)
    assert query.status == "completed"
    assert query.completed_at is not None

@pytest.mark.integration
async def test_file_upload_with_pii_detection(client, db_session, s3_client):
    """Test file upload flow with PII detection"""
    user = await create_test_user(db_session)
    
    # Create file with PII
    file_content = b"name,email,phone\nJohn,john@example.com,555-1234"
    files = {"file": ("test.csv", file_content, "text/csv")}
    
    response = await client.post(
        "/api/v1/files/upload",
        files=files,
        headers={"Authorization": f"Bearer {user.access_token}"}
    )
    
    assert response.status_code == 200
    data = response.json()
    assert data["pii_detected"] is True
    assert "email" in data["pii_warnings"]
    assert "phone" in data["pii_warnings"]
    
    # Verify S3 upload
    file_id = data["file_id"]
    file_record = await db_session.get(UploadedFile, file_id)
    assert file_record is not None
    
    s3_object = await s3_client.get_object(Bucket="test-bucket", Key=file_record.s3_key)
    assert s3_object is not None
```

#### Frontend Integration Tests

Focus areas:
- **User flows**: Login → Dashboard → Query → Results
- **API integration**: Real API calls with mock server
- **SSE handling**: Connection, reconnection, event processing
- **Error scenarios**: Network errors, timeouts, validation errors

Example:
```typescript
describe('Query Submission Flow', () => {
  it('submits query and displays streaming results', async () => {
    // Setup mock server
    const server = setupServer(
      rest.post('/api/v1/queries', (req, res, ctx) => {
        return res(ctx.json({ id: 'query-123', status: 'pending' }));
      }),
      rest.get('/api/v1/queries/query-123/stream', (req, res, ctx) => {
        return res(
          ctx.status(200),
          ctx.set('Content-Type', 'text/event-stream'),
          ctx.body(
            'data: {"type":"thinking","message":"Analyzing..."}\n\n' +
            'data: {"type":"text_chunk","content":"The average is "}\n\n' +
            'data: {"type":"text_chunk","content":"42"}\n\n' +
            'data: {"type":"complete","result_id":"result-123"}\n\n'
          )
        );
      })
    );
    server.listen();

    render(<QueryPage />);
    
    // Select datasource
    const datasourceSelect = screen.getByLabelText(/data source/i);
    fireEvent.change(datasourceSelect, { target: { value: 'ds-123' } });
    
    // Enter query
    const queryInput = screen.getByRole('textbox');
    fireEvent.change(queryInput, { target: { value: 'What is the average?' } });
    
    // Submit
    const submitButton = screen.getByRole('button', { name: /submit/i });
    fireEvent.click(submitButton);
    
    // Wait for thinking indicator
    expect(await screen.findByText(/analyzing/i)).toBeInTheDocument();
    
    // Wait for results
    expect(await screen.findByText(/the average is 42/i)).toBeInTheDocument();
    
    // Verify feedback panel appears
    expect(screen.getByText(/rate this result/i)).toBeInTheDocument();
    
    server.close();
  });
});
```

### End-to-End Testing

#### Framework: Playwright

Focus areas:
- **Critical user journeys**: Signup → Login → Upload → Query → Results
- **Cross-browser compatibility**: Chrome, Firefox, Safari
- **Responsive design**: Desktop, tablet, mobile viewports
- **Real backend integration**: Test against staging environment

Example:
```typescript
test('complete user journey', async ({ page }) => {
  // Signup
  await page.goto('/signup');
  await page.fill('input[name="email"]', 'test@example.com');
  await page.fill('input[name="password"]', 'SecurePass123!');
  await page.fill('input[name="name"]', 'Test User');
  await page.click('button[type="submit"]');
  
  // Should redirect to dashboard
  await expect(page).toHaveURL('/dashboard');
  await expect(page.locator('h1')).toContainText('Welcome');
  
  // Upload file
  await page.click('text=Add Data Source');
  await page.click('text=Upload CSV');
  await page.setInputFiles('input[type="file"]', 'test-data.csv');
  await page.click('button:has-text("Upload")');
  
  // Wait for upload to complete
  await expect(page.locator('text=Upload successful')).toBeVisible();
  
  // Submit query
  await page.goto('/query');
  await page.selectOption('select[name="datasource"]', { label: 'test-data.csv' });
  await page.fill('textarea[name="query"]', 'What is the total sales?');
  await page.click('button:has-text("Submit")');
  
  // Wait for streaming results
  await expect(page.locator('text=Analyzing')).toBeVisible();
  await expect(page.locator('.result-text')).toBeVisible({ timeout: 30000 });
  
  // Submit feedback
  await page.click('[data-rating="5"]');
  await page.fill('textarea[name="comment"]', 'Great analysis!');
  await page.click('button:has-text("Submit Feedback")');
  
  await expect(page.locator('text=Thank you')).toBeVisible();
});
```

### Test Coverage Goals

- **Backend**: 80% code coverage minimum
  - Critical paths (auth, query processing): 95%
  - Utility functions: 90%
  - Error handlers: 85%

- **Frontend**: 75% code coverage minimum
  - Components: 80%
  - State management: 90%
  - Utilities: 85%

### Continuous Integration

#### CI Pipeline (GitHub Actions)

```yaml
name: Test Suite

on: [push, pull_request]

jobs:
  backend-tests:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
      redis:
        image: redis:7
    steps:
      - uses: actions/checkout@v3
      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - name: Install dependencies
        run: pip install -r requirements.txt
      - name: Run unit tests
        run: pytest tests/unit -v --cov
      - name: Run property tests
        run: pytest tests/property -v --hypothesis-show-statistics
      - name: Run integration tests
        run: pytest tests/integration -v
  
  frontend-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      - name: Install dependencies
        run: npm ci
      - name: Run unit tests
        run: npm run test:unit
      - name: Run property tests
        run: npm run test:property
      - name: Run integration tests
        run: npm run test:integration
  
  e2e-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Node
        uses: actions/setup-node@v3
      - name: Install Playwright
        run: npx playwright install --with-deps
      - name: Run E2E tests
        run: npm run test:e2e
```

### Test Data Management

#### Fixtures and Factories

```python
# Backend test fixtures
@pytest.fixture
async def test_user(db_session):
    """Create a test user"""
    user = User(
        email="test@example.com",
        password_hash=hash_password("password123"),
        name="Test User",
        role="user"
    )
    db_session.add(user)
    await db_session.commit()
    return user

@pytest.fixture
async def test_datasource(db_session, test_user):
    """Create a test datasource"""
    datasource = DataSource(
        user_id=test_user.id,
        name="Test CSV",
        type="csv_upload",
        connection_params={"s3_key": "test/file.csv"},
        status="active"
    )
    db_session.add(datasource)
    await db_session.commit()
    return datasource
```

```typescript
// Frontend test factories
export const createMockUser = (overrides?: Partial<User>): User => ({
  id: faker.string.uuid(),
  email: faker.internet.email(),
  name: faker.person.fullName(),
  role: 'user',
  created_at: faker.date.past().toISOString(),
  ...overrides,
});

export const createMockQuery = (overrides?: Partial<Query>): Query => ({
  id: faker.string.uuid(),
  user_id: faker.string.uuid(),
  query_text: faker.lorem.sentence(),
  datasource_id: faker.string.uuid(),
  status: 'completed',
  created_at: faker.date.past().toISOString(),
  ...overrides,
});
```

### Performance Testing

#### Load Testing (Locust)

```python
from locust import HttpUser, task, between

class WebsiteUser(HttpUser):
    wait_time = between(1, 3)
    
    def on_start(self):
        """Login before starting tasks"""
        response = self.client.post("/api/v1/auth/login", json={
            "email": "test@example.com",
            "password": "password123"
        })
        self.token = response.json()["access_token"]
    
    @task(3)
    def view_dashboard(self):
        self.client.get(
            "/api/v1/queries",
            headers={"Authorization": f"Bearer {self.token}"}
        )
    
    @task(1)
    def submit_query(self):
        self.client.post(
            "/api/v1/queries",
            json={
                "query_text": "What is the average?",
                "datasource_id": "test-datasource-id"
            },
            headers={"Authorization": f"Bearer {self.token}"}
        )
```

#### Performance Benchmarks

- **API Response Time**: p95 < 200ms (non-streaming endpoints)
- **Database Queries**: p95 < 50ms
- **File Upload**: 100MB file < 10 seconds
- **SSE Connection**: First event < 2 seconds
- **Page Load**: First Contentful Paint < 1.5s

### Security Testing

#### Automated Security Scans

- **SAST**: Bandit (Python), ESLint security plugin (TypeScript)
- **Dependency Scanning**: Snyk, Dependabot
- **Container Scanning**: Trivy
- **DAST**: OWASP ZAP for API security testing

#### Manual Security Testing

- Penetration testing quarterly
- SQL injection testing
- XSS vulnerability testing
- CSRF protection verification
- Authentication bypass attempts
- Authorization boundary testing


## Security Architecture

### Authentication and Authorization

#### JWT Token Strategy

**Access Token:**
- Short-lived (15 minutes)
- Contains user ID, email, role
- Signed with RS256 (asymmetric)
- Stored in memory (React state)

**Refresh Token:**
- Long-lived (7 days)
- Stored in httpOnly cookie
- Rotated on each refresh
- Single-use (invalidated after use)

**Token Structure:**
```json
{
  "header": {
    "alg": "RS256",
    "typ": "JWT"
  },
  "payload": {
    "sub": "user-uuid",
    "email": "user@example.com",
    "role": "user",
    "iat": 1705320000,
    "exp": 1705320900
  }
}
```

#### Password Security

- **Hashing Algorithm**: bcrypt with cost factor 12
- **Minimum Requirements**: 8 characters, no complexity requirements (length is more important)
- **Storage**: Never store plaintext, only bcrypt hash
- **Verification**: Constant-time comparison to prevent timing attacks

```python
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def hash_password(password: str) -> str:
    return pwd_context.hash(password)

def verify_password(plain_password: str, hashed_password: str) -> bool:
    return pwd_context.verify(plain_password, hashed_password)
```

#### API Key Authentication

- **Format**: `kiro_live_` + 32 random bytes (base64)
- **Storage**: SHA-256 hash in database
- **Prefix**: First 8 characters stored for identification
- **Scope**: Same permissions as user's JWT
- **Revocation**: Soft delete with revoked_at timestamp

### Input Validation and Sanitization

#### Request Validation (Pydantic)

```python
from pydantic import BaseModel, EmailStr, Field, validator

class SignupRequest(BaseModel):
    email: EmailStr
    password: str = Field(min_length=8, max_length=100)
    name: str = Field(min_length=1, max_length=100)
    
    @validator('name')
    def sanitize_name(cls, v):
        # Remove potentially dangerous characters
        return v.strip()
    
    @validator('password')
    def validate_password(cls, v):
        # Additional password validation
        if v.lower() in ['password', '12345678', 'qwerty']:
            raise ValueError('Password is too common')
        return v
```

#### SQL Injection Prevention

- **ORM Usage**: SQLAlchemy with parameterized queries
- **No Raw SQL**: Except for complex queries, always use ORM
- **Input Validation**: All user input validated before database operations

```python
# Safe - parameterized query
query = select(User).where(User.email == email)

# Unsafe - never do this
query = f"SELECT * FROM users WHERE email = '{email}'"
```

#### XSS Prevention

- **Frontend**: React automatically escapes output
- **API Responses**: Content-Type headers set correctly
- **User Content**: Sanitize HTML if allowing rich text (use DOMPurify)

```typescript
import DOMPurify from 'dompurify';

// Sanitize user-generated content
const sanitizedContent = DOMPurify.sanitize(userContent);
```

### CORS Configuration

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "https://app.example.com",
        "https://staging.example.com",
    ],
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
    max_age=3600,
)
```

### Rate Limiting

#### Implementation Strategy

```python
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

# Apply rate limits to endpoints
@app.post("/api/v1/auth/login")
@limiter.limit("5/minute")  # 5 login attempts per minute
async def login(request: Request, credentials: LoginRequest):
    pass

@app.post("/api/v1/queries")
@limiter.limit("20/minute")  # 20 queries per minute
async def submit_query(request: Request, query: QueryRequest):
    pass

@app.post("/api/v1/files/upload")
@limiter.limit("10/hour")  # 10 file uploads per hour
async def upload_file(request: Request, file: UploadFile):
    pass
```

#### Rate Limit Tiers

| Endpoint Category | Anonymous | Authenticated | Admin |
|-------------------|-----------|---------------|-------|
| Authentication | 5/min | N/A | N/A |
| Query Submission | N/A | 20/min | 100/min |
| File Upload | N/A | 10/hour | 50/hour |
| API Reads | 30/min | 100/min | 500/min |
| API Writes | N/A | 30/min | 100/min |

### HTTPS and Transport Security

#### TLS Configuration

- **Minimum Version**: TLS 1.2
- **Preferred Version**: TLS 1.3
- **Certificate**: Let's Encrypt with auto-renewal
- **HSTS**: Enabled with max-age=31536000

```python
# Force HTTPS redirect
@app.middleware("http")
async def force_https(request: Request, call_next):
    if request.url.scheme != "https" and not request.url.hostname == "localhost":
        url = request.url.replace(scheme="https")
        return RedirectResponse(url, status_code=301)
    return await call_next(request)

# Add security headers
@app.middleware("http")
async def add_security_headers(request: Request, call_next):
    response = await call_next(request)
    response.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["X-Frame-Options"] = "DENY"
    response.headers["X-XSS-Protection"] = "1; mode=block"
    response.headers["Content-Security-Policy"] = "default-src 'self'"
    return response
```

### Data Privacy and PII Protection

#### PII Detection

```python
import re

class PIIDetector:
    """Detect personally identifiable information in uploaded files"""
    
    EMAIL_PATTERN = r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b'
    PHONE_PATTERN = r'\b\d{3}[-.]?\d{3}[-.]?\d{4}\b'
    SSN_PATTERN = r'\b\d{3}-\d{2}-\d{4}\b'
    CREDIT_CARD_PATTERN = r'\b\d{4}[-\s]?\d{4}[-\s]?\d{4}[-\s]?\d{4}\b'
    
    def detect(self, content: str) -> Dict[str, List[str]]:
        """
        Detect PII in content and return warnings.
        
        Returns:
            Dict with PII types as keys and example matches as values
        """
        warnings = {}
        
        if emails := re.findall(self.EMAIL_PATTERN, content):
            warnings['email'] = emails[:3]  # First 3 examples
        
        if phones := re.findall(self.PHONE_PATTERN, content):
            warnings['phone'] = phones[:3]
        
        if ssns := re.findall(self.SSN_PATTERN, content):
            warnings['ssn'] = ['***-**-****'] * len(ssns)  # Masked
        
        if cards := re.findall(self.CREDIT_CARD_PATTERN, content):
            warnings['credit_card'] = ['****-****-****-****'] * len(cards)  # Masked
        
        return warnings
```

#### Data Encryption

- **At Rest**: Database encryption (PostgreSQL TDE)
- **In Transit**: TLS 1.3 for all connections
- **Sensitive Fields**: Additional encryption for connection credentials

```python
from cryptography.fernet import Fernet

class EncryptionService:
    def __init__(self, key: bytes):
        self.cipher = Fernet(key)
    
    def encrypt(self, data: str) -> str:
        """Encrypt sensitive data"""
        return self.cipher.encrypt(data.encode()).decode()
    
    def decrypt(self, encrypted_data: str) -> str:
        """Decrypt sensitive data"""
        return self.cipher.decrypt(encrypted_data.encode()).decode()

# Usage for database credentials
encrypted_password = encryption_service.encrypt(db_password)
datasource.connection_params = {
    "host": "db.example.com",
    "password": encrypted_password  # Stored encrypted
}
```

### Audit Logging

#### Security Events to Log

- Authentication attempts (success/failure)
- Authorization failures
- Password changes
- API key generation/revocation
- Data source creation/deletion
- File uploads
- Query submissions
- Admin actions

```python
import structlog

logger = structlog.get_logger()

async def log_security_event(
    event_type: str,
    user_id: Optional[UUID],
    details: Dict[str, Any],
    request: Request
):
    """Log security-relevant events"""
    logger.info(
        "security_event",
        event_type=event_type,
        user_id=str(user_id) if user_id else None,
        ip_address=request.client.host,
        user_agent=request.headers.get("user-agent"),
        timestamp=datetime.utcnow().isoformat(),
        **details
    )

# Usage
await log_security_event(
    event_type="login_success",
    user_id=user.id,
    details={"email": user.email},
    request=request
)
```

### Dependency Security

#### Automated Scanning

```yaml
# .github/workflows/security.yml
name: Security Scan

on: [push, pull_request]

jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Run Snyk Security Scan
        uses: snyk/actions/python@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
      
      - name: Run Bandit
        run: |
          pip install bandit
          bandit -r . -f json -o bandit-report.json
      
      - name: Run Safety
        run: |
          pip install safety
          safety check --json
```

#### Dependency Update Policy

- **Critical vulnerabilities**: Patch within 24 hours
- **High vulnerabilities**: Patch within 7 days
- **Medium vulnerabilities**: Patch within 30 days
- **Low vulnerabilities**: Patch in next release cycle

### Secrets Management

#### Environment Variables

```python
from pydantic import BaseSettings

class Settings(BaseSettings):
    # Database
    database_url: str
    
    # JWT
    jwt_secret_key: str
    jwt_algorithm: str = "RS256"
    
    # AWS
    aws_access_key_id: str
    aws_secret_access_key: str
    s3_bucket_name: str
    
    # Agentic Core
    agentic_core_url: str
    agentic_core_api_key: str
    
    # Encryption
    encryption_key: str
    
    class Config:
        env_file = ".env"
        env_file_encoding = "utf-8"

settings = Settings()
```

#### Secret Rotation

- **JWT Keys**: Rotate every 90 days
- **API Keys**: User-initiated rotation
- **Database Credentials**: Rotate every 180 days
- **Encryption Keys**: Rotate annually with re-encryption

### Compliance Considerations

#### GDPR Compliance

- **Right to Access**: API endpoint for user data export
- **Right to Deletion**: Cascade delete user and all associated data
- **Data Minimization**: Only collect necessary data
- **Consent**: Clear terms of service and privacy policy

```python
@app.get("/api/v1/users/export")
async def export_user_data(current_user: User = Depends(get_current_user)):
    """Export all user data for GDPR compliance"""
    data = {
        "user": user_to_dict(current_user),
        "queries": [query_to_dict(q) for q in current_user.queries],
        "datasources": [ds_to_dict(ds) for ds in current_user.datasources],
        "files": [file_to_dict(f) for f in current_user.files],
        "feedback": [fb_to_dict(fb) for fb in current_user.feedback],
    }
    return JSONResponse(content=data)

@app.delete("/api/v1/users/me")
async def delete_user_account(
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
):
    """Delete user account and all associated data"""
    await db.delete(current_user)  # Cascade deletes all related data
    await db.commit()
    return {"message": "Account deleted successfully"}
```

---

## Appendix

### Technology Stack Summary

| Layer | Technology | Version | Purpose |
|-------|-----------|---------|---------|
| Frontend Framework | Next.js | 14+ | React framework with SSR |
| UI Library | React | 18+ | Component-based UI |
| Styling | Tailwind CSS | 3+ | Utility-first CSS |
| Components | shadcn/ui | Latest | Accessible component library |
| State Management | Zustand | 4+ | Lightweight state management |
| Data Fetching | TanStack Query | 5+ | Server state management |
| Visualization | Plotly.js | 2+ | Interactive charts |
| Backend Framework | FastAPI | 0.104+ | High-performance Python API |
| Database | PostgreSQL | 15+ | Relational database |
| ORM | SQLAlchemy | 2.0+ | Database toolkit |
| Authentication | python-jose | 3+ | JWT handling |
| Password Hashing | passlib | 1.7+ | Secure password hashing |
| Object Storage | AWS S3 | - | File storage |
| Testing (Backend) | pytest + Hypothesis | Latest | Unit and property tests |
| Testing (Frontend) | Jest + fast-check | Latest | Unit and property tests |
| E2E Testing | Playwright | Latest | End-to-end tests |

### Glossary

- **Agentic_Core**: Black box microservice that performs AI-powered data analysis
- **SSE (Server-Sent Events)**: HTTP-based protocol for server-to-client streaming
- **JWT (JSON Web Token)**: Compact token format for authentication
- **PII (Personally Identifiable Information)**: Data that can identify an individual
- **Property-Based Testing**: Testing approach that verifies universal properties across many generated inputs
- **Round-Trip Property**: Property that verifies encoding/decoding or serialization/deserialization preserves data
- **Invariant**: Property that remains true throughout execution
- **Circuit Breaker**: Pattern that prevents cascading failures by failing fast

### References

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Next.js Documentation](https://nextjs.org/docs)
- [Hypothesis Documentation](https://hypothesis.readthedocs.io/)
- [fast-check Documentation](https://fast-check.dev/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [JWT Best Practices](https://tools.ietf.org/html/rfc8725)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

