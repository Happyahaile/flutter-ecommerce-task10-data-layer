# Task 10 - Data Overview Layer (Clean Architecture)

This Flutter project follows Clean Architecture principles to improve code organization, separation of concerns, and maintainability.

## Folder Structure
- `lib/core/`
  - Shared core utilities, common components, and error handling logic.
- `lib/features/`
  - Contains feature modules.
- `lib/features/product/`
  - Main product feature module for the ecommerce app.
  - `data/` → Models, data sources, repository implementations
  - `domain/` → Entities, repository contracts, use cases
  - `presentation/` → UI screens and widgets

## Data Layer Overview
The **data layer** contains `ProductModel`, which extends the `Product` entity and adds JSON serialization logic.

### ProductModel
- `fromJson(Map<String, dynamic>)` converts JSON into a ProductModel object
- `toJson()` converts ProductModel into JSON format

## Data Flow (High Level)
1. UI (presentation layer) requests product operations
2. Use cases (domain layer) define business logic
3. Repository connects domain and data layers
4. ProductModel handles JSON conversion in the data layer

## Testing
Unit tests are included to validate `ProductModel`:
- Ensures `ProductModel` is a subclass of `Product`
- Tests `fromJson()` conversion
- Tests `toJson()` conversion

Run tests using:
```bash
flutter test
