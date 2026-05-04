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

## 5. Provide feedback

**Job Story:**  
As a health professional, I want to provide structured feedback to my clients via direct messaging so that they can improve their eating habits.

**Acceptance Criteria:**
- Given that I attempt to send an empty message
  When I click submit
  Then the system displays an error message and prevents submission  

- Given that I have sent a message to a client
  When the client logs into their account
  Then they can view the feedback in their messages with their health professional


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

## 7. Provide feedback

**Job Story:**  
As a health professional, I want to view aggregated weekly summaries for each client so that I do not need to review raw daily logs.

**Acceptance Criteria:**
- Given that I am viewing a client’s weekly summary
  When the weekly summary is generated
  Then the system displays whether calorie intake has increased or decreased compared to the previous week

- Given that I am viewing a client’s weekly summary
  When no food entries exist for the selected 7-day period
  Then the system displays a “No entries” message

---


## 8. View client calorie target

**Job Story:**  
As a health professional, I want to see when a client's calorie intake exceeds their goal so that I can send them feedback accordingly to keep them on track.

**Acceptance Criteria:**
- Given that a client has a personalised calorie target set
  When the weekly average intake exceeds the target
  Then the system highlights the weekly summary and displays a 'needs attention' message

---



## 9. View Weekly Progress (Optional / Advanced)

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