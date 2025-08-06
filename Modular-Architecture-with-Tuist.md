# Modular Architecture with Tuist

## Overview

This project implements a **modular architecture** using [Tuist](https://tuist.io/) for project generation and dependency management. Each module follows the **Interface/Implementation pattern** to ensure clean separation of concerns and maintainable code.

## Architecture Principles

### 🎯 Single Responsibility Principle
Each module has a single, well-defined responsibility:
- **uHome**: Task management functionality
- **uNetwork**: HTTP networking capabilities
- **App**: Application composition and lifecycle

### 🔄 Dependency Inversion Principle
- High-level modules don't depend on low-level modules
- Both depend on abstractions (interfaces)
- Dependencies flow inward toward business logic

### 🔒 Interface Segregation
- Modules expose only what other modules need
- Large interfaces are broken into specific, focused contracts
- Clients depend only on interfaces they use

## Module Structure

### Standard uFeature Layout
```
uFeatureName/
├── Interface/
│   └── Sources/
│       ├── FeatureProtocol.swift    # Public contracts
│       ├── Models.swift             # Data models
│       └── Factory.swift            # Creation interface
├── Implementation/
│   ├── Sources/
│   │   ├── Services/               # Business logic
│   │   ├── UI/                     # User interface
│   │   └── Factory.swift           # Concrete factory
│   └── Tests/
│       └── Sources/
│           └── FeatureTests.swift
└── Project.swift                   # Tuist configuration
```

### Interface Module Responsibilities
- **Protocols**: Define contracts between modules
- **Models**: Shared data structures
- **Factories**: Abstract creation interfaces
- **No Implementation**: Only contracts and data

### Implementation Module Responsibilities
- **Concrete Classes**: Actual implementations
- **Business Logic**: Core functionality
- **UI Components**: Views and controllers
- **Tests**: Unit and integration tests

## Tuist Configuration

### Project.swift Structure
Each module defines its targets and dependencies:

```swift
import ProjectDescription
import ProjectDescriptionHelpers

let project = Project(
    name: Feature.Home.rawValue,
    targets: [
        // Interface target - public API
        .feature(interface: .Home),
        
        // Implementation target - concrete code
        .feature(
            implementation: .Home,
            dependencies: [
                .interface(.Home),      // Own interface
                .interface(.Network)    // External interfaces
            ]
        ),
        
        // Test target - unit tests
        .test(
            implementation: .Home,
            dependencies: [
                .interface(.Home)
            ]
        )
    ]
)
```

### Dependency Types
We use extension methods to make dependencies clear:

```swift
// ProjectDescriptionHelpers/Project+uFeature.swift
public extension TargetDependency {
    static func interface(_ feature: Feature) -> TargetDependency {
        .project(target: "\(feature.rawValue)Interface", 
                path: .relativeToRoot("Modules/u\(feature.rawValue)"))
    }
    
    static func implementation(_ feature: Feature) -> TargetDependency {
        .project(target: feature.rawValue, 
                path: .relativeToRoot("Modules/u\(feature.rawValue)"))
    }
}
```

## Dependency Flow

### Allowed Dependencies
```
┌─────────────┐
│     App     │ ──┐
└─────────────┘   │
                  ▼
┌─────────────┐ ┌─────────────┐
│ Feature     │ │ Feature     │
│ Impl        │ │ Interface   │
└─────────────┘ └─────────────┘
       │               ▲
       └───────────────┘
```

**Rules:**
- ✅ App → Implementation (concrete usage)
- ✅ Implementation → Interface (contract fulfillment)
- ✅ Interface → Interface (contract dependencies)
- ❌ Interface → Implementation (breaks abstraction)
- ❌ Implementation → Implementation (tight coupling)

### Real Example: Home Module Dependencies
```swift
// Home Implementation depends on:
dependencies: [
    .interface(.Home),     // Own interface
    .interface(.Network)   // Network contracts for API calls
]
```

## Benefits of This Architecture

### 🚀 Development Benefits

#### Parallel Development
Teams can work on different modules simultaneously without conflicts:
```swift
// Team A works on Home feature
uHome/Implementation/Sources/HomeViewController.swift

// Team B works on Network feature  
uNetwork/Implementation/Sources/NetworkService.swift

// No merge conflicts in unrelated modules
```

#### Clear Contracts
Interfaces define explicit contracts between teams:
```swift
// Contract defined by Network team
public protocol NetworkServiceProtocol {
    func fetchTasks() async throws -> [Task]
}

// Used by Home team
class HomeViewModel {
    private let networkService: NetworkServiceProtocol
    
    func loadTasks() async {
        do {
            let tasks = try await networkService.fetchTasks()
            // Update UI...
        } catch {
            // Handle error...
        }
    }
}
```

### 🔧 Technical Benefits

#### Compilation Performance
Only changed modules need recompilation:
```bash
# Change in Home implementation
# Only Home module rebuilds, Network unchanged
tuist build Home
```

#### Testing Isolation
Each module can be tested independently:
```swift
// Test Home without Network implementation
class HomeViewModelTests: XCTestCase {
    func testLoadTasks() {
        // Given
        let mockNetwork = MockNetworkService() // Test double
        let viewModel = HomeViewModel(networkService: mockNetwork)
        
        // When & Then...
    }
}
```

#### Selective Feature Development
Modules can be developed and deployed independently:
```swift
// Develop Home feature with mock Network
let mockNetworkService = MockNetworkService()
let homeViewController = HomeFactory.makeViewController(
    networkService: mockNetworkService
)
```

## Advanced Patterns

### Factory Pattern Implementation
```swift
// Interface
public protocol HomeFactoryProtocol {
    static func makeViewController() -> HomeViewControllerProtocol
}

// Implementation
public final class HomeFactory: HomeFactoryProtocol {
    public static func makeViewController() -> HomeViewControllerProtocol {
        let networkService = NetworkFactory.makeService()
        let repository = HomeRepository(networkService: networkService)
        let viewModel = HomeViewModel(repository: repository)
        return HomeViewController(viewModel: viewModel)
    }
}
```

### Repository Pattern with Protocols
```swift
// Interface
public protocol TaskRepositoryProtocol {
    func fetchTasks() async throws -> [Task]
    func saveTask(_ task: Task) async throws
}

// Implementation
internal final class TaskRepository: TaskRepositoryProtocol {
    private let networkService: NetworkServiceProtocol
    private let cacheService: CacheServiceProtocol
    
    init(networkService: NetworkServiceProtocol, 
         cacheService: CacheServiceProtocol) {
        self.networkService = networkService
        self.cacheService = cacheService
    }
    
    func fetchTasks() async throws -> [Task] {
        // Try cache first, then network
        if let cachedTasks = try? await cacheService.getTasks() {
            return cachedTasks
        }
        
        let tasks = try await networkService.fetchTasks()
        try? await cacheService.saveTasks(tasks)
        return tasks
    }
}
```

## Testing Strategy

### Unit Tests
Test individual components in isolation:
```swift
final class TaskRepositoryTests: XCTestCase {
    func testFetchTasksUsesCache() async throws {
        // Given
        let mockNetwork = MockNetworkService()
        let mockCache = MockCacheService()
        let repository = TaskRepository(
            networkService: mockNetwork,
            cacheService: mockCache
        )
        
        mockCache.tasksToReturn = [Task(title: "Cached Task")]
        
        // When
        let tasks = try await repository.fetchTasks()
        
        // Then
        XCTAssertEqual(tasks.count, 1)
        XCTAssertEqual(tasks.first?.title, "Cached Task")
        XCTAssertFalse(mockNetwork.fetchTasksCalled)
    }
}
```

### Integration Tests
Test module interactions:
```swift
final class HomeIntegrationTests: XCTestCase {
    func testHomeViewModelWithRealNetwork() async throws {
        // Given
        let networkService = NetworkService() // Real implementation
        let repository = TaskRepository(
            networkService: networkService,
            cacheService: InMemoryCacheService()
        )
        let viewModel = HomeViewModel(repository: repository)
        
        // When
        await viewModel.loadTasks()
        
        // Then
        XCTAssertFalse(viewModel.tasks.isEmpty)
    }
}
```

## Migration Strategies

### From Monolithic to Modular
1. **Identify Boundaries**: Find natural feature boundaries in existing code
2. **Create Interfaces**: Extract protocols from existing classes
3. **Create Modules**: Move related code into uFeature modules
4. **Update Dependencies**: Use new modular dependencies
5. **Test Migration**: Ensure functionality remains unchanged

### Adding New Features
1. **Define Interface**: Start with the public contract
2. **Create Module Structure**: Use standard uFeature layout
3. **Implement Gradually**: Build implementation incrementally
4. **Add Tests**: Test as you build
5. **Integrate**: Connect to main application

## References

### Tuist Resources
- [Tuist Documentation](https://docs.tuist.io/)
- [Tuist Examples](https://github.com/tuist/tuist/tree/main/fixtures)
- [Project Structure Best Practices](https://docs.tuist.io/guides/develop/projects/code-sharing)

### Architecture Patterns
- [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/)
- [SOLID Principles](https://web.archive.org/web/20150906155800/http://www.objectmentor.com/resources/articles/Principles_and_Patterns.pdf)

### iOS Modular Architecture
- [Building Large iOS Apps at Scale](https://engineering.facebook.com/2016/09/07/building-large-ios-apps-at-scale/)
- [Modular Architecture on iOS](https://medium.com/@volionamdp/modular-architecture-on-ios-part-1-5-94-e7b22c02a25b)
- [iOS App Architecture: Real-world Examples](https://github.com/tailoredmedia/ios-architecture)

---

Next: [Project Setup Guide](project-setup.md)
