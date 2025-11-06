# Tutorial Script: Factor Hedger with Axioma Optimizer

## Recording Metadata
- **Notebook**: `02_Factor_Hedger_(Axioma_Optimizer).ipynb`
- **Estimated Duration**: 15-20 minutes
- **Target Audience**: Marquee users with Axioma Portfolio Optimizer license
- **Prerequisites**: GS Quant installed, valid credentials

---

## Introduction (1-2 minutes)

**[OPEN WITH ENTHUSIASM]**

"Welcome to this tutorial on the Portfolio Optimizer in GS Quant! Today, I'll show you how to use the powerful combination of the Axioma Portfolio Optimizer and Marquee's risk analytics infrastructure to minimize your portfolio's factor risk—all within the same ecosystem.

**[PAUSE FOR EMPHASIS]**

This tutorial is perfect for portfolio managers and quantitative analysts who want to hedge factor exposures in their portfolios. By the end of this video, you'll know how to:
- Define and analyze an initial portfolio
- Set up optimization constraints for factors, sectors, and assets
- Run an optimization using the Axioma engine
- Analyze and compare the results

**[IMPORTANT NOTE]**

Before we begin, please note that to use the optimizer, you must have a license to the Axioma Portfolio Optimizer. If you're interested in getting a license or bringing an existing one to Marquee, please reach out to the Marquee sales team—the contact information is in the notebook.

Let's get started!"

---

## Step 1: Authentication and Session Setup (1-2 minutes)

**[SCROLL TO CELL 1]**

"First things first—we need to authenticate and initialize our session with the Marquee platform.

**[POINT TO IMPORTS]**

Notice we're importing several modules from GS Quant:
- The **optimizer** module contains all the classes we need for setting up our optimization
- We'll use **PositionSet** to define our portfolio holdings
- The **FactorRiskModel** will help us work with Axioma risk models
- And **FactorAnalytics** will give us powerful visualization tools

**[POINT TO CREDENTIALS SECTION]**

For authentication, you'll need to enter your client ID and secret here. I've already done that off-camera, so let's run this cell.

**[RUN CELL 1]**

Great! You should see 'GS Session initialized' confirming we're connected to the production environment."

---

## Step 2: Define Initial Position Set (2 minutes)

**[SCROLL TO CELL 2 MARKDOWN]**

"Now we'll define our initial portfolio—the positions we want to optimize. GS Quant makes this really easy with the PositionSet class.

**[RUN CELL 3]**

In this example, I'm creating a simple two-asset portfolio:
- 40% weight in Apple (AAPL)
- 60% weight in Goldman Sachs (GS)
- With a reference notional of 10 million dollars
- As of April 23rd, 2024

**[EMPHASIZE THIS POINT]**

Notice we're using Bloomberg IDs here, but GS Quant supports many identifier types—SEDOLs, RICs, you name it. The system automatically resolves these identifiers historically as of your optimization date.

**[POINT TO RESOLVE METHOD]**

The `.resolve()` method ensures all our identifiers are properly mapped to actual securities."

---

## Step 2.1: Analyze Initial Portfolio Risk (2-3 minutes)

**[SCROLL TO MARKDOWN]**

"Before we optimize anything, we need to understand what we're working with. Let's analyze the risk exposures of our initial portfolio using Marquee's Pre-Trade analytics.

**[RUN CELL 5]**

Here I'm setting up our factor analysis with:
- The **AXIOMA_AXUS4S** risk model—this is the Axioma US Short-Term model
- **USD** as our currency
- A **10% participation rate** for liquidity analysis

**[WAIT FOR RESULTS]**

Perfect! Look at this exposure summary table. This gives us a comprehensive view of our portfolio's risk profile, including total risk, factor risk, and specific risk.

**[SCROLL THROUGH THE TABLE]**

Pay attention to these key metrics—they'll help us understand the impact of our hedging later."

---

## Step 2.2: Visualize Style Factor Exposures (1-2 minutes)

**[SCROLL TO SECTION]**

"Numbers are great, but visualizations really help us understand what's going on. Let's look at the top style factor exposures.

**[RUN CELL 7]**

**[POINT TO THE CHART]**

This bar chart shows our top 5 style factor exposures. You might see factors like:
- **Market Sensitivity** (beta)
- **Volatility**
- **Momentum**
- **Size**
- **Value**

These are the systematic risk factors driving our portfolio's returns. Our goal with hedging is to reduce these exposures to target levels."

---

## Step 2.3: Historical Performance (1 minute)

**[RUN CELL 9]**

"We can also view dynamic performance metrics over time. This interactive chart lets you toggle between cumulative PnL and normalized performance.

**[INTERACT WITH DROPDOWN IF VISIBLE]**

This historical context helps us understand how the portfolio has behaved and what risk we might want to hedge going forward."

---

## Step 3: Define Optimizer Universe (2 minutes)

**[SCROLL TO STEP 3]**

"Now we're getting into the optimization setup. The optimizer universe defines which assets can be used when constructing our hedge.

