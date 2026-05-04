# Job Stories & Acceptance Criteria

## 1. Search Healthy Recipes

**Job Story:**  
As a subscriber, I want to search for healthy recipes using ingredients I have so that I can prepare meals easily.

**Acceptance Criteria:**
- Given that I am on the recipe search page  
  When I enter one or more ingredients  
  Then I see recipes that match those ingredients  

- Given that no recipes match  
  When I perform the search  
  Then I see a message saying "No matching recipes found"


---

## 2. Filter Recipes

**Job Story:**  
As a subscriber, I want to filter recipes (e.g., low salt, quick meals) so that I can find meals that fit my health needs.

**Acceptance Criteria:**
- Given that I have searched for recipes  
  When I apply a filter (e.g., low salt)  
  Then I see only recipes that match the filter  

- Given that no recipes match the filter  
  When I apply it  
  Then I see a message suggesting I adjust filters  


---

## 3. Save Favourite Recipes

**Job Story:**  
As a subscriber, I want to save recipes so that I can easily access them later.

**Acceptance Criteria:**
- Given that I am viewing a recipe  
  When I click "Save"  
  Then the recipe is added to my favourites  

- Given that I have saved recipes  
  When I open my favourites  
  Then I see my saved recipes  

- Given that I have no saved recipes  
  When I open favourites  
  Then I see "No saved recipes"


---

## 4. View Recipe Details

**Job Story:**  
As a subscriber, I want to view recipe details so that I can follow instructions and cook the meal.

**Acceptance Criteria:**
- Given that I select a recipe  
  When I open it  
  Then I see ingredients and step-by-step instructions  


---

## 5. Daily Reminder Notifications

**Job Story:**  
As a subscriber, I want to receive daily reminders to log my meals so that I stay consistent with healthy eating.

**Acceptance Criteria:**
- Given that I enable reminders  
  When I select a time  
  Then the system schedules daily notifications  

- Given that I disable reminders  
  When I turn them off  
  Then notifications stop  


---

## 6. Log Meals

**Job Story:**  
As a subscriber, I want to log my meals quickly so that I can track what I eat daily.

**Acceptance Criteria:**
- Given that I select a saved or recent meal  
  When I confirm  
  Then the meal is logged  

- Given that an error occurs  
  When I log a meal  
  Then an error message is displayed  


---

## 7. View Weekly Progress (Optional / Advanced)

**Job Story:**  
As a subscriber, I want to view my weekly eating habits so that I can track my progress.

**Acceptance Criteria:**
- Given that I have logged meals  
  When I view weekly summary  
  Then I see an overview of my meals  

- Given that no data exists  
  When I open summary  
  Then I see "No data available"


---