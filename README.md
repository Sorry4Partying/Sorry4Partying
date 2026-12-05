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
| [**FlowCast**](https://github.com/Sorry4Partying/flowcast) | Agentic volume forecasting and flow optimization. A Grok agent drives per-lane Holt-Winters forecasts and a min-cost-flow LP (OR-Tools GLOP or HiGHS, with capacity duals), runs what-ifs, retrieves from a planning playbook, and serves the same tools over MCP. A 22-case eval suite checks tool use, arguments, grounding and LP invariants. | [dashboard](https://sorry4partying.github.io/flowcast/) |
| [**SkyForge**](https://github.com/Sorry4Partying/skyforge) | Air network planning. A time-space fleet-assignment MILP with spill, cancellations and hub-gate limits, plus AOG, peak and gate what-ifs, with Grok explaining every trade-off. | [dashboard](https://sorry4partying.github.io/skyforge/) |

Both run end-to-end offline on synthetic data and switch to Grok when `XAI_API_KEY` is set. Each has
an animated dashboard on GitHub Pages driven entirely by JSON from real solver runs: packages flowing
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
