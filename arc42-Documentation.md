# Veganify Frontend Architecture Documentation

## 1. Introduction and Goals

### 1.1 Requirements Overview

The Veganify Frontend serves as the user interface for the Veganify ecosystem, which helps users identify vegan and non-vegan products and ingredients. The primary functional requirements include:

- **Product Scanning**: Scan product barcodes to check if they are vegan/vegetarian
- **Manual Barcode Entry**: Allow users to manually enter product barcodes
- **Ingredient Analysis**: Check if individual ingredients or lists of ingredients are vegan
- **Multi-language Support**: Provide the interface in multiple languages (English, German, Spanish, French, Polish, Czech)
- **Mobile-First Design**: Optimized for mobile devices with responsive design
- **PWA Capabilities**: Installable as a Progressive Web App for offline access

The frontend connects to the Veganify API to retrieve accurate information about products and ingredients, presenting this information in a user-friendly interface.

### 1.2 Quality Goals

| Priority | Quality Goal | Scenario |
|----------|--------------|----------|
| 1 | **Usability** | Users can easily scan products and check ingredients without complex navigation |
| 2 | **Performance** | App loads quickly and provides responsive feedback during operations |
| 3 | **Accessibility** | Interface is accessible to users with different capabilities |
| 4 | **Internationalization** | Content is available in multiple languages with proper translations |
| 5 | **Maintainability** | Code is modular, testable, and follows consistent patterns |

### 1.3 Stakeholders

| Role | Contact | Expectations |
|------|---------|--------------|
| End Users | | Easy-to-use interface to check product vegan status |
| Frontend Developers | [FrontendNetwork](mailto:contribute@frontendnet.work) | Maintainable codebase, clear component structure |
| Backend Developers | [FrontendNetwork](mailto:contribute@frontendnet.work) | Proper integration with Veganify API |
| Project Manager | [info@philip.media](mailto:info@philip.media) | Regular feature implementation and bug fixes |
| Translators | Community Contributors | Simple localization system |

## 2. Architecture Constraints

### Technical Constraints

| Constraint | Description |
|------------|-------------|
| Next.js Framework | The frontend is built using Next.js for server-side rendering and routing |
| React | Component-based UI built with React |
| TypeScript | Strict typing for better code quality and maintainability |
| SASS/SCSS | Styling using SASS preprocessor |
| Mobile First | Design must prioritize mobile devices but work on all screen sizes |
| PWA Requirements | Must function as a Progressive Web App with offline capabilities |

### Organizational Constraints

| Constraint | Description |
|------------|-------------|
| Open Source | Project follows open source model under MIT license |
| CI/CD Pipeline | All changes must pass through GitHub Actions workflow |
| Review Process | Pull requests require review from maintainers |
| Conventional Commits | Development follows the Conventional Commits specification |

## 3. Context and Scope

### 3.1 Business Context

```mermaid
flowchart TD
    User([End Users]) -->|Uses| WebApp(Veganify Frontend)
    
    WebApp -->|API Requests| VeganifyAPI(Veganify API)
    WebApp -->|Localization| I18N[Localization Files]
    WebApp -->|Camera Access| Camera[Device Camera]
    
    VeganifyAPI -->|Product Data| ProductDB[Product Database]
    VeganifyAPI -->|Ingredient Analysis| IngredientDB[Ingredient Database]
    
    subgraph Deployment Environment
        K8s[Kubernetes Cluster]
        GitHubPipeline[GitHub Actions CI/CD]
    end
    
    GitHubPipeline -->|Deploy| K8s
    K8s -->|Hosts| WebApp
```

The Veganify Frontend serves as the main touchpoint for end users, providing an intuitive interface for scanning products and checking ingredients. It connects to the Veganify API for data processing and analysis.

### 3.2 Technical Context

```mermaid
flowchart TD
    subgraph "Client Devices"
        Browser[Web Browser]
        PWA[Progressive Web App]
    end
    
    subgraph "Veganify Frontend Application"
        NextJS[Next.js Application]
        ReactComponents[React Components]
        ScannerModule[Barcode Scanner]
        I18NModule[Internationalization]
        PWAModule[PWA Support]
        Styling[SCSS Styles]
    end
    
    subgraph "External Services"
        VeganifyAPI[Veganify API]
        DeviceCamera[Device Camera API]
    end
    
    Browser -->|HTTP/HTTPS| NextJS
    PWA -->|Installed App| NextJS
    
    NextJS --> ReactComponents
    ReactComponents --> ScannerModule
    ReactComponents --> I18NModule
    ReactComponents --> PWAModule
    ReactComponents --> Styling
    
    ScannerModule -->|Camera Access| DeviceCamera
    ReactComponents -->|API Requests| VeganifyAPI
```

