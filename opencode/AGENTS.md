# Go Microservice Project

## Project Overview

This is a Go-based microservice designed with a focus on maintainability, testability, and scalability. It follows modern software architecture practices including CQRS (Command Query Responsibility Segregation) and e### Adding a New Event Handler

1. Define the event struct in `entities/event.go`
2. Define required service interfaces in `message/event/handler.go`
3. Implement the services in the `api` package
4. Create a handler function in `message/event/`
5. Register the handler in `message/event/config.go`

### Adding a New Core Service

1. Define the interface in the consumer package (e.g., `message/command/handler.go`)
2. Create the implementation in the `api` package
3. Update the dependency injection in `main.go` or service package

```go
// 1. Define interface in message/command/handler.go
type NewService interface {
    PerformOperation(param string) (string, error)
}

// 2. Implement in api/new_service.go
type NewServiceImpl struct {
    // Dependencies
    dependencies *SomeDependency
}

func NewNewService(deps *SomeDependency) *NewServiceImpl {
    return &NewServiceImpl{
        dependencies: deps,
    }
}

func (s *NewServiceImpl) PerformOperation(param string) (string, error) {
    // Implementation
    return result, nil
}

// 3. Register in main.go
newService := api.NewNewService(dependency)
handler := command.NewHandler(
    // Other dependencies...
    newService,  // Injected as interface
    // More dependencies...
)
```

### Adding a New Repository

To add a new repository:

1. Define the interface in the appropriate handler package
2. Implement the interface in the `repository` package
3. Register the repository in the dependency injection setupn design patterns.

## Key Features

- Domain-specific functionality: Implements core business logic
- Message-based architecture: Uses commands and events for decoupling
- REST API: Exposes HTTP endpoints for service functionality
- Status tracking: Records and reports on operation status
- Webhook integration: Supports notifications to external systems
- Metrics: Includes Prometheus metrics for monitoring

## Architecture

The application follows a microservice architecture with these key components:

1. **Service Layer**
   - Implements core business logic
   - Encapsulates domain-specific operations
   - Maintains separation of concerns

2. **Command and Event Bus**
   - Implements CQRS pattern using messaging infrastructure
   - Commands: Represent actions to be performed (domain operations)
   - Events: Represent things that have happened (state changes)
   - Uses message broker for reliable delivery

3. **Core Services**
   - Implements specific domain functionality
   - Encapsulates complex operations
   - **Uses interface-based design for dependency inversion**
   - **Concrete implementations in the `api` package**

4. **API Layer**
   - HTTP Router: Exposes REST endpoints
   - Handlers for resource operations
   - Input validation and error handling
   - **Depends on interfaces rather than concrete implementations**

5. **Persistence**
   - Data access layer with repository pattern
   - Supports multiple storage backends
   - Transaction management

## Code Organization

```
project-root/
├── api/                  # Concrete implementations of service interfaces
├── config/               # Configuration management
├── entities/             # Domain models and constants
├── http/                 # HTTP router and handlers
│   ├── handler.go        # Defines interfaces for dependencies
│   └── router.go         # Sets up HTTP routes
├── logger/               # Logging utilities
├── message/              # Message bus and handlers
│   ├── command/          # Command definitions and handlers
│   │   └── handler.go    # Defines interfaces for dependencies
│   ├── event/            # Event definitions and handlers
│   │   └── handler.go    # Defines interfaces for dependencies
│   └── poisonqueue/      # Failed message handling
├── metrics/              # Metrics collection
├── repository/           # Data access layer
├── service/              # Service orchestration
├── tests/                # End-to-end and component tests
├── util/                 # General utilities
└── domain/               # Domain-specific components
```

## Key Components

### Dependency Inversion with Interfaces

The project follows the Dependency Inversion Principle by defining interfaces in the handler packages and implementing them in the `api` package:

```go
// Interface defined in message/command/handler.go
type FFProbeService interface {
    GetFFProbeData(mp4FilePath string) (*ffprobe.ProbeData, error)
}

// Implementation in api/ffprobe.go
type FFProbeService struct {
    ProbeTimeout time.Duration
}

func (ff *FFProbeService) GetFFProbeData(mp4FilePath string) (*ffprobe.ProbeData, error) {
    // Implementation details
}
```

