````md
# Task 10 - Data Overview Layer (Flutter Clean Architecture)

This project is a simple eCommerce Flutter app organized using **Clean Architecture** principles.  
The main focus of this task is implementing the **Data Overview Layer** by adding a `ProductModel` with JSON conversion and writing unit tests for it.

## Architecture Overview (Clean Architecture)

The project is structured to separate responsibilities into different layers:

- **Presentation Layer**
  - UI screens and widgets (what the user sees)
- **Domain Layer**
  - Business logic (entities, repositories, use cases)
- **Data Layer**
  - Models and data conversion (JSON mapping, data sources)

## Folder Structure

```txt
lib/
  core/
    features/
      product/
        data/
          models/
            product_model.dart
        domain/
          entities/
            product.dart
  routes/
  screens/
  widgets/

test/
  features/
    product/
      data/
        models/
          product_model_test.dart
````

## Data Layer (ProductModel)

`ProductModel` mirrors the `Product` entity and supports JSON conversion:

* `ProductModel.fromJson(Map<String, dynamic>)`
* `ProductModel.toJson()`

This makes it easy to map API/JSON data into usable objects inside the app.

## Data Flow (High Level)

1. UI screens request product data or operations.
2. Domain layer defines the product structure using the `Product` entity.
3. Data layer uses `ProductModel` to convert between JSON and Dart objects.
4. Unit tests ensure JSON conversion works correctly.

## Testing

Unit tests are added to validate `ProductModel` behavior:

* Confirms `ProductModel` is a subclass of `Product`
* Tests `fromJson()` conversion
* Tests `toJson()` conversion

Run tests using:

```bash
flutter test
```

## How to Run the App

```bash
flutter pub get
flutter run
```

---

**Task 10 Submission: Data Overview Layer**
