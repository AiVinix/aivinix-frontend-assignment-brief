# AiVinix Frontend Assignment

Hi!

Thanks for taking the time to try our frontend assignment.

This assignment is designed for junior frontend candidates. It includes a design implementation task and a small product-management application, so we can understand how you approach layout, responsiveness, component structure, API integration, forms, state management, and common frontend workflows.

The assignment has two parts:

1. Build a responsive HTML/CSS page from a Figma design
2. Build a mini Product Admin app with React or Next.js

## Part 1: Figma to HTML/CSS

Build a responsive HTML/CSS page from this Figma design:

[https://www.figma.com/design/CKZmOQBmTA939HBtATrvNG/Untitled?node-id=0-1&p=f&t=He1b9azU9Vjd1ZlC-0](https://www.figma.com/design/CKZmOQBmTA939HBtATrvNG/Untitled?node-id=0-1&p=f&t=He1b9azU9Vjd1ZlC-0)

Please focus on:

- Matching the layout, spacing, typography, colors, and visual hierarchy from the design
- Writing clean HTML structure
- Writing clear styling code
- Making the page responsive for mobile, tablet, and desktop
- Keeping the implementation readable and maintainable

Please check the page at representative viewport sizes:

- Mobile: around `390px` wide
- Tablet: around `768px` wide
- Desktop: around `1440px` wide

You may use any styling approach you are comfortable with, including plain CSS, CSS Modules, SCSS, utility CSS, or a UI library.

If you cannot export an asset from Figma, use a reasonable placeholder and mention it in your README.

## Part 2: Product Admin App

Build a mini product admin app with these main screens:

- Product list
- Product detail
- Create product
- Edit product
- Favorites or recently viewed products

You may use either:

- React + Vite + React Router
- Next.js with the built-in Next.js router

If you choose React + Vite, please use **React Router**. If you choose Next.js, using the Next.js router is enough.

## Product model

Use a product model similar to this:

```ts
type Product = {
  id: number;
  name: string;
  category: string;
  price: number;
  stock: number;
  status: "active" | "inactive";
  description: string;
  createdAt: string;
};
```

The hosted API already includes sample products for table, search, filter, sort, and pagination workflows.

## API

We provide a hosted Product Admin API for this assignment. Please use it for data fetching and CRUD operations.

Base API URL:

```text
https://187.127.214.49
```

API documentation:

```text
https://187.127.214.49/docs
```

OpenAPI JSON:

```text
https://187.127.214.49/openapi.json
```

The API has CORS enabled, so it can be called from your local frontend app or from a deployed frontend URL.

This is a shared assignment API. Please use test-only data, and assume records may change while the assignment is available.

Available routes:

```text
GET    /health
GET    /products
GET    /products/:id
POST   /products
PUT    /products/:id
DELETE /products/:id
```

### List products

```text
GET /products
```

Supported query parameters:

```text
search      Search by product name
category    Filter by category
status      Filter by active or inactive
sortBy      Sort by name, category, price, stock, status, or createdAt
sortOrder   asc or desc
page        Page number, starting from 1
pageSize    Number of products per page
```

Example:

```text
GET /products?search=monitor&status=active&sortBy=price&sortOrder=desc&page=1&pageSize=10
```

Example response shape:

```json
{
  "data": [
    {
      "id": 1,
      "name": "Wireless Keyboard",
      "category": "Accessories",
      "price": 79,
      "stock": 24,
      "status": "active",
      "description": "Compact wireless keyboard for daily office use.",
      "createdAt": "2026-01-05T09:00:00.000Z"
    }
  ],
  "meta": {
    "page": 1,
    "pageSize": 10,
    "total": 1,
    "totalPages": 1
  }
}
```

### Create or update product

Use the same body shape for `POST /products` and `PUT /products/:id`:

```json
{
  "name": "Wireless Keyboard",
  "category": "Accessories",
  "price": 79,
  "stock": 24,
  "status": "active",
  "description": "Compact wireless keyboard for daily office use."
}
```

Validation errors return HTTP `400` with this shape:

```json
{
  "message": "Validation failed",
  "errors": {
    "name": "Name must be at least 3 characters."
  }
}
```

Your frontend should treat the data source as asynchronous. Please include loading, error, and empty states where appropriate.

## Product expectations

Here is what the product team expects at a high level:

- A user can see a list of products.
- The app header should include product search with a search button.
- A user can search products by name.
- A user can filter products by category and status.
- A user can sort products by price, stock, or created date.
- Products are split into pages when there are many of them.
- A user can open a product detail page.
- A user can create a new product.
- A user can edit an existing product.
- A user can delete a product after confirming the action.
- Creating, editing, or deleting a product should update the product list correctly.
- A user can mark products as favorites or see recently viewed products.
- Favorites or recently viewed products should be persisted with `localStorage`.
- The UI should be responsive enough to work on desktop and mobile widths.

Not every detail has been fully specified. For example, we have not specified:

- The exact visual design
- The exact category list
- Whether search, sort, and pagination are client-side or server-side
- How products with the same name should be handled
- The exact behavior when API operations fail
- Whether table state should be stored in the URL

This is intentional. If something is unclear, write down the assumption you used. We care about practical judgment and clear reasoning.

## Your task

Please complete both parts as if they were being prepared for a first review.

We would like to see:

1. A responsive implementation of the Figma design
2. A working React or Next.js Product Admin application
3. Clean component structure
4. Good UI implementation, styling, and responsive behavior
5. API integration using React Query or TanStack Query
6. Routing between list, detail, create, and edit screens
7. A product form with validation and good UX
8. A product table with search, filter, sort, pagination, and delete
9. State management using a library such as Zustand, Redux Toolkit, or another reasonable choice
10. Reading from and writing to `localStorage`
11. A short README explaining how to run and review your work

You do not need to implement every possible edge case. Choose sensible priorities and keep the application usable.

## Technical requirements

### Styling

You may use any styling approach you are comfortable with, for example:

- Plain CSS
- CSS Modules
- SCSS
- Utility CSS
- A component UI library

Your UI should include:

- App layout with header and sidebar or navigation
- Header search button
- Product table
- Buttons
- Inputs
- Select fields
- Form validation messages
- Confirmation UI for deleting a product
- Basic responsive behavior
- Clear hover, focus, disabled, loading, empty, and error states

Pixel-perfect design is not required, but spacing, alignment, typography, and responsiveness should be handled carefully.

### Routing

Use routes similar to these:

```text
/products
/products/new
/products/:id
/products/:id/edit
```

If you use Next.js, implement the equivalent pages or app routes.

### Data fetching

Use React Query or TanStack Query for API integration.

Expected behavior:

- Fetch product list
- Fetch product detail
- Create product
- Update product
- Delete product
- Show loading states
- Show error states
- Refresh or update cached data after mutations

### Product table

The product list should include:

- Product name
- Category
- Price
- Stock
- Status
- Created date
- Row actions for view, edit, and delete

The table should support:

- Search by product name
- Filter by category
- Filter by status
- Sort by price, stock, or created date
- Pagination
- Delete confirmation

Nice to have:

- Debounced search
- Keeping search, filters, sort, or page in URL query parameters
- Sensible component splitting for table rows and controls
- Avoiding unnecessary re-renders where it is reasonable to do so

### Product form

The create and edit screens should include a form with these fields:

- `name`: required, minimum 3 characters
- `category`: required
- `price`: required, number greater than 0
- `stock`: required, integer greater than or equal to 0
- `status`: active or inactive
- `description`: optional, maximum 500 characters

Expected behavior:

- Show clear validation messages
- Disable submit while submitting
- Handle API success and failure
- Provide reset or cancel behavior
- Avoid unnecessary form re-renders where practical

You may use `react-hook-form`, Formik, or your own form implementation.

### State management

Use a state management solution for at least one meaningful part of the app. For example:

- Sidebar collapsed state
- Favorite products
- Recently viewed products
- Persisted table preferences
- Selected filters

You may use Zustand, Redux Toolkit, Context API, Jotai, or another reasonable option. Be ready to explain your choice.

### localStorage

Use `localStorage` for at least one feature, such as:

- Favorite products
- Recently viewed products
- Sidebar collapsed state
- Table settings

Expected behavior:

- Load initial data from `localStorage`
- Write updates back to `localStorage`
- Avoid crashing if the stored value is missing or has an invalid format

## Suggested priorities

If time is limited, focus on this order:

1. The Figma page is implemented and responsive for mobile, tablet, and desktop
2. The Product Admin app runs and routes work
3. Product list loads from the hosted API
4. Product CRUD works
5. Form validation is clear
6. Table search, filter, sort, and pagination are usable
7. CSS is clean and responsive enough
8. State management and `localStorage` are included
9. Error, loading, and empty states are handled
10. README is clear

## Using AI is welcome

You may use ChatGPT, Codex, Claude, Gemini, Copilot, or other AI tools during this assignment.

AI can help you generate sample data, debug an error, improve CSS, or compare implementation options. Please still review its output and make the final engineering decisions yourself.

In your submission, add a short note covering:

- Which AI tools you used
- What you used them for
- One example where you checked, changed, or rejected an AI suggestion

There is no penalty for not using AI.

## Suggested submission

Please submit a GitHub, GitLab, Bitbucket, or archive link containing your source code.

Your submission should include a README with:

- How to install dependencies
- How to run the frontend app
- Where to find Part 1 and Part 2 in your project
- Which tech stack you used
- Which features you completed
- Any known limitations or unfinished items
- Your AI usage note, if any

Please make sure we can run your project from a fresh checkout.

When you are finished, please email your assignment to:

**[recruit@aivinix.com](mailto:recruit@aivinix.com)**

If your submission uses private links, please check that we have permission to open them.
