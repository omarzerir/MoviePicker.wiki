# **MoviePicker API - Wiki**  

## **Overview**  
MoviePicker API is a backend service that simplifies movie selection based on user preferences, such as **year** and **genre IDs**. It bridges the TMDB API, allowing users to create **guest sessions** and manage their **‘watched’**, **‘wishlist’**, and **‘ignored’** movie lists.  

---

## **Architecture**  

The application follows a layered architecture to ensure separation of concerns and maintainability:  

### **1. Endpoint Layer (Minimal APIs)**  
- Serves as the entry point for API requests.  
- **Handles GET requests** by forwarding them to the appropriate service.  
- Processes data received from the service layer and returns **standardized success responses**.  

### **2. Service Layer (Business Logic)**  
- Responsible for **business logic, data mapping, and validation**.  
- Acts as an intermediary between the **data layer** (remote/local) and **endpoint layer**.  
- Ensures data consistency and integrates information from multiple sources.  

### **3. Data Layer (Local & Remote Data)**  
- **Local Data:**  
  - **PostgreSQL** (Primary database for persistent storage).  
  - **Redis** (Cache for session management).  
- **Remote Data:**  
  - **TMDB API** (Fetched using `HttpClient` for real-time movie data).  

### **4. Middleware Components**  
- **Error Handling Middleware:** Catches and processes all exceptions globally.  
- **Authentication Middleware:** Ensures endpoints requiring authentication headers are properly validated.  

---

## **Features**  

### **1. Genres Management**  
- A **background task** fetches genres from TMDB at application startup.  
- If fetching fails, the app continues running without issues.  
- Successfully retrieved genres are **stored in the database** and refreshed **every 14 days**.  
- **Endpoint:** Retrieves genres from the database instead of querying TMDB directly (falls back to TMDB if the database is empty).  

### **2. Movie Selection**  
- Movies are fetched **based on session preferences** (year & genre IDs).  
- Requires a **valid session ID** to retrieve personalized movie suggestions.  
- No movies are **stored in the database** at this level; all data comes from TMDB dynamically.  

### **3. Session Management**  
- **Create Session:** Generates a new session ID and stores it in Redis.  
- **Session Expiry:** Sessions automatically expire **30 minutes after the last interaction** (update, retrieval, etc.).  
- **Get Session:** Retrieves an existing session by ID.  
- **Update Session Preferences:**  
  - **Year (optional, nullable)**  
  - **Genre IDs (optional, up to 4 IDs, e.g., `1,2,3,4`)**  
- **Update Session Movies:** Adds a movie to a specific selection type (**watched, wishlist, ignored, delete**).  
- **Movie Storage:**  
  - Selected movies are saved in the database, but **only one instance of each movie exists**.  
  - Each session maintains **its own selection type** for the same movie.  
- **Check Session:** Verifies session existence (useful for clients needing explicit validation).  
- **Delete Session:** Removes a session from Redis.  
- **Automatic Expiration Handling:** The data layer **rejects operations on expired sessions**, eliminating the need for manual validation by the consumer.  

---

## **Dependency Injection & Testing**  
- The app follows **Dependency Injection (DI)** principles, with each layer depending on **interfaces from other layers**.  
- This approach enables **easier unit testing** and maintains **loose coupling** between components.  
- **Testing Status:** While the app **is not fully unit tested**, some features **have been covered with unit tests**.  

---

## **Conclusion**  
MoviePicker API is designed to be **scalable, efficient, and maintainable**, with clear separation between its layers. It leverages **Redis for session management**, **PostgreSQL for persistent storage**, and **TMDB API** for real-time movie data.
This should be well-structured and concise for the wiki. Let me know if you want any tweaks! 🚀