| Connection | Protocol | Description |
|------------|----------|-------------|
| Browser → Next.js | HTTPS | User accesses the application via browser |
| PWA → Next.js | HTTPS | User accesses the installed application |
| ScannerModule → Device Camera | WebRTC | Access to device camera for barcode scanning |
| React Components → Veganify API | HTTPS | RESTful API requests to retrieve product/ingredient data |

## 4. Solution Strategy

The Veganify Frontend employs the following key strategies to address its requirements and quality goals:

| Aspect | Strategy |
|--------|----------|
| **Architecture Pattern** | Component-based architecture using React with Next.js for server-side rendering and routing |
| **Technology Stack** | Next.js, React, TypeScript, SASS/SCSS |
| **Key Quality Approaches** | - **Usability**: Mobile-first design with intuitive UI<br>- **Performance**: Client-side caching, Efficient component rendering<br>- **Internationalization**: next-intl for translations<br>- **Maintainability**: Modular component structure with clear separation of concerns |
| **Organizational Decisions** | - GitHub Actions for CI/CD<br>- Jest for unit testing<br>- Playwright for end-to-end testing<br>- ESLint and TypeScript for code quality |

The core architectural approach separates the application into components with specific responsibilities, coupled with a structured folder organization that follows the feature-based approach.

## 5. Building Block View

### 5.1 Whitebox Overall System

```mermaid
classDiagram
    class App {
        +RouteProvider
        +NextIntlProvider
    }
    
    class Navigation {
        +NavItem
    }
    
    class Pages {
        +HomePage
        +IngredientsPage
        +MorePage
    }
    
    class Components {
        +ProductSearch
        +IngredientsForm
        +Scanner
        +UI Elements
    }
    
    class Services {
        +ProductActions
        +IngredientActions
    }
    
    App --> Navigation
    App --> Pages
    Pages --> Components
    Components --> Services
```

| Building Block | Responsibility |
|----------------|----------------|
| **App** | Core application setup, routing, internationalization providers |
| **Navigation** | Main navigation and routing structure |
| **Pages** | Page components that handle specific routes |
| **Components** | Reusable UI components and feature modules |
| **Services** | Server actions and API integration functions |

### 5.2 Level 2: Key Components

#### 5.2.1 White Box: Product Scanning System

```mermaid
flowchart TD
    ProductSearch[ProductSearch Component]
    SearchForm[SearchForm Component]
    Scanner[Scanner Component]
    ResultView[ProductResultView Component]
    StatusMessages[StatusMessages Component]
    ProductActions[Product Actions]
    
    ProductSearch --> SearchForm
    ProductSearch --> Scanner
    ProductSearch --> ResultView
    ProductSearch --> StatusMessages
    ProductSearch --> ProductActions
    
    SearchForm --> Scanner
    
    subgraph Scanner Module
        Scanner --> DeviceCamera[Device Camera]
        DeviceCamera --> BarcodeDetection[Barcode Detection]
    end
    
    ProductActions --> VeganifyAPI[Veganify API]
    VeganifyAPI --> ProductResults[Product Results]
    ProductResults --> ProductProcessing[Result Processing]
    ProductProcessing --> ResultView
```

The Product Scanning System is one of the core components of the Veganify Frontend. It:

- Provides a form for users to enter barcodes manually
- Integrates camera scanning functionality for barcode detection
- Processes barcode data through the Veganify API
- Displays product information with vegan/vegetarian status
- Shows appropriate status messages based on results or errors

#### 5.2.2 White Box: Ingredients Analysis System

```mermaid
flowchart TD
    IngredientsForm[IngredientsForm Component]
    IngredientsList[IngredientsList Component]
    ResultDisplay[ResultDisplay Component]
    IngredientActions[Ingredient Actions]
    Preprocessing[Preprocessing Utility]
    
    IngredientsForm --> IngredientActions
    IngredientsForm --> Preprocessing
    IngredientsForm --> ResultDisplay
    
    ResultDisplay --> IngredientsList
    
    IngredientActions --> VeganifyAPI[Veganify API]
    Preprocessing --> IngredientActions
    VeganifyAPI --> IngredientResults[Ingredient Results]
    IngredientResults --> ResultDisplay
```

