# MAJOR PROJECT – PHASE 1: SYSTEM ANALYSIS REPORT

Hello! I have completed a thorough analysis of your existing project, InsightOS. Here is the detailed breakdown in beginner-friendly language, as requested. I have not written any new code.

---

## Step 1 – Project DNA Analysis

**What is your current system?**
Your current system is an advanced AI-powered data analysis tool called "InsightOS". It acts like a virtual Chief Information Officer (CIO). Instead of clicking buttons to find data, business owners can type questions in plain English (e.g., "Show me high-risk users"), and the system uses AI to fetch the data and draw charts automatically.

*   **Folder Structure**: It is organized neatly into "backend" folders (`app/api`, `app/models`, `app/orchestration`) and a "frontend" folder (`frontend/` containing HTML and JavaScript).
*   **Technologies Used**:
    *   **Python & FastAPI**: The engine powering the server.
    *   **LangGraph & Google Gemini**: The AI brains that understand English and write database queries.
    *   **SQLite**: A simple, file-based database that stores the data.
    *   **Vanilla JavaScript & HTML**: Used for the frontend dashboard (no complex web frameworks).
*   **Frontend Architecture**: It is a single-page dashboard with two modes: a Chat Mode for asking questions, and a "Sentinel Mode" that proactively scans for business risks and shows warning cards with mini-charts.
*   **Backend Architecture**: The backend takes a user's English question, sends it to the AI to figure out what data is needed, pulls the data from the database securely, and then asks the AI to summarize the findings for the user.
*   **Database**: You currently have tables for `users`, `transactions`, and `login_events`. These are designed to track risks, fraud, and user activity.
*   **Authentication**: Currently, there is no login system built-in (it's open for demo purposes).
*   **Business Workflow**: Admin asks a question -> AI translates it to code -> Database fetches data -> AI generates a summary -> Dashboard displays charts.
*   **Strengths**: It is incredibly smart at understanding natural language, very fast, and easy to set up.
*   **Weaknesses**: The current database (SQLite) is great for demos but might struggle if thousands of people use a website at the exact same time. It also lacks an e-commerce structure (no products, carts, or orders).
*   **Scalability**: To handle a public clothing brand website, we will eventually need to upgrade the database from SQLite to a more robust one (like PostgreSQL), which the current code is already preparing for!

---

## Step 2 – API Analysis

**Does the project already expose APIs?**
Yes, it does! However, these APIs are designed for **business intelligence and analytics**, not for a clothing store.

**List of Existing Endpoints (Simplified):**
1.  `/api/v1/query`: This is where the frontend sends an English question and gets back data and charts.
2.  `/api/v1/sentinel/scan`: This runs an automatic AI scan across the data to find anomalies (like sudden failed logins).
3.  `/api/v1/dashboards`: Fetches saved dashboard layouts.
4.  `/api/v1/metrics`: Creates and manages alerts for specific data trends.
5.  `/health`: A simple ping to check if the server is alive.

**Can we use these for the website?**
No. These APIs cannot show a t-shirt, add it to a cart, or process a checkout.

**The Safest Way to Connect the New Website:**
We will **NOT** change your existing APIs. They will remain exactly as they are so your business dashboard keeps working perfectly.
Instead, we will add **new, separate API endpoints** (e.g., `/api/shop/products`, `/api/shop/checkout`) alongside the old ones. We will also add new database tables (`products`, `orders`) without touching the existing `users` or `transactions` tables.

*Bonus:* Because they share the same database, you will actually be able to use your existing AI chat system to ask questions like, "Which clothing product sold the most today?" without us doing any extra work!

---

## Step 3 – Website Planning

For a premium clothing brand with ~10 products, we want a fast, elegant, and simple website.

**Sitemap:**
*   `Home` - Big, bold imagery of the premium clothing.
*   `Shop` - A simple grid displaying the ~10 products.
*   `Product Page` - Details, sizes, high-quality images, and "Add to Cart" button.
*   `Cart` - Slide-out panel showing selected items.
*   `Checkout` - Simple form for shipping and payment.
*   `Order Tracking` - Check the status of a purchase.
*   `About Us` - The brand's story.
*   `Contact` - Simple support form.

**Customer Flow (User Journey):**
1.  **Discovery**: Customer lands on Home, sees a hero image, and clicks "Shop Collection."
2.  **Browsing**: Customer views the 10 products on one simple page.
3.  **Selection**: Customer clicks a hoodie, selects size "Medium", and clicks "Add to Cart".
4.  **Review**: A side-cart pops open. Customer clicks "Checkout".
5.  **Purchase**: Customer enters shipping info, pays, and sees an "Order Confirmed" screen with a tracking ID.

---

## Step 4 – Integration Plan

Here is exactly how the new website will talk to your system safely:

```text
[Customer's Browser (New Website)]
       |
       | (Requests product list)
       v
[Your Existing Server (FastAPI)]
       |
       | (Uses NEW /api/shop/products endpoint)
       v
[Your Database (SQLite/PostgreSQL)]
       |
       | (Reads from NEW 'products' table)
       v
(Data flows back to customer to show the clothes)
```

**Step-by-Step Explanation:**
1.  **Customer**: Browses the new website.
2.  **Website**: Sends requests to new specific "Shop" URLs we will create on your existing server.
3.  **Existing System**: Your server receives the request, ignores the AI/Data parts, and routes it to our new Shop logic.
4.  **Database**: We will add 3 new tables: `products`, `orders`, and `order_items`. Your existing `users` and `transactions` tables remain safe and untouched.

---

## Step 5 – Development Roadmap

Here is the plan for when you approve us to start coding.

**Phase 1: Database Expansion (Backend)**
*   **Objective**: Safely add e-commerce tables to your database.
*   **Tasks**: Create `products`, `orders`, and `order_items` tables. Add the 10 initial products.
*   **Expected Output**: The database can now store clothing items.
*   **Dependencies**: Access to the database.
*   **Risks**: Modifying the database might break existing AI if not careful. (Mitigation: We isolate the new tables).
*   **Checklist**: Tables created? Demo products added? Existing AI still working?

**Phase 2: API Creation (Backend)**
*   **Objective**: Build the bridge for the website to talk to the database.
*   **Tasks**: Create GET `/products`, POST `/checkout`, and GET `/orders/{id}` endpoints.
*   **Expected Output**: The website can now ask the server for products and place orders.
*   **Dependencies**: Phase 1 completed.
*   **Risks**: None. These are isolated endpoints.
*   **Checklist**: APIs tested? Can we fetch products? Can we place a fake order?

**Phase 3: Storefront Development (Frontend)**
*   **Objective**: Build the premium clothing website.
*   **Tasks**: Build Home, Shop, Product, Cart, and Checkout pages using standard web technologies.
*   **Expected Output**: A beautiful, working website.
*   **Dependencies**: Phase 2 completed.
*   **Risks**: Design might need tweaks to look "premium".
*   **Checklist**: Mobile responsive? Cart works? Checkout connects to backend?

**Phase 4: Final Testing & Go-Live**
*   **Objective**: Ensure everything works together perfectly.
*   **Tasks**: Run full customer journeys. Check that the existing admin dashboard still works.
*   **Expected Output**: A ready-to-launch system.

---

**Analysis complete.**

I am waiting for your approval. Please let me know if this plan looks good to you, or if you'd like to adjust anything before we begin Phase 1!