This design pattern allows for:
- Loose coupling between components
- Easy mocking for tests
- Flexibility to change implementations without affecting consumers

### Core Domain Services

The `api` package contains concrete implementations of the service interfaces:

```go
// Example: Creating a service with its dependencies through interfaces
ffprobeService := api.NewFFprobeService(timeout)
fileCheckerService := api.NewFileCheckerService(timeout, checkInterval, ffprobeService, logger)
callbackService := api.NewCallbackService(httpClient)

// These services are injected into handlers via interfaces
handler := command.NewHandler(
    eventBus,
    commandBus,
    fileRemoverService,
    ffprobeService,      // Interface dependency
    fileCheckerService,  // Interface dependency
    callbackService,     // Interface dependency
    watchInfoRecorder,
    logger,
)
```

### Command and Event Handling

The application uses commands and events to decouple components, with handlers depending on service interfaces:

```go
### Data Access and Persistence

The repository pattern is used for data access operations, with interfaces defined in handlers:

```go
// Repository interface defined in handlers
type WatchInfoRecorderRepo interface {
    SetRecordStatus(filePath, status, description, callbackURL string) bool
    GetRecordStatus(filePath string) entities.WatchInfo
    UpdateStatus(filePath, status, description string) bool
    DeleteRecordStatus(filePath string) bool
}

// Using the repository through its interface
watchInfo := h.watchInfoRecorder.GetRecordStatus(filePath)
```

### HTTP API Endpoints
```

### Data Access and Persistence

### HTTP API Endpoints

The application exposes HTTP endpoints with handlers that depend on interfaces:

```go
// HTTP handler with interface dependencies
type Handler struct {
    commandBus        *cqrs.CommandBus
    watermillLogger   *log.WatermillLogrusAdapter
    watchInfoRecorder WatchInfoRecorder  // Interface dependency
}

// Interface for the HTTP handler
type WatchInfoRecorder interface {
    GetRecordStatus(filePath string) entities.WatchInfo
    GetAllRecordStatus() map[string]entities.WatchInfo
    GetAllCallbackURL() map[string]string
    SetRecordStatus(filePath, status, description, callbackURL string) bool
    DeleteRecordStatus(filePath string) bool
}

// Handler implementation using the interface
func (h *Handler) GetResourceHandler(c *fiber.Ctx) error {
    resourceId := c.Params("id")
    resource := h.watchInfoRecorder.GetRecordStatus(resourceId)
    return c.JSON(resource)
}
```

## Running the Application

### Prerequisites

- Go 1.x or higher
- Message broker (e.g., Redis, RabbitMQ)
- Other service dependencies

### Configuration

Configuration is loaded from environment variables or a `.env` file. Key configuration options:

```
# Server settings
SERVER_DEBUG=true
SERVER_HTTP_PORT=8080

# Service settings
SERVICE_SETTING_1=value1
SERVICE_SETTING_2=value2

# Database settings
DB_HOST=localhost
DB_PORT=5432
DB_NAME=dbname
```

### Docker Deployment

The application can be run using Docker:

```bash
docker-compose up -d
```

### Kubernetes Deployment

Kubernetes manifests are provided in the `k8s` directory:

```bash
kubectl apply -f k8s/
```

## Development Workflow

### Testing

The project includes unit and integration tests:

```bash
# Run all tests
go test ./...

# Run specific tests
go test ./tests/specific_test.go

# Run component tests only
go test ./tests -run TestComponentName
```

### Component Testing

The `tests` directory contains component tests that validate the system's behavior from end to end. These tests are crucial for ensuring that all system components work together correctly in various scenarios.

#### Component Test Approach

Component tests in this project:

1. **Start a complete application stack** - Initialize all services, repositories, and message handlers
2. **Mock external dependencies** - Use test doubles to simulate external services
3. **Test real operations** - Work with realistic test data and fixtures
4. **Validate entire workflows** - Follow complete business processes through all layers
5. **Test failure scenarios** - Verify proper handling of error conditions

#### Key Testing Patterns

Component tests typically follow these patterns:

