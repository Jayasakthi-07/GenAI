# Research papers — Stock Management System (Stockroom)

67 open-access papers from arXiv, downloaded 2026-11-28, grouped by topic.
Papers marked ★ are the most directly relevant to this project. Each PDF's file name starts with its year.

**Licences:** every paper listed here is included as a PDF. The "In this repo" column gives each one's licence: Creative Commons papers may be shared freely; papers under arXiv's standard licence are also free to read and download from their arXiv link.

## Where each formula in the project comes from

| Used in Stockroom | Formula | Read |
|---|---|---|
| Demand Forecaster | Holt-Winters damped trend + weekly seasonality: ℓₜ = α(yₜ − sₜ₋ₘ) + (1−α)(ℓₜ₋₁ + φbₜ₋₁) … | *Forecasting: theory and practice* §2.3 (folder 2); Holt 1957, Winters 1960, Gardner 1985 (classics below) |
| Demand Forecaster | Croston / Syntetos–Boylan: rate = (1 − α/2)·ẑ/p̂; ADI and CV² classification | *Forecasting: theory and practice* (intermittent demand); *Intermittent Demand Forecasting with (Deep) Renewal Processes*; Croston 1972, Syntetos & Boylan 2001/2005 |
| Forecast accuracy | WAPE = Σ\|e\| / Σ actual; MAPE | *Mean-Based Error Measures for Intermittent Demand Forecasting*; Hyndman & Koehler 2006 |
| Forecast bands | ŷ ± z·σ·√h | *Forecasting: theory and practice* (prediction intervals); *DeepAR* (probabilistic forecasts) |
| Replenishment Planner | Safety stock SS = z·√(L·σd² + d̄²·σL²); reorder point ROP = d̄·L + SS | safety-stock papers in folder 3 (heteroscedastic errors, nonparametric, RL); Silver, Pyke & Thomas (book) |
| Replenishment Planner | EOQ = √(2DS/H); order-up-to d̄(L+R)+SS | *Deep Inventory Management* (base-stock policies); Harris 1913 (classic) |
| Anomaly Auditor | robust z = 0.6745·(x − median)/MAD > 3.5 | *Anomaly Detection in Univariate Time-series: A Survey*; Iglewicz & Hoaglin 1993 (classic) |
| Supplier Analyst | weighted multi-criteria score | supplier-selection papers in folder 3 (AHP, evidential fusion) |
| Agents | reason → call tool → observe → answer | ★ ReAct, Toolformer, Gorilla, *Tool Learning with LLMs: A Survey* (folder 1) |
| Grounding check | answers must cite the facts | hallucination surveys, RAG (folder 1) |

## Classic papers behind the maths (not free to download)

These are the original sources of the formulas. They are behind publisher paywalls, so they are not in the folders;
the college library or Google Scholar can usually provide them. Folder 2's *Forecasting: theory and practice*
explains all of the forecasting ones for free.