The Ingredients Analysis System allows users to:

- Enter ingredient lists to check vegan status
- Preprocess and normalize ingredient data for better analysis
- Submit ingredients to the Veganify API for categorization
- Display categorized results (vegan, non-vegan, maybe, unknown)

#### 5.2.3 White Box: Internationalization System

```mermaid
flowchart TD
    I18NProvider[NextIntlProvider]
    Middleware[Locale Middleware]
    LocaleDetection[Locale Detection]
    TranslationFiles[Translation JSON Files]
    LocaleSwitcher[Language Selector]
    
    I18NProvider --> TranslationFiles
    Middleware --> LocaleDetection
    LocaleDetection --> I18NProvider
    LocaleSwitcher --> LocaleDetection
    
    TranslationFiles --> EN[English]
    TranslationFiles --> DE[German]
    TranslationFiles --> ES[Spanish]
    TranslationFiles --> FR[French]
    TranslationFiles --> PL[Polish]
    TranslationFiles --> CZ[Czech]
```

The Internationalization System provides:

- Language detection based on user preferences
- Translation files for multiple languages
- A language selector for users to change their preferred language
- Consistent translation keys across the application

## 6. Runtime View

### 6.1 Product Scanning Scenario

```mermaid
sequenceDiagram
    participant User
    participant UI as Frontend UI
    participant Scanner as Barcode Scanner
    participant Actions as Product Actions
    participant API as Veganify API
    
    User->>UI: Access homepage
    UI->>User: Display barcode input form
    
    alt Manual barcode entry
        User->>UI: Enter barcode manually
    else Camera scanning
        User->>UI: Click scan button
        UI->>Scanner: Initialize scanner
        Scanner->>User: Request camera permission
        User->>Scanner: Grant permission
        Scanner->>Scanner: Detect barcode
        Scanner->>UI: Return barcode
    end
    
    UI->>UI: Show loading state
    UI->>Actions: Submit barcode
    Actions->>API: Request product data
    
    alt Product found
        API->>Actions: Return product data
        Actions->>UI: Process product data
        UI->>User: Display product results
    else Product not found
        API->>Actions: Return 404 Not Found
        Actions->>UI: Handle not found error
        UI->>User: Display not found message
    else Invalid barcode
        API->>Actions: Return 400 Bad Request
        Actions->>UI: Handle invalid error
        UI->>User: Display invalid barcode message
    else API timeout
        API->>Actions: No response (timeout)
        Actions->>UI: Handle timeout error
        UI->>User: Display timeout message
    end
```

### 6.2 Ingredients Check Scenario

```mermaid
sequenceDiagram
    participant User
    participant UI as Frontend UI
    participant Preprocess as Ingredient Preprocessing
    participant Actions as Ingredient Actions
    participant API as Veganify API
    
    User->>UI: Access ingredients page
    UI->>User: Display ingredients form
    User->>UI: Enter ingredients list
    User->>UI: Submit form
    
    UI->>UI: Show loading state
    UI->>Preprocess: Preprocess ingredients
    Preprocess->>Actions: Forward processed ingredients
    Actions->>API: Request ingredient analysis
    
    alt Analysis successful
        API->>Actions: Return categorized ingredients
        Actions->>UI: Process ingredient data
        UI->>User: Display ingredient results
    else Empty ingredients
        UI->>User: Display error message
    else API error
        API->>Actions: Return error
        Actions->>UI: Handle API error
        UI->>User: Display error message
    end
```

### 6.3 Language Change Scenario

```mermaid
sequenceDiagram
    participant User
    participant UI as Frontend UI
    participant Cookies as Cookie Storage
    participant Router as Next.js Router
    participant I18N as Internationalization System
    
    User->>UI: Access more page
    UI->>User: Display language options
    User->>UI: Select new language
    UI->>Cookies: Store language preference
    UI->>Router: Navigate to same page with new locale
    Router->>I18N: Load translations for new locale
    I18N->>UI: Apply new translations
    UI->>User: Display UI in new language
```

## 7. Deployment View

### 7.1 Infrastructure Level 1