1. **Environment setup** - Create a controlled test environment with mocked dependencies
2. **Scenario execution** - Trigger the business process being tested
3. **Asynchronous verification** - Use helper functions to wait for and validate results
4. **Comprehensive assertions** - Verify system state across multiple components
5. **Clean teardown** - Ensure the test environment is properly cleaned up

#### Creating Mock Servers

Mock servers are essential for component testing to simulate external services without relying on actual external dependencies. Go's standard library makes this straightforward:

```go
// Create a mock HTTP server using httptest package
func createMockServer() *httptest.Server {
    return httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // Extract information from the request
        body, _ := io.ReadAll(r.Body)
        defer r.Body.Close()
        
        // Route to different handlers based on path
        switch r.URL.Path {
        case "/api/resource":
            handleResource(w, r, body)
        case "/api/status":
            handleStatus(w, r, body)
        default:
            http.NotFound(w, r)
        }
    }))
}

// Example handler function for a specific endpoint
func handleStatus(w http.ResponseWriter, r *http.Request, body []byte) {
    // Parse request body
    var request StatusRequest
    json.Unmarshal(body, &request)
    
    // Optional: Notify test about received data via channel
    if statusChannel != nil {
        statusChannel <- request.Status
    }
    
    // Return mock response
    response := StatusResponse{
        Success: true,
        Message: "Status updated",
    }
    
    responseBody, _ := json.Marshal(response)
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(http.StatusOK)
    w.Write(responseBody)
}
```

Key aspects of effective mock servers:

1. **Request validation** - Verify incoming requests match expected formats
2. **Realistic responses** - Return responses that mimic the real service
3. **Status codes** - Return appropriate HTTP status codes
4. **Latency simulation** - Optionally add delays to simulate network latency
5. **Communication channels** - Use channels to communicate between the test and mock server
6. **Multiple endpoints** - Support different endpoints and HTTP methods
7. **Dynamic behavior** - Conditionally change responses based on request content

In your test setup, use the mock server's URL to replace the real service endpoint:

```go
// Setup mock server
mockServer := createMockServer()
defer mockServer.Close()

// Configure your application to use the mock
config.ExternalServiceURL = mockServer.URL
```

This approach allows testing the complete workflow without external dependencies.

#### Test Structure

Component tests generally follow this structure:

```go
func TestComponentScenario(t *testing.T) {
    // 1. Setup test environment with mocked dependencies
    setup := initializeTestEnvironment(t)
    defer setup.cleanup()
    
    // 2. Prepare test data
    // ...
    
    // 3. Execute the test scenario
    // ...
    
    // 4. Wait for and verify expected outcomes
    assertEventualCompletion(t, expectedCondition)
    assertSystemState(t, expectedState)
    
    // 5. Cleanup
    // ...
}
```

These component tests provide confidence that the entire system works correctly through all layers of the application and across multiple workflows.

#### Advanced Mock Server Patterns

For more complex testing scenarios, consider these advanced mock server patterns:

1. **Stateful Mocks**

   Track state across multiple requests to simulate persistent backends:

   ```go
   type MockServiceState struct {
       resources map[string]Resource
       mutex     sync.Mutex
   }
   
   func NewMockServer() (*httptest.Server, *MockServiceState) {
       state := &MockServiceState{
           resources: make(map[string]Resource),
       }
       
       server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
           // Handle requests using the state
           if strings.HasPrefix(r.URL.Path, "/api/resources/") {
               id := strings.TrimPrefix(r.URL.Path, "/api/resources/")
               
               state.mutex.Lock()
               resource, exists := state.resources[id]
               state.mutex.Unlock()
               
               if !exists {
                   http.NotFound(w, r)
                   return
               }
               
               responseJSON, _ := json.Marshal(resource)
               w.Header().Set("Content-Type", "application/json")
               w.Write(responseJSON)
           }
       }))
       
       return server, state
   }
   ```

