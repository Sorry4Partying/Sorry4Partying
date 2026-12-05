### Hi, I'm Sorry4Partying 👋

I'm an **Air Network Planning, Volume Management & Optimization, and Logistics professional**
at one of the world's largest package delivery and logistics companies. I build **agentic AI on Grok**
for the problems I know best: forecasting volume, moving it through a network, and deciding where
capacity should go.

My approach is to let solvers do the math and let LLMs do the reasoning and the explaining. Every
number an agent quotes should come from a tool call.

#### 🔭 Building now

| Project | What it is | Live |
| --- | --- | --- |
| [**FlowCast**](https://github.com/Sorry4Partying/flowcast) | Agentic volume forecasting and flow optimization for a national air network on real US cargo airports. Three air products (Next-Day, 2-Day, 3-Day) from 0.75M to 3M pieces a day, per-product Holt-Winters forecasts with backtest error bands, and a multi-commodity LP with time commitments, hub sort limits and flex lift (OR-Tools GLOP or HiGHS, with duals). A Grok agent drives the tools, runs peak, flex and hub-weather what-ifs, and serves them over MCP; a 26-case eval suite checks tool use, grounding and LP invariants. | [dashboard](https://sorry4partying.github.io/flowcast/) |
| [**SkyForge**](https://github.com/Sorry4Partying/skyforge) | Air network planning across the continental US. A time-space fleet-assignment MILP over 258 sections and two super-hubs, with product-aware spill (2-Day Air bumps before Next-Day Air), cancellations and per-hub ramp limits, plus AOG, peak and ramp what-ifs, with Grok explaining every trade-off. | [dashboard](https://sorry4partying.github.io/skyforge/) |

Both run end-to-end offline on synthetic volumes over real public airport data, and switch to Grok
when `XAI_API_KEY` is set. Each has an animated neon dashboard over a map of the continental United
States on GitHub Pages, driven entirely by JSON from real solver runs: millions of packages flowing
on optimized arcs in FlowCast, aircraft flying the assigned fleet plan in SkyForge.

<p>
<a href="https://sorry4partying.github.io/flowcast/"><img src="https://raw.githubusercontent.com/Sorry4Partying/flowcast/main/docs/img/dashboard.png" width="49%" alt="FlowCast dashboard"></a>
<a href="https://sorry4partying.github.io/skyforge/"><img src="https://raw.githubusercontent.com/Sorry4Partying/skyforge/main/docs/img/dashboard.png" width="49%" alt="SkyForge dashboard"></a>
</p>

#### 🧰 Stack

`Python` · `Grok / xAI API` · `tool calling` · `MCP` · `RAG` · `OR-Tools (GLOP, SCIP)` · `HiGHS` ·
`statsmodels` · `pandas / NumPy` · `matplotlib` · `canvas / SVG` · `Playwright` · `pytest` · `mypy --strict` · `GitHub Actions`

#### 🧭 Interests

Network design · capacity planning · demand forecasting · LP/MILP modeling · LLM agents that call
real solvers · decision support planners can actually trust

#### 📫 Find me

[X / @Sorry4Partying6](https://x.com/Sorry4Partying6)