```mermaid
flowchart TD
    subgraph "Client Side"
        Browser[Web Browser]
        MobileApp[PWA on Mobile]
    end
    
    subgraph "CI/CD Pipeline"
        GitHub[GitHub Repository]
        GitHubActions[GitHub Actions]
        GitHubPackages[(GitHub Container Registry)]
    end
    
    subgraph "Kubernetes Cluster"
        subgraph "Veganify Namespace"
            FrontendService[Veganify Frontend]
            FrontendService2[Frontend Pod 2]
            FrontendService3[Frontend Pod 3]
        end
        
        subgraph "Veganify-Staging Namespace"
            StagingService[Veganify Staging Frontend]
        end
        
        APIService[Veganify API Service]
    end
    
    Browser -->|HTTPS Requests| FrontendService
    MobileApp -->|HTTPS Requests| FrontendService
    
    GitHub -->|Push to main/release| GitHubActions
    GitHubActions -->|Build & Push| GitHubPackages
    GitHubPackages -->|Deploy| FrontendService
    GitHubPackages -->|Deploy to Staging| StagingService
    
    FrontendService -->|API Requests| APIService
    StagingService -->|API Requests| APIService
```

The Veganify Frontend is deployed to a Kubernetes cluster with the following characteristics:

- **Production Environment**: Multiple replicas of the frontend service in the `veganify` namespace
- **Staging Environment**: A separate deployment in the `veganify-staging` namespace for testing
- **CI/CD Automation**: GitHub Actions workflow builds Docker images and deploys them to Kubernetes
- **Container-based**: Packaged as Docker containers for consistent deployment

### 7.2 Infrastructure Level 2

```mermaid
flowchart TD
    subgraph "Kubernetes Deployment"
        subgraph "Veganify Frontend Pod"
            NextJSApp[Next.js Application]
            NodeJS[Node.js Runtime]
            ConfigMap[Environment Variables]
        end
        
        Service[Kubernetes Service]
        Ingress[Ingress Controller]
    end
    
    Client[Client Devices] -->|HTTPS| Ingress
    Ingress -->|Route| Service
    Service -->|Load Balance| NextJSApp
    
    ConfigMap -->|Environment Config| NextJSApp
    
    NextJSApp -->|API Requests| Backend[Veganify API]
```

Each Veganify Frontend pod contains:
- The Next.js application container built from the Dockerfile
- Environment variables for configuration (staging/production)
- The Node.js runtime environment

The Kubernetes Service provides stable internal networking, while the Ingress Controller manages external access with TLS termination.

## 8. Cross-cutting Concepts

### 8.1 User Interface Design

The Veganify Frontend follows a consistent UI design approach:

- **Mobile-First**: Designed primarily for mobile devices but responsive to all screen sizes
- **Minimalist Design**: Clean, uncluttered interface focusing on core functionality
- **Feedback System**: Loading states, error messages, and success indicators
- **Accessibility**: Semantic HTML elements and proper ARIA attributes
- **Dark Mode Support**: Support for system light/dark mode preferences

### 8.2 Error Handling

A consistent error handling approach is implemented across the frontend:

- **User-Friendly Messages**: Clear error messages that explain the issue
- **Fallback UI**: Dedicated components for not-found, invalid, and timeout states
- **Error Boundaries**: React error boundaries to prevent complete UI crashes
- **Offline Handling**: Specific UI for offline state with retry options

### 8.3 Progressive Web App Features

The application leverages Progressive Web App capabilities:

- **Installable**: Can be installed on devices as a standalone app
- **Responsive**: Adapts to different screen sizes and orientations
- **Network Independent**: Graceful handling of offline states
- **App-like**: Full-screen mode and native-like navigation

### 8.4 Internationalization Strategy

For multi-language support:

- **Locale-Based Routing**: URL paths include locale prefix (e.g., `/en/`, `/de/`)
- **Translation Files**: JSON files for each supported language
- **Automatic Detection**: Detects user's preferred language
- **Manual Selection**: Interface for users to change language preference
- **Persistent Preference**: Stores language preference in cookies

### 8.5 Component Architecture

The component architecture follows specific patterns:

- **Container/Presentation Pattern**: Separation of data handling and UI rendering
- **Custom Hooks**: Encapsulation of complex logic and state management
- **Server Actions**: Next.js server actions for API communication
- **Controlled Components**: Forms and inputs use controlled pattern for predictable behavior

## 9. Architecture Decisions

### 9.1 Next.js as Framework

**Decision**: Use Next.js as the primary framework for the frontend.