2. **Behavior Recording**

   Record all interactions for later verification:

   ```go
   type RequestRecord struct {
       Method string
       Path   string
       Body   []byte
       Time   time.Time
   }
   
   type RecordingMockServer struct {
       Server   *httptest.Server
       Requests []RequestRecord
       mutex    sync.Mutex
   }
   
   func NewRecordingMockServer() *RecordingMockServer {
       mock := &RecordingMockServer{
           Requests: make([]RequestRecord, 0),
       }
       
       mock.Server = httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
           // Record the request
           body, _ := io.ReadAll(r.Body)
           r.Body.Close()
           
           mock.mutex.Lock()
           mock.Requests = append(mock.Requests, RequestRecord{
               Method: r.Method,
               Path:   r.URL.Path,
               Body:   body,
               Time:   time.Now(),
           })
           mock.mutex.Unlock()
           
           // Return a standard response
           w.WriteHeader(http.StatusOK)
           w.Write([]byte(`{"status":"ok"}`))
       }))
       
       return mock
   }
   
   // Later in the test
   func TestWithRecordingMock(t *testing.T) {
       mock := NewRecordingMockServer()
       defer mock.Server.Close()
       
       // Run test that makes API calls...
       
       // Verify the calls were made correctly
       assert.Equal(t, 3, len(mock.Requests))
       assert.Equal(t, "/api/users", mock.Requests[0].Path)
       assert.Equal(t, "POST", mock.Requests[0].Method)
   }
   ```

3. **Fault Injection**

   Simulate failures to test error handling:

   ```go
   func NewUnreliableMockServer(failureRate float64) *httptest.Server {
       return httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
           // Randomly fail some percentage of requests
           if rand.Float64() < failureRate {
               w.WriteHeader(http.StatusInternalServerError)
               w.Write([]byte(`{"error":"Internal Server Error"}`))
               return
           }
           
           // Handle the request normally
           w.WriteHeader(http.StatusOK)
           w.Write([]byte(`{"status":"ok"}`))
       }))
   }
   ```

These advanced patterns help test more complex scenarios such as race conditions, error handling, and state management across multiple service interactions.

### Adding New Features

When adding new features:

1. **Domain Logic**: Add new services in the appropriate package
2. **Commands/Events**: Add new commands or events in the `message` package
3. **Entity Types**: Define new entity types in the `entities` package
4. **API Endpoints**: Add new handlers in the `http` package

### Best Practices

1. **Interface-Based Design**: Define interfaces in the consumer packages, not with implementations
2. **Dependency Injection**: Pass dependencies through constructors
3. **Error Handling**: Use structured error handling and logging
4. **Correlation IDs**: Maintain correlation IDs for tracing requests
5. **Metrics**: Add metrics for new operations using the `metrics` package
6. **Unit Testing**: Use interfaces to mock dependencies in unit tests
7. **Component Testing**: Write end-to-end tests to validate complete workflows

## Common Development Tasks

### Adding a New Command Handler

1. Define the command struct in `entities/command.go`
2. Define required service interfaces in `message/command/handler.go`
3. Implement the services in the `api` package
4. Create a handler function in `message/command/`
5. Register the handler in `message/command/config.go`

### Adding a New Event

1. Define the event struct in `entities/event.go`
2. Create a handler in `message/event/`
3. Register the handler in `message/event/handler.go`

### Adding a New API Endpoint

1. Create a new handler in the `http` package
2. Register the route in `http/router.go`

### Adding a New Repository

1. Define the interface in `repository/repository.go`
2. Implement the interface for your storage backend
3. Register the repository in the service initialization

## Performance Considerations

1. **Connection Pooling**: Configure appropriate pool sizes for databases and external services
2. **Caching**: Implement caching for frequently accessed data
3. **Timeouts**: Configure appropriate timeouts for external service calls
4. **Concurrency**: Use goroutines and channels with appropriate limits

## Architecture Benefits

The interface-based design pattern used in this project offers several key benefits:

1. **Loose Coupling**: Components depend on abstractions rather than concrete implementations
2. **Testability**: Easy to create mocks that implement the interfaces for unit testing
3. **Flexibility**: Implementations can be changed without affecting consumers
4. **Maintainability**: Clear separation of concerns and responsibilities
5. **Dependency Inversion**: Following the 'D' in SOLID principles
6. **Parallel Development**: Teams can work on different implementations of the same interface
