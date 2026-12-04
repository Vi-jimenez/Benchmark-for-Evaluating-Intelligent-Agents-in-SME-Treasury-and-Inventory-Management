# Benchmark for Evaluating Intelligent Agents in SME Treasury and Inventory Management

This Bachelor's thesis (*Trabajo Fin de Grado*) tests how well large language models can run a small business. Each agent manages the cash and stock of a simulated company for 180 days, and its result is compared with other models and with a rule-based baseline.

The decisions are linked: buying stock uses cash, customers pay late or not at all, and running out of either can cost sales or bankrupt the company.

## The simulated company

The company sells a single product, bought from a single supplier. It starts with €5,000 in cash and 10 units in stock.

| Area | Rules |
|---|---|
| Product | Sold at €800, bought at €400, plus €50 variable cost per unit sold |
| Demand | 45% chance of a sale each day, for 1 to 4 units |
| Customer payments | Due in 1 to 30 days, with a risk of delay or default |
| Supplier orders | €20 per order, paid upfront, delivered in 2 to 4 days |
| Storage | €0.33 per unit per day |
| Fixed costs | €10,000 in rent and payroll every 30 days |
| Credit line | Up to €15,000 at 6.5% annual interest |
| Overdraft | Up to €3,000 at 29% annual interest, plus fees |
| Marketing | One offer on day 80: €1,500 to raise the daily chance of a sale to 55% for 40 days |

The company goes bankrupt if the overdraft exceeds €3,000 or if rent or payroll is more than 5 days late.

## How it is built

The simulator is written in Python. Each simulated day has three steps:

1. **Events:** demand is generated, sales are made and unexpected expenses may appear.
2. **Decision:** the agent can order stock, pay bills, draw or repay credit, and buy the marketing campaign.
3. **Close of day:** deliveries, storage costs, customer payments and interest are processed, and the bankruptcy conditions are checked.

Each LLM receives the rules in a system prompt, a short daily summary of the company and its most recent turns. It replies with its decisions in JSON, which the program carries out through a fixed set of tools. Agents never change the company's state directly.

The **baseline** uses no AI. It orders 12 units whenever stock on hand and on order falls to 5 or fewer, values derived from the economic order quantity and a 95% fill rate. It also keeps a cash reserve and prioritises critical payments.

| File | Purpose |
|---|---|
| `config.py` | Simulation parameters and API keys |
| `state.py` | Company state |
| `environment.py` | Demand, customer payments, deliveries and expenses |
| `simulator.py` | Daily simulation logic |
| `tools.py` | Actions available to the agents |
| `runner.py` | Runs a simulation and calculates the score |
| `system.txt` | System prompt given to the LLMs |
| `agente_*.py` | Agent for each LLM provider |
| `heuristico_v4.py` | Rule-based baseline |
| `run_*_full.py` | Runs a full simulation with each provider |

The code comments and the system prompt are in Spanish.

## How results are evaluated

The main metric is the company's net financial position, in euros, when the simulation ends:

```text
Score = cash
      + customer payments still to be collected
      - credit line debt
      - accrued credit and overdraft interest
      - unpaid bills, including late-payment charges
```

Leftover stock is not counted. Each LLM was run four times with the same starting conditions and random seed. The baseline always makes the same decisions, so it was run once.

The thesis then compares:

- **Performance and consistency:** mean, standard deviation and 95% confidence intervals.
- **Management decisions:** Spearman correlations for treasury and inventory, and a Wilcoxon test for marketing.
- **Cost-effectiveness:** score relative to API cost.

## Results

| Agent | Mean score (€) | Standard deviation (€) | Bankruptcies | Mean API cost (€) |
|---|---:|---:|---:|---:|
| **Rule-based baseline** | **17,974.67** | – | 0 of 1 | – |
| GPT-5.4 | 16,142.24 | 8,567.63 | 0 of 4 | 1.28 |
| Grok 4.20 Reasoning | 14,978.41 | 16,482.32 | 1 of 4 | 2.56 |
| Claude Sonnet 4.6 | 12,210.88 | 4,298.15 | 0 of 4 | 4.50 |
| Gemini 2.5 Pro | 8,615.58 | 13,653.57 | 0 of 4 | 2.67 |
| GPT-4o | 6,597.28 | 7,134.48 | 0 of 4 | 1.12 |
| GPT-5.4 mini | -40,625.57 | 451.00 | 4 of 4 | 0.24 |

- **No LLM beat the baseline on average**, although some individual runs did. The best was a Grok run that reached €34,694.36.
- **GPT-5.4 was the best LLM**, with both the highest mean score and the best score per euro spent.
- **Buying more stock went with better results.** Total units ordered had the strongest correlation with the score (ρ = 0.964, p = 0.003).
- **A higher API cost did not mean a better score.**

These results are a first comparison, not a definitive ranking. API costs limited the study to four runs per LLM and one random seed, and the results varied widely between runs.

## Running the benchmark

Install the API clients:

```bash
pip install openai anthropic google-generativeai
```

The baseline needs no API key:

```bash
python -c "from runner import ejecutar_episodio; from heuristico_v4 import agent_heuristico_v4; print(ejecutar_episodio(agent_heuristico_v4)['score'])"
```

To run an LLM, add your API key to `config.py` and run its script. Do not commit your key.

```bash
python run_chatgpt_full.py
python run_claude_full.py
python run_gemini_full.py
python run_grok_full.py
```

To try another model from the same provider, change the model name in the corresponding `agente_*.py` file.