**[SCROLL THROUGH THE TABLE]**

Look at all these parameters we can control:
- Which assets to include
- Whether to explode ETFs and indices into their constituents
- Excluding hard-to-borrow or restricted assets
- Market cap filters

**[RUN CELL 11]**

For this example, I'm using **SPY**—the S&P 500 ETF—as our universe. But here's the magic:

**[POINT TO PARAMETERS]**

- **explode_composites=True** means we'll break SPY into its ~500 underlying stocks
- **exclude_initial_position_set_assets=True** ensures we won't use Apple or Goldman Sachs themselves in the hedge
- We're also excluding restricted assets and hard-to-borrow stocks
- And we're filtering out assets with merger corporate actions

This gives us a clean, tradable universe for our optimization."

---

## Step 4: Risk Model and Factor Constraints (2-3 minutes)

**[SCROLL TO STEP 4]**

"Here's where we get specific about our hedging objectives. We need to tell the optimizer which factor exposures we want to constrain.

**[RUN CELL 14 - SHOW FACTOR NAMES]**

First, let me show you how to discover which factors are available in your risk model. When we run this cell, we get all 87 factors from the AXIOMA_AXUS4S model.

**[SCROLL THROUGH THE LIST]**

You can see style factors like Volatility, Market Sensitivity, Momentum, plus all the industry and sector factors.

**[SCROLL TO CELL 16]**

For our optimization, I'm going to constrain two style factors:
- **Volatility** exposure to a maximum of $10,000
- **Market Sensitivity** exposure to a maximum of $5,000

**[RUN CELL 16]**

This means our hedged portfolio will have reduced exposure to these risk factors. You can add as many factor constraints as you need for your specific use case."

---

## Step 5: Additional Constraints (2 minutes)

**[SCROLL TO STEP 5]**

"Beyond factor constraints, we can also set limits on individual assets, sectors, industries, and countries.

**[RUN CELL 18]**

In this example, I'm setting:

**[POINT TO EACH CONSTRAINT]**

1. **Asset constraint**: Microsoft can be 0-50% of the hedge
2. **Sector constraints**: Energy and Health Care sectors each limited to 0-80%
3. **Industry constraint**: Energy Equipment & Services limited to 0-50%
4. **Country constraint**: United States exposure from 0-100%

These constraints give you fine-grained control over the composition of your hedge. You can prevent over-concentration in specific names or sectors while still achieving your factor hedging goals."

---

## Step 6: Optimization Settings (2 minutes)

**[SCROLL TO STEP 6]**

"Now we configure the overall optimization settings. The OptimizerSettings class gives us control over the structure of our hedge.

**[SCROLL THROUGH PARAMETER TABLE]**

There are many parameters available, but let me highlight the key ones we're using.

**[RUN CELL 21]**

**[POINT TO EACH SETTING]**

- **allow_long_short=False**: This creates a long-only hedge (one-sided)
- **min_names=0, max_names=100**: We want between 0 and 100 stocks in our hedge
- **min_weight_per_constituent=1%, max_weight_per_constituent=99%**: Individual position sizing limits
- **max_adv=15%**: We won't take more than 15% of any stock's average daily volume

**[POINT TO CONSTRAINT_PRIORITIES]**

This is really important: **constraint priorities** tell the optimizer which constraints are flexible if it can't find a feasible solution. Here:
- **Style factor exposures** have priority ZERO—these are hard constraints
- **Sector, industry, and country** constraints have priority ONE—these can be relaxed if needed

This hierarchical approach helps ensure we get a solution even with tight constraints."

---

## Step 7: Create and Run the Strategy (3-4 minutes)

**[SCROLL TO STEP 7]**

"This is the moment we've been building toward. Let's put all the pieces together and run the optimization!

**[RUN CELL 23]**

First, I'm bundling all our constraints into an **OptimizerConstraints** object.

Then I'm defining the objective. Notice this parameter:

**[POINT TO RISK TERM]**

- **specific_weight=0, factor_weight=1**: We're optimizing purely on factor risk, ignoring specific (idiosyncratic) risk

Now I create the **OptimizerStrategy** with:
- Our initial portfolio
- All our constraints
- The settings we configured
- Our SPY universe
- The Axioma risk model
- And the objective to **MINIMIZE_FACTOR_RISK**

**[RUN CELL 24]**

**[WHILE PROCESSING]**

The optimizer is now running on Marquee's servers, analyzing hundreds of potential hedge portfolios to find the optimal solution that minimizes our factor exposures while respecting all our constraints.

**[WHEN COMPLETE]**

Excellent! Let's look at the results.

**[POINT TO HEDGE DATAFRAME]**

Here's our hedge portfolio. You can see:
- The number of positions in the hedge
- Each asset identifier
- The quantities to trade
- The weights in the hedge

This is your actionable hedge—you can trade these positions to reduce your portfolio's factor risk."

---

## Step 7.1: Analyze Hedged Performance (1 minute)

