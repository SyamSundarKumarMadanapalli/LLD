# Library Management System

---

# 1. Requirements Gathering

## Functional Requirements
- ###  1. Book Management
  - Add, update, delete books
  - Each book has multiple copies
  - Each copy has unique ID and availability status
  - Books categorized (novels, history, politics, etc.)
- ### 2. Search & Discovery
  - Search books by:
    - Title
    - Author
    - Category
  - View availability of copies
- ### 3. User Management
  - Register/ Login users
  - Maintain user profiles
  - Track borrowed books
- ### 4. Borrowing System
  - User can borrow up to 3 books 
  - System checks availability before issuing
  - Assign due date during issue
  - Track issued books
- ### 5. Return & Renewal
  - User can return books
  - Update availability
  - Allow renewal (if no reservation exists)
- ### 6. Reservation System
  - Users can reserve unavailable books
  - Queue-based reservation
- ### 7. Fine Management
  - Calculate fine based on delay
  - Payment tracking
- ### 8. Librarian Actions
  - Issue/return books
  - Manage users
  - Manage inventory

## Non-Functional Requirements
- Scalable for multiple users and multiple branches
- High availability
- Consistency (prevent double booking)
- Low latency for search

---

# 2. Back-of-the-Envelope Estimation
- Total users: ~500
- Total books: ~20000

### Traffic estimation
- Book searching rate: 15 books/min
- Login users rate: 30 users/min

### Storage
- Active users: ~350
- Borrowing History: Scalable DB

### Latency Target
- Fast Searching: O(log n)