- Harris, F. W. (1913). How many parts to make at once. *Factory, The Magazine of Management*, 10(2), 135–136. — the EOQ formula.
- Holt, C. C. (1957/2004). Forecasting seasonals and trends by exponentially weighted moving averages. Reprinted in *International Journal of Forecasting*, 20(1), 5–10. — Holt's trend method.
- Winters, P. R. (1960). Forecasting sales by exponentially weighted moving averages. *Management Science*, 6(3), 324–342. — seasonal (Holt-Winters) method.
- Croston, J. D. (1972). Forecasting and stock control for intermittent demands. *Operational Research Quarterly*, 23(3), 289–303.
- Gardner, E. S. (1985). Exponential smoothing: the state of the art. *Journal of Forecasting*, 4(1), 1–28. — includes the damped trend.
- Syntetos, A. A., & Boylan, J. E. (2001). On the bias of intermittent demand estimates. *International Journal of Production Economics*, 71, 457–466. — the (1 − α/2) correction.
- Syntetos, A. A., & Boylan, J. E. (2005). The accuracy of intermittent demand estimates. *International Journal of Forecasting*, 21(2), 303–314.
- Syntetos, A. A., Boylan, J. E., & Croston, J. D. (2005). On the categorization of demand patterns. *Journal of the Operational Research Society*, 56(5), 495–503. — ADI / CV² classes (smooth, erratic, intermittent, lumpy).
- Hyndman, R. J., & Koehler, A. B. (2006). Another look at measures of forecast accuracy. *International Journal of Forecasting*, 22(4), 679–688.
- Iglewicz, B., & Hoaglin, D. C. (1993). *How to Detect and Handle Outliers*. ASQC Quality Press. — the 0.6745 modified z-score and the 3.5 threshold.
- Silver, E. A., Pyke, D. F., & Thomas, D. J. (2017). *Inventory and Production Management in Supply Chains* (4th ed.). CRC Press. — safety stock, reorder point, EOQ, order-up-to.
- Hyndman, R. J., & Athanasopoulos, G. (2021). *Forecasting: Principles and Practice* (3rd ed.). OTexts — free online at https://otexts.com/fpp3/

## AI agents, tool use and hallucination

Folder `1-ai-agents-and-llms/` — 21 papers

