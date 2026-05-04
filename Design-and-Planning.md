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


## Application-layer class diagram

```mermaid
classDiagram
    direction LR

    %% --- core platform / config ---
    class Application {
        +main()
        +Security()
        +Database()
        +Routing()
        +Templating()
    }
    class UserSession {
        +Int userId
        +String fullName
        +String email
        +String role
        +String initials
    }

    %% --- auth feature ---
    class Users {
        <<Exposed Table>>
        +id: int
        +email: varchar
        +passwordHash: varchar
        +fullName: varchar
        +role: varchar
    }
    class UserService {
        <<object>>
        +register(name, email, password, role) Int?
        +authenticate(email, password) Map?
        +getById(id) Map?
    }
    class AuthRoutes {
        <<route extension>>
        +authRoutes()
    }

    %% --- diary feature ---
    class FoodItems {
        <<Exposed Table>>
    }
    class FoodDiaryEntries {
        <<Exposed Table>>
    }
    class NutritionalGoals {
        <<Exposed Table>>
    }
    class DiaryService {
        <<object>>
        +getEntriesForDate(userId, date) List
        +getDailySummary(userId, date) Map
        +getWeeklySummary(userId) List
        +addEntry(...)
        +deleteEntry(id, userId)
        +searchFood(query) List
    }
    class DiaryRoutes {
        <<route extension>>
        +diaryRoutes()
    }
    class DashboardRoutes {
        <<route extension>>
        +dashboardRoutes()
    }

    %% --- goals feature ---
    class GoalService {
        <<object>>
        +saveGoals(userId, cal, prot, carb, fat, fiber)
        +getGoals(userId) Map?
    }
    class GoalRoutes {
        <<route extension>>
        +goalRoutes()
    }

    %% --- recipes feature ---
    class Recipes {
        <<Exposed Table>>
    }
    class RecipeIngredients {
        <<Exposed Table>>
    }
    class RecipeSteps {
        <<Exposed Table>>
    }
    class RecipeRatings {
        <<Exposed Table>>
    }
    class RecipeFavourites {
        <<Exposed Table>>
    }
    class RecipeService {
        <<object>>
        +searchRecipes(query, difficulty) List
        +getRecipeDetail(id) Map?
        +isFavourite(userId, recipeId) Bool
        +toggleFavourite(userId, recipeId) Bool
        +addRating(userId, recipeId, rating, comment)
        +getUserFavourites(userId) List
    }
    class RecipeRoutes {
        <<route extension>>
        +recipeRoutes()
    }

    %% --- messages feature ---
    class AdviceMessages {
        <<Exposed Table>>
    }
    class MessageService {
        <<object>>
        +sendMessage(senderId, receiverId, body)
        +getConversation(userA, userB) List
        +getUnreadCount(userId) Int
        +listConversations(userId) List
    }
    class MessageRoutes {
        <<route extension>>
        +messageRoutes()
    }

    %% --- professional feature ---
    class ProfessionalProfiles {
        <<Exposed Table>>
    }
    class ClientRelationships {
        <<Exposed Table>>
    }
    class ProfessionalRoutes {
        <<route extension>>
        +professionalRoutes()
        -hasActiveRelationship(proId, subId) Bool
    }

    %% --- profile feature ---
    class ProfileRoutes {
        <<route extension>>
        +profileRoutes()
    }

    %% --- seed ---
    class SeedData {
        <<object>>
        +seedIfEmpty()
    }

    %% --- relationships ---
    Application --> UserSession : reads from cookie
    Application --> AuthRoutes
    Application --> DiaryRoutes
    Application --> DashboardRoutes
    Application --> GoalRoutes
    Application --> RecipeRoutes
    Application --> MessageRoutes
    Application --> ProfessionalRoutes
    Application --> ProfileRoutes
    Application --> SeedData

    AuthRoutes --> UserService
    UserService --> Users

    DiaryRoutes --> DiaryService
    DashboardRoutes --> DiaryService
    DashboardRoutes --> GoalService
    DiaryService --> FoodDiaryEntries
    DiaryService --> FoodItems

    GoalRoutes --> GoalService
    GoalService --> NutritionalGoals

    RecipeRoutes --> RecipeService
    RecipeService --> Recipes
    RecipeService --> RecipeIngredients
    RecipeService --> RecipeSteps
    RecipeService --> RecipeRatings
    RecipeService --> RecipeFavourites
    RecipeService --> FoodItems

    MessageRoutes --> MessageService
    MessageService --> AdviceMessages

    ProfessionalRoutes --> DiaryService
    ProfessionalRoutes --> GoalService
    ProfessionalRoutes --> MessageService
    ProfessionalRoutes --> ClientRelationships
    ProfessionalRoutes --> Users

    ProfileRoutes --> RecipeService
    ProfileRoutes --> Users

    SeedData --> Users
    SeedData --> FoodItems
    SeedData --> Recipes
    SeedData --> NutritionalGoals
    SeedData --> ClientRelationships
    SeedData --> AdviceMessages
```
---
