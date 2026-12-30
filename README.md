# Coffee Order App

A Flutter coffee ordering mobile application built with **GetX** for state management and structured around the **MVC (Model–View–Controller)** pattern using local static data.

## Features

- **Browse & Search:** Explore drinks from the menu with category filtering and real-time search.
- **Product Selection & Details:** Inspect drink options and details across dedicated detail views.
- **Cart & Orders:** Add selected products to the cart and review items on the Order screen.
- **Favorites:** Save and view favorite products.
- **User Profile:** Dedicated profile screen for account/user info.

## Tech Stack & Architecture

- **Framework:** Flutter & Dart
- **State Management:** [GetX](https://pub.dev/packages/get) (open source)
- **Architecture:** MVC (Model–View–Controller)
- **Data Layer:** Local static mock data

```text
lib/
├── models/       # Data models (products, categories, cart/order items)
├── views/        # Screens & reusable UI widgets (Home, Menu, Detail, Order, Profile)
├── controllers/  # GetX controllers handling filtering, search, cart & favorites state
└── data/         # Static mock datasets
```

## Screenshots

<table>
  <tr>
    <th align="center">Home</th>
    <th align="center">Menu</th>
    <th align="center">Detail (1)</th>
  </tr>
  <tr>
    <td align="center"><img width="240" alt="Home Screen" src="https://github.com/user-attachments/assets/8e0ef5eb-9b57-4c3d-a73c-7bc200eab25d" /></td>
    <td align="center"><img width="240" alt="Menu Screen" src="https://github.com/user-attachments/assets/4c73e175-dd0e-450f-ae04-1aa3ad014f78" /></td>
    <td align="center"><img width="240" alt="Detail Screen 1" src="https://github.com/user-attachments/assets/ac30dd1e-f09e-42af-81d6-4760f1eeda79" /></td>
  </tr>
  <tr>
    <th align="center">Detail (2)</th>
    <th align="center">Order</th>
    <th align="center">Profile</th>
  </tr>
  <tr>
    <td align="center"><img width="240" alt="Detail Screen 2" src="https://github.com/user-attachments/assets/d2faa8fd-fa01-44a6-a746-2e3688c1de1d" /></td>
    <td align="center"><img width="240" alt="Order Screen" src="https://github.com/user-attachments/assets/94a2e892-10b8-48fd-9609-4eb5a17b82f7" /></td>
    <td align="center"><img width="240" alt="Profile Screen" src="https://github.com/user-attachments/assets/9050755a-0270-42b1-a91c-6d732bd2f071" /></td>
  </tr>
</table>
