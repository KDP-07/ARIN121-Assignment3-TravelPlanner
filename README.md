# ARIN 121 Travel Planner (Assignment 3)

An AI-based travel planning assistant developed in Google AI Studio Playground. Built by extending the Assignment 2 itinerary planner with a conversational activity menu and a multi-turn destination comparison workflow.

## What This Travel Planner Can Do
- **Activity Selection Menu:** Presents a two-option menu when a traveller makes a general request, accepts option numbers, activity names, or natural-language requests, and supports switching activities mid-conversation while carrying forward established trip details (destination, duration, budget, dates, and interests).
- **1. Plan a Day-by-Day Itinerary (Existing Activity):** Generates morning, afternoon, and evening schedules with geographic neighbourhood clustering and transit notes, activity cost estimates and daily totals (with free/low-cost prioritization and daily money-saving tips for student/budget trips), automatic indoor backup options for outdoor days, and a 4-column Trip Summary Table. Clarifies ambiguous destination names and defaults to a moderate budget when unspecified.
- **2. Help Choose Between Destinations (New Multi-Turn Activity):** Guides travellers through comparing two or more candidate destinations based on their priorities, asks a focused follow-up question about remaining concerns or tradeoffs, refines the recommendation using the traveller's reply, and concludes with a summary or transitions directly into itinerary planning.
- **Application Boundaries:** Stays strictly within travel planning and politely redirects off-topic requests.

## How to Use It
1. Copy the contents of `system-prompt.md` into the **System Instructions** field in Google AI Studio Playground.
2. Start a conversation with a general request (e.g., *"Help me plan a trip"*) to view the menu, or directly request either activity in your own words.
3. Choose an option by typing its number (`1` or `2`), its name, or a natural-language request.
4. At any point, ask to switch activities in your own words (e.g., *"I picked Lisbon—build me a day-by-day itinerary instead"*) and the assistant will carry your details forward.

## Repository Files
- `system-prompt.md`: Complete modular system instructions (earlier Assignment 2 baseline is preserved in commit history).
- `README.md`: Overview of features, usage instructions, and known limitations.

## Known Limitations
- Relies on general model knowledge rather than live flight, hotel, weather, or transit pricing APIs.
- Cost estimates are approximate and may vary by season.
