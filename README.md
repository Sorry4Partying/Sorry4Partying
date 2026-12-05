### Hi, I'm Sorry4Partying 👋

I'm an **Air Network Planning, Volume Management & Optimization, and Logistics professional**
at one of the world's largest package delivery and logistics companies. I build **agentic AI on Grok**
for the problems I know best: forecasting volume, moving it through a network, and deciding where
capacity should go.

My approach is to let solvers do the math and let LLMs do the reasoning and the explaining. Every
number an agent quotes should come from a tool call.

#### 🔭 Building now

| Project | What it is |
| --- | --- |
| [**FlowCast**](https://github.com/Sorry4Partying/flowcast) | Agentic volume forecasting and flow optimization. A Grok agent drives Holt-Winters forecasts and an OR-Tools min-cost-flow LP (with capacity duals), runs what-ifs, retrieves from a planning playbook, and serves the same tools over MCP. |
| [**SkyForge**](https://github.com/Sorry4Partying/skyforge) | Air network planning. A time-space fleet-assignment MILP with spill, cancellations and hub-gate limits, plus AOG, peak and gate what-ifs, with Grok explaining every trade-off. |

Both run end-to-end offline on synthetic data and switch to Grok when `XAI_API_KEY` is set.

#### 🧰 Stack

`Python` · `Grok / xAI API` · `tool calling` · `MCP` · `RAG` · `OR-Tools (GLOP, SCIP)` ·
`statsmodels` · `pandas / NumPy` · `pytest` · `GitHub Actions`

#### 🧭 Interests

Network design · capacity planning · demand forecasting · LP/MILP modeling · LLM agents that call
real solvers · decision support planners can actually trust

#### 📫 Find me

[X / @Sorry4Partying6](https://x.com/Sorry4Partying6)