**[RUN CELL 26]**

"Let's see how the hedged portfolio would have performed. This chart shows the cumulative PnL of the portfolio including our hedge.

**[POINT TO CHART]**

You can see the performance trajectory over time. This helps validate that our hedge is working as expected without introducing unwanted side effects."

---

## Step 7.2: Visualize Hedged Factor Exposures (1-2 minutes)

**[RUN CELL 28]**

"Now let's look at the style factor exposures after applying the hedge.

**[POINT TO CHART]**

Compare this to our initial portfolio chart. You should see significant reductions in the factors we constrained—particularly Volatility and Market Sensitivity.

This visual confirmation shows that our optimization successfully reduced the targeted factor exposures."

---

## Step 7.3: Compare Initial vs Hedged (2 minutes)

**[RUN CELL 30]**

"Here's a comprehensive performance summary comparing our initial and hedged portfolios.

**[SCROLL THROUGH THE COMBINED TABLE]**

This table shows key risk metrics side by side. Look for:
- **Reduced factor risk** in the hedged portfolio
- **Changes in tracking error**
- **Any trade-offs in specific risk**

**[RUN CELL 32]**

And here's my favorite visualization—the side-by-side factor comparison chart!

**[POINT TO CHART]**

- **Blue bars** represent the initial portfolio
- **Green bars** show the hedged target portfolio
- The vertical line at zero helps you spot positive versus negative exposures

You can clearly see how each style factor exposure has changed. The factors we constrained should show dramatic reductions, while others may have shifted as well.

This heatmap gives you a complete picture of your risk transformation in one glance!"

---

## Step 8: Next Steps (1 minute)

**[SCROLL TO STEP 8]**

"Now that you have your optimized hedge, what's next?

You can upload your results to a Marquee basket or portfolio for ongoing monitoring and rebalancing. The notebook includes links to tutorials on:
- Creating a basket
- Creating a portfolio

Both of these will help you operationalize your hedge in production."

---

## Conclusion (1 minute)

**[CLOSE NOTEBOOK OR RETURN TO TOP]**

"And that's it! Let me recap what we covered today:

1. We **defined an initial portfolio** and analyzed its risk exposures
2. We **configured an optimization universe** using SPY constituents
3. We **set factor constraints** to reduce Volatility and Market Sensitivity
4. We **added sector, asset, and country constraints** for fine-grained control
5. We **configured optimization settings** with constraint priorities
6. We **ran the Axioma optimizer** and generated a hedge portfolio
7. We **analyzed the results** with comprehensive visualizations

The Factor Hedger brings institutional-grade portfolio optimization to your fingertips, all within the GS Quant and Marquee ecosystem.

**[FINAL NOTE]**

If you have questions or want to learn more about bringing your Axioma license to Marquee, please reach out to the Portfolio Analytics team or the Marquee sales team.

Thanks for watching, and happy optimizing!"

---

## Tips for Recording

### Before You Start:
- **Test run the entire notebook** to ensure all cells execute without errors
- **Prepare your credentials** in advance
- **Check that all visualizations render properly**
- **Have a glass of water nearby**

### During Recording:
- **Pace yourself**: Don't rush through explanations
- **Pause between sections**: Give viewers time to absorb information
- **Point to key areas**: Use your cursor to highlight important code or results
- **Show enthusiasm**: Your energy makes the content engaging
- **Explain the "why"**: Don't just say what you're doing, explain why it matters

### Common Pitfalls to Avoid:
- Don't skip over error messages if they occur—explain them
- Don't assume viewers know terminology—define terms like "factor risk" or "ADV"
- Don't go too fast through visualizations—let people see the charts
- Don't forget to emphasize the business value, not just the technical steps

### If Something Goes Wrong:
- **API timeouts**: "Let's wait a moment for the server to respond..."
- **Unexpected errors**: "This is a good teaching moment—let's troubleshoot together..."
- **Missing data**: Have backup examples ready

### Technical Setup:
- **Screen resolution**: Use 1920x1080 or higher
- **Font size**: Increase Jupyter font size for readability
- **Zoom level**: 150-200% browser zoom for code visibility
- **Hide distractions**: Close unnecessary browser tabs/windows

### Post-Production Notes:
- Add **chapter markers** at each major step
- Include **on-screen annotations** for key concepts
- Consider adding **b-roll** of charts/visualizations as standalone clips
- Add **captions** for accessibility

---

## Estimated Timing Breakdown

| Section | Time |
|---------|------|
| Introduction | 1-2 min |
| Steps 1-2 (Setup & Initial Portfolio) | 3-4 min |
| Steps 2.1-2.3 (Initial Analysis) | 4-5 min |
| Steps 3-4 (Universe & Constraints) | 4-5 min |
| Steps 5-6 (Additional Settings) | 4 min |
| Step 7 (Run & Analyze) | 6-8 min |
| Step 8 & Conclusion | 2 min |
| **Total** | **15-20 min** |

Good luck with your recording! 🎬
