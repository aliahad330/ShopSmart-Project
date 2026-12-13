# ShopSmart: GUI-Based Online Shopping System (C++17 + Raylib)

ShopSmart is a desktop online shopping app made as a Data Structures and Algorithms (DSA) course project at Riphah International University, Islamabad. A customer can sign up, browse clothes for men, women and kids, search products by ID, fill a cart and place an order. VIP customers' orders are dispatched before normal orders.

**Team:** Ali Ahad and Ali Haider, BS Computer Systems Engineering

## Features

- Sign-up with 7 fields (name, phone, email, address, postal code, username, password), all validated
- Login and password recovery
- Category dashboard with a VIP progress bar and live queue counts
- Catalog with 6 products per page and Previous / Next browsing
- Search by Product ID, which shows how many tree steps were used
- Cart with quantity buttons, remove, and "Undo last added item"
- Delivery costs Rs 250, free for a subtotal of Rs 5,000 or more
- VIP rule: an order is VIP when past purchases plus the cart total are more than Rs 20,000. VIP status is kept once earned.
- Checkout with Cash on Delivery, Card (16 digits) or Mobile Wallet. Stock is checked again before the order is placed.
- Two queues: VIP orders are always dispatched first
- Data is saved in text files, so accounts, stock, orders and queues remain after a restart

## Data Structures

All data structures are written by hand in `src/DataStructures.h`. No `std::list`, `std::stack`, `std::queue` or `std::map` is used.

| Structure | Used for | Cost |
| --- | --- | --- |
| Binary Search Tree | Product catalog and stock, keyed by Product ID | O(log n) search when balanced |
| Singly Linked List | Customers, cart and order history | O(1) append (tail pointer) |
| Doubly Linked List | Product IDs of each category, for Previous / Next | O(1) per step |
| Stack | Screen history (Back button) and Undo | O(1) |
| Queue (two objects) | VIP orders and normal orders | O(1) |

The tree is loaded median-first, so it stays balanced. With the 24 sample products its height is 5, so any product is found in at most 5 steps.

## Project Structure

```
src/main.cpp            Raylib GUI: screens, buttons, forms
src/ShopSystem.h/.cpp   Logic: accounts, cart, VIP rule, checkout, queues, file saving
src/DataStructures.h    Hand-written linked lists, stack, queue and BST
src/Models.h            Product, Customer, CartItem and Order records
data/                   products.csv, users.csv, orders.csv (pipe-separated text)
assets/fonts/           Inter font (SIL Open Font License)
tests/test_core.cpp     Console tests for the data structures and shop logic
tests/gui_smoke/        Scripted interface test with a mock Raylib
```

## Build and Run

Requirements: a C++17 compiler, CMake 3.14 or newer, and raylib 5.0 or newer (CMake downloads raylib automatically if it is not installed).

With CMake:

```
cmake -S . -B build
cmake --build build
./build/ShopSmart
```

Without CMake, on Windows with MinGW:

```
g++ -std=c++17 src/main.cpp src/ShopSystem.cpp -o ShopSmart -lraylib -lopengl32 -lgdi32 -lwinmm
```

On Linux:

```
g++ -std=c++17 src/main.cpp src/ShopSystem.cpp -o ShopSmart -lraylib -lGL -lm -lpthread -ldl -lrt -lX11
```

Keep the `data/` and `assets/` folders next to the executable.

## Running the Tests

```
g++ -std=c++17 tests/test_core.cpp src/ShopSystem.cpp -Isrc -o core_tests
./core_tests
```

The expected result is `109 passed, 0 failed`. The tests were also run with AddressSanitizer and UndefinedBehaviorSanitizer, with no errors. The interface smoke test (`tests/gui_smoke/run.sh`) checks 32 expectations.

## Using the App

1. Sign up with all 7 fields, or log in. No accounts are built in.
2. Choose a category and browse with Previous / Next, or type a Product ID in the search box.
3. Set the quantity and press Add to cart. Use "Undo last added item" to remove the latest addition.
4. Open the cart and press "Proceed to checkout".
5. Enter the shipping and payment details and place the order.
6. Press "Dispatch next order (demo)" on the confirmation screen to see VIP-first dispatch.

## Accounts and Data

- `data/users.csv` starts empty. Create your own account with Sign Up.
- To change products, edit `data/products.csv`. Each line is `id|category|name|price|stock`, where category is 0 for Men, 1 for Women and 2 for Kids.
- Passwords are stored as a hash with a fixed prefix. This is fine for coursework but not for a real shop.

## Limitations

- Data is kept in local text files. There is no server or database, and the app is meant for one user at a time.
- The tree does not rebalance itself. It stays balanced only because of the median-first loading.
- Payment is simulated.
- Password hashing is simple and not production-grade.

## Future Work

- Replace the binary search tree with an AVL or Red-Black tree.
- Add an admin panel for products and stock, and an order history screen for customers.
- Move the data to a real database and use a slow, salted password hash such as bcrypt or Argon2.

## Conclusion

ShopSmart shows how data structures solve real problems in a simple shop. The binary search tree makes product search fast. The singly linked lists store customers, the cart and orders. The doubly linked list makes browsing a category easy in both directions. The stack handles the Back button and Undo, and two queues make sure VIP customers are served first.

The logic is kept separate from the Raylib interface, which made the system easy to test. 109 automated checks cover the whole shopping flow, and they pass with no memory errors. All the features planned in the proposal were implemented. The project can be extended with a self-balancing tree, an admin panel and a database.