| | Year | Paper | Authors | Why it matters | In this repo |
|---|---|---|---|---|---|
| ★ | 2020 | [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) | Patrick Lewis, Ethan Perez, Aleksandra Piktus et al. | Retrieval-augmented generation: grounding answers in retrieved data | PDF (arXiv licence) |
| ★ | 2022 | [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903) | Jason Wei, Xuezhi Wang, Dale Schuurmans et al. | Step-by-step reasoning in prompts | PDF (CC BY 4.0) |
| ★ | 2022 | [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) | Shunyu Yao, Jeffrey Zhao, Dian Yu et al. | Reasoning + tool calls in one loop — the pattern every Stockroom agent follows | PDF (CC BY 4.0) |
| ★ | 2023 | [The Rise and Potential of Large Language Model Based Agents: A Survey](https://arxiv.org/abs/2309.07864) | Zhiheng Xi, Wenxiang Chen, Xin Guo et al. | Survey: LLM-based agents, single and multi-agent | PDF (arXiv licence) |
| ★ | 2023 | [Toolformer: Language Models Can Teach Themselves to Use Tools](https://arxiv.org/abs/2302.04761) | Timo Schick, Jane Dwivedi-Yu, Roberto Dessì et al. | How language models learn to call tools (APIs) | PDF (arXiv licence) |
| ★ | 2023 | [Gorilla: Large Language Model Connected with Massive APIs](https://arxiv.org/abs/2305.15334) | Shishir G. Patil, Tianjun Zhang, Xin Wang et al. | LLMs choosing and calling the right API with correct arguments | PDF (CC BY 4.0) |
| ★ | 2023 | [MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework](https://arxiv.org/abs/2308.00352) | Sirui Hong, Mingchen Zhuge, Jiaqi Chen et al. | Agents with fixed roles working together, like Stockroom’s agent team | PDF (CC BY 4.0) |
| ★ | 2023 | [A Survey on Large Language Model based Autonomous Agents](https://arxiv.org/abs/2308.11432) | Lei Wang, Chen Ma, Xueyang Feng et al. | Survey: how LLM agents are built (profile, memory, planning, action) | PDF (CC BY 4.0) |
| ★ | 2023 | [Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442) | Joon Sung Park, Joseph C. O'Brien, Carrie J. Cai et al. | Agents with memory, planning and reflection | PDF (arXiv licence) |
| ★ | 2023 | [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) | Noah Shinn, Federico Cassano, Edward Berman et al. | Agents that improve from feedback — compare Stockroom’s approval feedback in briefings | PDF (CC BY 4.0) |
| ★ | 2023 | [AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation](https://arxiv.org/abs/2308.08155) | Qingyun Wu, Gagan Bansal, Jieyu Zhang et al. | Multi-agent conversation framework (Microsoft) | PDF (CC BY 4.0) |
| ★ | 2023 | [A Survey on Hallucination in Large Language Models: Principles, Taxonomy, Challenges, and Open Questions](https://arxiv.org/abs/2311.05232) | Lei Huang, Weijiang Yu, Weitao Ma et al. | Why LLMs hallucinate — the reason Stockroom keeps numbers in code | PDF (arXiv licence) |
| ★ | 2025 | [Qwen3 Technical Report](https://arxiv.org/abs/2505.09388) | An Yang, Anfeng Li, Baosong Yang et al. | The Qwen 3 model family used by Stockroom’s agents through Ollama | PDF (arXiv licence) |
|  | 2024 | [Tool Learning with Large Language Models: A Survey](https://arxiv.org/abs/2405.17935) | Changle Qu, Sunhao Dai, Xiaochi Wei et al. |  | PDF (CC BY-NC-ND 4.0) |
|  | 2024 | [Large Language Model based Multi-Agents: A Survey of Progress and Challenges](https://arxiv.org/abs/2402.01680) | Taicheng Guo, Xiuying Chen, Yaqi Wang et al. |  | PDF (arXiv licence) |
|  | 2024 | [A Comprehensive Survey of Hallucination Mitigation Techniques in Large Language Models](https://arxiv.org/abs/2401.01313) | S. M Towhidul Islam Tonmoy, S M Mehedi Zaman, Vinija Jain et al. |  | PDF (CC BY 4.0) |
|  | 2024 | [A Survey on Large Language Model Hallucination via a Creativity Perspective](https://arxiv.org/abs/2402.06647) | Xuhui Jiang, Yuxing Tian, Fengrui Hua et al. |  | PDF (arXiv licence) |
|  | 2025 | [ToLeaP: Rethinking Development of Tool Learning with Large Language Models](https://arxiv.org/abs/2505.11833) | Haotian Chen, Zijun Song, Boye Niu et al. |  | PDF (CC BY 4.0) |
|  | 2025 | [Provable Benefits of In-Tool Learning for Large Language Models](https://arxiv.org/abs/2508.20755) | Sam Houliston, Ambroise Odonnat, Charles Arnal et al. |  | PDF (CC BY-NC-SA 4.0) |
|  | 2025 | [Large Language Models Hallucination: A Comprehensive Survey](https://arxiv.org/abs/2510.06265) | Aisha Alansari, Hamzah Luqman |  | PDF (arXiv licence) |
|  | 2025 | [Loki's Dance of Illusions: A Comprehensive Survey of Hallucination in Large Language Models](https://arxiv.org/abs/2507.02870) | Chaozhuo Li, Pengbo Wang, Chenxu Wang et al. |  | PDF (arXiv licence) |

## Demand forecasting (exponential smoothing, Croston, accuracy)

Folder `2-demand-forecasting/` — 18 papers

| | Year | Paper | Authors | Why it matters | In this repo |
|---|---|---|---|---|---|
| ★ | 2017 | [DeepAR: Probabilistic Forecasting with Autoregressive Recurrent Networks](https://arxiv.org/abs/1704.04110) | David Salinas, Valentin Flunkert, Jan Gasthaus | Amazon’s probabilistic deep-learning forecaster | PDF (arXiv licence) |
| ★ | 2019 | [N-BEATS: Neural basis expansion analysis for interpretable time series forecasting](https://arxiv.org/abs/1905.10437) | Boris N. Oreshkin, Dmitri Carpov, Nicolas Chapados et al. | Pure deep-learning forecaster that beat statistical benchmarks (M4) | PDF (arXiv licence) |
| ★ | 2019 | [Temporal Fusion Transformers for Interpretable Multi-horizon Time Series Forecasting](https://arxiv.org/abs/1912.09363) | Bryan Lim, Sercan O. Arik, Nicolas Loeff et al. | Interpretable multi-horizon forecasting (Google) | PDF (arXiv licence) |
| ★ | 2019 | [Intermittent Demand Forecasting with Deep Renewal Processes](https://arxiv.org/abs/1911.10416) | Ali Caner Turkmen, Yuyang Wang, Tim Januschowski | Intermittent demand as a renewal process — generalises Croston’s method | PDF (arXiv licence) |
| ★ | 2020 | [Forecasting: theory and practice](https://arxiv.org/abs/2012.03854) | Fotios Petropoulos, Daniele Apiletti, Vassilios Assimakopoulos et al. | Open encyclopaedic review: exponential smoothing, Croston, intermittent demand, accuracy measures (best maths source) | PDF (CC BY 4.0) |
|  | 2013 | [Forecasting Intermittent Demand by Hyperbolic-Exponential Smoothing](https://arxiv.org/abs/1307.6102) | S. D. Prestwich, S. A. Tarim, R. Rossi et al. |  | PDF (arXiv licence) |
|  | 2013 | [Mean-Based Error Measures for Intermittent Demand Forecasting](https://arxiv.org/abs/1310.5663) | S. D. Prestwich, R. Rossi, S. A. Tarim et al. |  | PDF (arXiv licence) |
|  | 2015 | [Variable and Fixed Interval Exponential Smoothing](https://arxiv.org/abs/1502.03465) | Javier R. Movellan |  | PDF (arXiv licence) |
|  | 2015 | [On Probability Estimation by Exponential Smoothing](https://arxiv.org/abs/1501.01202) | Christopher Mattern |  | PDF (arXiv licence) |
|  | 2017 | [Time Series Using Exponential Smoothing Cells](https://arxiv.org/abs/1706.02829) | Avner Abrami, Aleksandr Y. Aravkin, Younghun Kim |  | PDF (arXiv licence) |
|  | 2020 | [Intermittent Demand Forecasting with Renewal Processes](https://arxiv.org/abs/2010.01550) | Ali Caner Turkmen, Tim Januschowski, Yuyang Wang et al. |  | PDF (arXiv licence) |
|  | 2020 | [Orbit: Probabilistic Forecast with Exponential Smoothing](https://arxiv.org/abs/2004.08492) | Edwin Ng, Zhishi Wang, Huigang Chen et al. |  | PDF (arXiv licence) |
|  | 2020 | [Product age based demand forecast model for fashion retail](https://arxiv.org/abs/2007.05278) | Rajesh Kumar Vashishtha, Vibhati Burman, Rajan Kumar et al. |  | PDF (arXiv licence) |
|  | 2021 | [Elasticity Based Demand Forecasting and Price Optimization for Online Retail](https://arxiv.org/abs/2106.08274) | Chengcheng Liu, Mátyás A. Sustik |  | PDF (CC BY 4.0) |
|  | 2023 | [Combining Probabilistic Forecasts of Intermittent Demand](https://arxiv.org/abs/2304.03092) | Shengjie Wang, Yanfei Kang, Fotios Petropoulos |  | PDF (arXiv licence) |
|  | 2023 | [Retail Demand Forecasting: A Comparative Study for Multivariate Time Series](https://arxiv.org/abs/2308.11939) | Md Sabbirul Haque, Md Shahedul Amin, Jonayet Miah |  | PDF (arXiv licence) |
|  | 2025 | [On the retraining frequency of global models in retail demand forecasting](https://arxiv.org/abs/2505.00356) | Marco Zanotti |  | PDF (CC BY 4.0) |
|  | 2026 | [Accuracy-Preserving Stability Regularization for Large-Scale Retail Demand Forecasting](https://arxiv.org/abs/2607.13331) | Jize Li, Jiani He, Dishu Yang et al. |  | PDF (arXiv licence) |

## Inventory control, safety stock, supplier selection, anomaly detection

Folder `3-inventory-optimization/` — 20 papers

| | Year | Paper | Authors | Why it matters | In this repo |
|---|---|---|---|---|---|
| ★ | 2017 | [A Deep Q-Network for the Beer Game: A Deep Reinforcement Learning algorithm to Solve Inventory Optimization Problems](https://arxiv.org/abs/1708.05924) | Afshin Oroojlooyjadid, MohammadReza Nazari, Lawrence Snyder et al. | Deep Q-learning for the classic Beer Game supply chain | PDF (arXiv licence) |
| ★ | 2022 | [Deep Inventory Management](https://arxiv.org/abs/2210.03137) | Dhruv Madeka, Kari Torkkola, Carson Eisenach et al. | Amazon’s deep RL inventory policy, with the inventory maths it replaces | PDF (arXiv licence) |
|  | 2014 | [An effective AHP-based metaheuristic approach to solve supplier selection problem](https://arxiv.org/abs/1404.4067) | Tamal Ghosh, Tanmoy Chakraborty, Pranab K Dan |  | PDF (arXiv licence) |
|  | 2015 | [Inventory Control Involving Unknown Demand of Discrete Nonperishable Items - Analysis of a Newsvendor-based Policy](https://arxiv.org/abs/1510.06463) | Michael N. Katehakis, Jian Yang, Tingting Zhou |  | PDF (arXiv licence) |
|  | 2017 | [Property Safety Stock Policy for Correlated Commodities Based on Probability Inequality](https://arxiv.org/abs/1701.02245) | Takashi Shinzato |  | PDF (arXiv licence) |
|  | 2017 | [Evidential supplier selection based on interval data fusion](https://arxiv.org/abs/1703.01971) | Zichang He, Wen Jiang |  | PDF (CC BY 4.0) |
|  | 2019 | [Resilient Supplier Selection in Logistics 4.0 with Heterogeneous Information](https://arxiv.org/abs/1904.09837) | Md Mahmudul Hassan, Dizuo Jiang, A. M. M. Sharif Ullah et al. |  | PDF (arXiv licence) |
|  | 2020 | [Anomaly Detection in Univariate Time-series: A Survey on the State-of-the-Art](https://arxiv.org/abs/2004.00433) | Mohammad Braei, Sebastian Wagner |  | PDF (CC BY-SA 4.0) |
|  | 2021 | [Reinforcement Learning Provides a Flexible Approach for Realistic Supply Chain Safety Stock Optimisation](https://arxiv.org/abs/2107.00913) | Edward Elson Kosasih, Alexandra Brintrup |  | PDF (arXiv licence) |
|  | 2022 | [Deep Learning for Time Series Anomaly Detection: A Survey](https://arxiv.org/abs/2211.05244) | Zahra Zamanzadeh Darban, Geoffrey I. Webb, Shirui Pan et al. |  | PDF (arXiv licence) |
|  | 2023 | [Cooperative Multi-Agent Reinforcement Learning for Inventory Management](https://arxiv.org/abs/2304.08769) | Madhav Khirwar, Karthik S. Gurumoorthy, Ankit Ajit Jain et al. |  | PDF (CC BY-NC-SA 4.0) |
|  | 2023 | [MARLIM: Multi-Agent Reinforcement Learning for Inventory Management](https://arxiv.org/abs/2308.01649) | Rémi Leluc, Elie Kadoche, Antoine Bertoncello et al. |  | PDF (arXiv licence) |
|  | 2023 | [Interpretable Reinforcement Learning via Neural Additive Models for Inventory Management](https://arxiv.org/abs/2303.10382) | Julien Siems, Maximilian Schambach, Sebastian Schulze et al. |  | PDF (CC BY 4.0) |
|  | 2024 | [Shadowed AHP for multi-criteria supplier selection](https://arxiv.org/abs/2409.09082) | Mohamed Abdel Hameed El-Hawy |  | PDF (CC BY 4.0) |
|  | 2025 | [Nonparametric Safety Stock Dimensioning: A Data-Driven Approach for Supply Chains of Hardware OEMs](https://arxiv.org/abs/2511.04616) | Elvis Agbenyega, Cody Quick |  | PDF (CC BY-SA 4.0) |
|  | 2025 | [Structure-Informed Deep Reinforcement Learning for Inventory Management](https://arxiv.org/abs/2507.22040) | Alvaro Maggiar, Sohrab Andaz, Akhil Bagaria et al. |  | PDF (arXiv licence) |
|  | 2025 | [Modeling and Calibration of Supplier Selection Problem in Freight Agent-Based Simulations](https://arxiv.org/abs/2511.17875) | Abdelrahman Ismael, Taner Cokyasar |  | PDF (arXiv licence) |
|  | 2026 | [Safety stock calculation with heteroscedastic, autocorrelated and heavy-tailed forecast errors, an adaptive parametric method.e](https://arxiv.org/abs/2610.19829) | Luis Fernández-Palacios, Manuel Ceballos, Yolanda Muñoz-Ocaña |  | PDF (arXiv licence) |
|  | 2026 | [Beyond recency and magnitude: Learning-aware uncertainty estimation for safety stock under evolving forecast-error distributions](https://arxiv.org/abs/2607.19835) | Luis Fernández-Palacios, Manuel Ceballos, Yolanda Muñoz-Ocaña |  | PDF (CC BY 4.0) |
|  | 2026 | [DeepStock: Reinforcement Learning with Policy Regularizations for Inventory Management](https://arxiv.org/abs/2603.19621) | Yaqi Xie, Xinru Hao, Jiaxi Liu et al. |  | PDF (arXiv licence) |

## LLMs and agents for supply chain and inventory

Folder `4-llms-for-supply-chain/` — 8 papers

| | Year | Paper | Authors | Why it matters | In this repo |
|---|---|---|---|---|---|
| ★ | 2023 | [Large Language Models for Supply Chain Optimization](https://arxiv.org/abs/2307.03875) | Beibin Li, Konstantina Mellou, Bo Zhang et al. | LLMs explaining and answering what-if questions on supply-chain optimisation (Microsoft) | PDF (CC BY 4.0) |
| ★ | 2024 | [InvAgent: A Large Language Model based Multi-Agent System for Inventory Management in Supply Chains](https://arxiv.org/abs/2407.11384) | Yinzhu Quan, Zefang Liu | Closest work to this project: LLM agents managing inventory in a supply chain | PDF (arXiv licence) |
|  | 2023 | [Supply chain emission estimation using large language models](https://arxiv.org/abs/2308.01741) | Ayush Jain, Manikandan Padmanaban, Jagabondhu Hazra et al. |  | PDF (CC BY 4.0) |
|  | 2024 | [Agentic LLMs in the Supply Chain: Towards Autonomous Multi-Agent Consensus-Seeking](https://arxiv.org/abs/2411.10184) | Valeria Jannelli, Stefan Schoepf, Matthias Bickel et al. |  | PDF (CC BY 4.0) |
|  | 2025 | [Large Language Models for Supply Chain Decisions](https://arxiv.org/abs/2507.21502) | David Simchi-Levi, Konstantina Mellou, Ishai Menache et al. |  | PDF (arXiv licence) |
|  | 2026 | [SabreAgent: Language Models at Design Time for Lost-Sales Inventory Control](https://arxiv.org/abs/2609.19760) | Yang Liu, Yulin Huang, Xue Yu et al. |  | PDF (CC BY 4.0) |
|  | 2026 | [Large Language Model for Operations Research Formulation Selection in Multi-Warehouse Inventory Allocation](https://arxiv.org/abs/2607.25956) | Jintao Xu, Yingzheng Ma, Jiong Dong et al. |  | PDF (arXiv licence) |
|  | 2026 | [Automated Design of Inventory Policy with Large Language Models: An Exploratory Study](https://arxiv.org/abs/2609.08071) | Fenghua Yang, Preet Baxi, Yi Zhang et al. |  | PDF (arXiv licence) |

All papers are from arXiv (https://arxiv.org), free to read and share for study under their authors’ licences.
