# AI-Based Travel Planner

## Overview
This project implements an AI-Based Travel Planner that generates personalised travel plans based on user preferences such as destination, interests, food preference, trip duration, and budget.

The system uses tourist-place information retrieved from the Wikidata knowledge base and combines it with food recommendations, itinerary generation, and cost assessment.

## Objectives
- Retrieve tourist-place information from an existing knowledge base.
- Recommend places based on user interests.
- Suggest food based on user preferences.
- Generate personalised day-wise travel itineraries.
- Calculate estimated travel expenses.
- Optimise the itinerary according to the available budget.

## Technologies Used
- Python
- Google Colab
- Pandas
- Requests
- Wikidata SPARQL Query Service

## Main Features
1. **Knowledge Base Integration:** Retrieves tourist-place records from Wikidata.
2. **Tourist Recommendations:** Filters places according to destination and interests.
3. **Food Recommendations:** Suggests food based on dietary preferences.
4. **Personalised Itinerary:** Creates a day-wise travel plan.
5. **Cost Assessment:** Calculates estimated place and food expenses.
6. **Budget Optimisation:** Generates a shorter itinerary when the requested plan exceeds the available budget.

## Knowledge Base
The project retrieves 10 tourist-place records related to Hyderabad from Wikidata, including Irrum Manzil, Falaknuma Palace, Nehru Zoological Park, and Moazzam Jahi Market.

Food information and estimated costs are maintained separately as sample datasets.

## Testing
The system was tested with different user preferences and budget conditions.

| Test Case | Budget | Estimated Cost | Result |
|---|---:|---:|---|
| Budget Sufficient | Rs. 500 | Rs. 350 | Within Budget |
| Budget Exceeded | Rs. 100 | Rs. 530 | Exceeds Budget |
| Budget Optimisation | Rs. 300 | Rs. 230 | Shorter Itinerary |

## Files
- `Assignment_6_AI_Travel_Planner.ipynb` – Complete implementation.
- `AI_Travel_Planner_Documentation.docx` – Project documentation.

## Note
Tourist-place records are retrieved from Wikidata. Food data and estimated costs are manually prepared for demonstration and are not live prices.

## References
- [Wikidata](https://www.wikidata.org/)
- [Wikidata Query Service](https://query.wikidata.org/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Requests Documentation](https://requests.readthedocs.io/)