**Rationale**:
- Provides server-side rendering for better SEO and initial load performance
- Built-in routing and API routes
- TypeScript support
- File-based routing simplifies navigation structure
- Server components and server actions for improved performance

### 9.2 Component Structure

**Decision**: Organize components by feature with shared UI elements.

**Rationale**:
- Improves maintainability by grouping related code
- Makes it easier to locate and modify specific features
- Facilitates testing of isolated features
- Shared components promote consistency and reduce duplication

### 9.3 Internationalization with next-intl

**Decision**: Use next-intl for internationalization instead of alternatives.

**Rationale**:
- Tight integration with Next.js
- Support for both client and server components
- Type-safe translations with TypeScript
- Middleware-based locale detection
- Locale-based routing

### 9.4 Direct API Integration

**Decision**: Communicate directly with the Veganify API without intermediate layer.

**Rationale**:
- Simplifies architecture by reducing layers
- Leverages Next.js server actions for secure API communication
- Reduces client-side bundle size by moving API logic to server
- Improves performance with server-side data fetching

## 10. Quality Requirements

### 10.1 Quality Tree

```mermaid
flowchart TD
    Quality((Quality))
    
    Usability[Usability]
    Performance[Performance]
    Accessibility[Accessibility]
    Reliability[Reliability]
    Maintainability[Maintainability]
    
    Quality --- Usability
    Quality --- Performance
    Quality --- Accessibility
    Quality --- Reliability
    Quality --- Maintainability
    
    Usability --- Intuitiveness[Intuitive Interface]
    Usability --- Mobile[Mobile Friendly]
    Usability --- Localization[Localization]
    
    Performance --- LoadTime[Fast Load Time]
    Performance --- Responsiveness[UI Responsiveness]
    Performance --- Optimization[Bundle Optimization]
    
    Accessibility --- Semantics[Semantic HTML]
    Accessibility --- Contrast[Color Contrast]
    Accessibility --- KeyboardNav[Keyboard Navigation]
    
    Reliability --- ErrorRecovery[Error Recovery]
    Reliability --- Offline[Offline Support]
    Reliability --- DataConsistency[Data Consistency]
    
    Maintainability --- TestCoverage[Test Coverage]
    Maintainability --- CodeQuality[Code Quality]
    Maintainability --- Documentation[Documentation]
```

### 10.2 Quality Scenarios

| Quality Aspect | Scenario | Expected Response |
|----------------|----------|------------------|
| **Usability** | User scans a product barcode | Interface provides clear feedback during scanning and displays results in an easily understood format |
| **Performance** | User loads the application on a 3G connection | Initial page loads within 3 seconds, with interactive elements available within 5 seconds |
| **Accessibility** | User navigates the application using only a keyboard | All interactive elements are accessible and usable with keyboard navigation |
| **Reliability** | API request times out | Application displays appropriate timeout message and offers retry option |
| **Maintainability** | Developer adds a new feature | Clear component structure and documentation allow for adding the feature without extensive refactoring |
| **Internationalization** | User changes language | All UI text changes to the selected language without requiring page reload |

## 11. Risks and Technical Debts

| Risk/Debt | Description | Mitigation |
|-----------|-------------|------------|
| **Device Camera Compatibility** | Camera access and barcode scanning functionality varies across devices | Thorough device testing and fallback to manual barcode entry |
| **API Dependency** | Frontend relies heavily on the Veganify API | Implement graceful error handling and user-friendly error messages |
| **Bundle Size** | JavaScript bundle size may impact performance on slower devices | Optimize imports, use code splitting, and lazy loading |
| **Test Coverage** | Limited test coverage for UI components | Increase test coverage with focus on critical paths |
| **Legacy CSS Structure** | Some CSS follows older patterns | Gradual refactoring to more maintainable SCSS modules |

## 12. Glossary

| Term | Definition |
|------|------------|
| **PWA** | Progressive Web App - web applications that can be installed like native apps |
| **SSR** | Server-Side Rendering - generating HTML on the server for better performance |
| **EAN** | European Article Number - standard type of barcode used globally |
| **UPC** | Universal Product Code - barcode symbology used primarily in North America |
| **Veganify API** | Backend service that provides data about product vegan status |
| **next-intl** | Internationalization library for Next.js applications |
| **Quagga.js** | JavaScript barcode scanner library used for camera scanning |
| **Ingredients Checker** | Feature that analyzes lists of ingredients for vegan status |
