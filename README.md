# ToyShop – Online Toy Store
ToyShop is an Angular-based e-commerce application developed to simulate the functionality of an online toy store. It provides users with an interactive shopping experience, allowing them to browse products, manage shopping carts, create accounts, and interact with other customers through product reviews.

## Features
### User Authentication
- User registration and login.
- Individual user accounts.
### Product Catalog
- Browse available toys.
- View individual toy details.
- Search products by name.
- Filter products by:
  - Toy type / category.
  - Recommended age group.
  - Target group / gender.
  - Minimum and maximum price.
### Shopping Cart
- Add and remove toys from the shopping cart.
- Automatic calculation of the total price.
- Separate shopping cart for each user.
### Product Reviews
- Submit reviews for individual toys.
- Read reviews submitted by other users.
- Display the name of the user who submitted each review.
## Technologies Used
- **Angular 21.2.2** – Frontend framework.
- **TypeScript** – Application logic.
- **HTML5 & CSS3** – Structure and styling.
- **Angular Material** – UI components.
- **RxJS** – Asynchronous data handling.
- **REST API** – External product data integration.
- 
## API Integration
The application uses an external REST API hosted at `https://toy.pequla.com/api` to retrieve toy information and related product data.
**Current API Status:** The API is currently unavailable and returns HTTP 503 (Service Unavailable). Consequently, product listings and certain product-related features may not work until the external service is restored.
The API is externally hosted and is not included in this repository.

## Getting Started
### Prerequisites
- Node.js
- npm
- Angular CLI
### Installation
1. Clone the repository:
   ```bash
   git clone [REPOSITORY_URL]
   ```
2. Navigate to the project directory:
   ```bash
   cd ToyShop
   ```
3. Install project dependencies:
   ```bash
   npm install
   ```
### Development Server
Start the local development server:
```bash
ng serve
```
Once the server is running, open your browser and navigate to:
```text
http://localhost:4200/
```
The application automatically reloads whenever source files are modified.

### Production Build
To build the project, run:
```bash
ng build
```
The generated build artifacts are stored in the `dist/` directory.
### Unit Tests
To execute unit tests using Vitest, run:
```bash
ng test
```

## Project Purpose
ToyShop was developed as an academic project to demonstrate practical frontend development skills, focusing on Angular, component-based architecture, REST API integration, user authentication, data management, and interactive e-commerce functionality.
## Project Status

**Academic Project – Development Completed**

The application implements the core functionality of an online toy store. Its product-related functionality currently depends on the availability of the external REST API.
