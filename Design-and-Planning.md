## Initial Design Ideas

We initially created a few UI wireframes during the design stage to envision how we want the website to look. The goal was to keep the interface accessible and easy to use, especially for users who are not very experienced with technology.
Page flow:

```mermaid
flowchart TD
    A[Login / Register] -->|Subscriber| B[Dashboard - Subscriber]
    A -->|Professional| C[Dashboard - Professional]

    B --> D[Diary]
    B --> E[Recipe Search]
    B --> F[My Profile]
    B --> G[Messages]
    B --> H[Nutritional Goals]

    D --> D1[Add Food Entry]
    D --> D3[View Daily Summary]

    E --> E1[Recipe List / Search Results]
    E1 --> E2[Recipe Detail]
    E2 --> E3[Rate & Comment]
    E2 --> E4[Add to Favourites]

    F --> F1[Edit Profile]
    F --> F2[My Favourites]

    G --> G1[Chat with Professional]

    C --> J[Messages]
    C --> K[Professional Profile]

    C --> I1[Client Detail / Diary View]
    C --> I2[Direct Message]

  
```

---


<img width="449" height="660" alt="ui design" src="https://github.com/user-attachments/assets/5659e79d-f3d7-4590-a83c-bfd3d697efaf" />


