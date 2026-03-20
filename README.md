Overview:

SmartShield AI is an artificial intelligence-based parametric insurance system that aims to safeguard delivery workers from income loss as a result of external factors such as heavy rain, extreme heat, and pollution.

Instead of using traditional insurance, SmartShield AI is based on an automatic system that detects real-world conditions and makes instant payouts if workers cannot work.


Persona (Target User):
Platform-Based Delivery Workers

Persona Details:
Works daily/weekly for income
Highly dependent on weather and location
Does not have a financial safety net for any disruption in work


Our Idea:
We developed a hyper-local AI-based insurance system that can:

Predict risks based on worker locations
Determine dynamic premiums on a weekly basis
Keep track of real-time disruptions
Automatically process claims
Offer instant compensation without any human intervention
This is aimed at providing a zero-stress insurance experience for gig workers.

Workflow: 

User signs up
Delivery partner signs up and selects working location
System checks risk (AI)
Reviews the history of the weather
Reviews whether the location is risky (flooding, heat waves, etc.)
Determining the price for a week
If risk level is low → low premium 
If risk level is high → high premium 
System monitors
Reviews rain 
Reviews temperature 
Reviews pollution 
If a problem occurs


For example, in case of heavy rain, the system automatically detects it through real-time data on the weather. After reaching a certain limit, the claim is generated immediately without requiring the user to make an application for it. The system then processes the compensation and sends it directly to the user, thus making it easier for them to access their claim without much hassle.

AI Usage:

1.Risk Prediction
AI uses weather and location data to assess the risk level of the area

2.Premium Calculation
AI calculates the weekly premium based on the risk level
(Low risk area → low price, High risk area → High price)

3.Auto Claim Trigger
AI uses weather data to trigger a claim when the weather is bad

4.Fraud Detection
AI detects fake claims


Parametric Triggers:

The system automatically activates claims for:

If rainfall crosses a certain threshold 

If temperature crosses extreme limits 

If pollution becomes unsafe 

No claim process required for users.


Weekly Pricing Model:

The model is designed for the gig workers’ pay cycle:

If Low Risk Zone: ₹20/week 

If Medium Risk Zone: ₹30/week 

If High Risk Zone: ₹50/week


Tech Stack :

1.Frontend

Used for building the screen of the app (UI)
React / HTML / CSS

2.Backend

Used for logic and data
Node.js / Python

3.Database

Used for storing user and policy data
MongoDB

4.APIs

5.Used for getting real-time data
Weather API (rain, temperature, pollution)

6.Payments (Simulated)

Used for showing payouts
Razorpay / Stripe (test mode)