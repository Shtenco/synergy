# SYNERGY POST-AI portfolio audit — 2026-12-02

> Status: initial 115-repository inventory and triage. This is not a completed line-by-line source audit.

## Inventory reconciliation

- Live GitHub owner inventory: **115 repositories**.
- Prior canonical registry: **92 repositories**.
- Newly added to canonical registry: **23 repositories**.
- Inventory source: GitHub repository search `user:Shtenco`, pages 1–2, deduplicated by repository name.
- The prior branch inventory (1,294 refs) belongs to the 92-repository snapshot and is stale for the 115-repository inventory. Do not use it as current.

## Initial decision counts (provisional)

| Decision | Count | Meaning |
|---|---:|---|
| KEEP | 40 | Preserve distinct/canonical capability; not production certification |
| MERGE-CANDIDATE | 55 | Inspect overlap and contract boundaries; no merge authorized |
| RESEARCH-ONLY | 17 | Retain as research until independent replication or product demand |
| ARCHIVE-CANDIDATE | 3 | Review dependencies and unique assets before any archival action |

**All decisions are provisional.** For 92 carry-forward entries the initial label is based on the previous registry category and maturity, not a fresh source-code review. For 23 additions it is based on repository metadata and README triage.

## Decision matrix — all 115 repositories

| Repository | Category | Initial decision | Audit state | Rationale / next evidence |
|---|---|---|---|---|
| [3D_bars_market_structure](https://github.com/Shtenco/3D_bars_market_structure) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [computer_vision_trading_metatrader_5](https://github.com/Shtenco/computer_vision_trading_metatrader_5) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [cross_forex_arbitrage_trading_metatrader_5](https://github.com/Shtenco/cross_forex_arbitrage_trading_metatrader_5) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [dlp_solver](https://github.com/Shtenco/dlp_solver) | science-research | **RESEARCH-ONLY** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | research track; evidence and replication gates |
| [global_liquidity_dataminer](https://github.com/Shtenco/global_liquidity_dataminer) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [midas_lite](https://github.com/Shtenco/midas_lite) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [print_money_synergychain](https://github.com/Shtenco/print_money_synergychain) | finance-economy | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | economic system of record / payment / finance |
| [quantum-trading_metatrader5](https://github.com/Shtenco/quantum-trading_metatrader5) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [shtenco_micro_ai](https://github.com/Shtenco/shtenco_micro_ai) | compute-os | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | compute and runtime infrastructure |
| [shtenco_multi_threaded_trading_robot_with_machine_learning_python](https://github.com/Shtenco/shtenco_multi_threaded_trading_robot_with_machine_learning_python) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [shtenco.github.io](https://github.com/Shtenco/shtenco.github.io) | presentation | **ARCHIVE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | presentation artifact; retain source history, reassess active demand |
| [shtencoauantai.github.io](https://github.com/Shtenco/shtencoauantai.github.io) | presentation | **ARCHIVE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | presentation artifact; retain source history, reassess active demand |
| [sinergy_app](https://github.com/Shtenco/sinergy_app) | apps-interface | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | application surface; keep only demand-backed differentiators |
| [sinergy_super_app](https://github.com/Shtenco/sinergy_super_app) | apps-interface | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | application surface; keep only demand-backed differentiators |
| [swap_arbitrage_metatrader_5](https://github.com/Shtenco/swap_arbitrage_metatrader_5) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [synegy_ai_compress](https://github.com/Shtenco/synegy_ai_compress) | compute-os | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | compute and runtime infrastructure |
| [synergistic_economics](https://github.com/Shtenco/synergistic_economics) | finance-economy | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | economic system of record / payment / finance |
| [synergy](https://github.com/Shtenco/synergy) | architecture-governance | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | governance / contracts / architecture |
| [synergy_2chain_qe](https://github.com/Shtenco/synergy_2chain_qe) | finance-economy | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | economic system of record / payment / finance |
| [synergy_adaptive_engine](https://github.com/Shtenco/synergy_adaptive_engine) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [synergy_agent_factory](https://github.com/Shtenco/synergy_agent_factory) | agi-agentic | **KEEP** | README_TRIAGED_SOURCE_PENDING | Substantive runtime; live marketplace operation remains gated and needs end-to-end production checks. |
| [synergy_agent_long_term_memory](https://github.com/Shtenco/synergy_agent_long_term_memory) | agi-agentic | **MERGE-CANDIDATE** | README_TRIAGED_SOURCE_PENDING | README-only on main; compare with other memory projects before consolidation. |
| [synergy_agentic_ai_economy](https://github.com/Shtenco/synergy_agentic_ai_economy) | agi-agentic | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | AI capability modules; consolidate overlapping surfaces, retain unique implementations |
| [synergy_agi_autopilot](https://github.com/Shtenco/synergy_agi_autopilot) | agi-agentic | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | AI capability modules; consolidate overlapping surfaces, retain unique implementations |
| [synergy_agi_nexus](https://github.com/Shtenco/synergy_agi_nexus) | agi-agentic | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | AI capability modules; consolidate overlapping surfaces, retain unique implementations |
| [synergy_agi_olga](https://github.com/Shtenco/synergy_agi_olga) | agi-agentic | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | AI capability modules; consolidate overlapping surfaces, retain unique implementations |
| [synergy_agi_trader](https://github.com/Shtenco/synergy_agi_trader) | agi-agentic | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | AI capability modules; consolidate overlapping surfaces, retain unique implementations |
| [synergy_ai_blockchain](https://github.com/Shtenco/synergy_ai_blockchain) | blockchain-protocol | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | ledger / token protocol; one canonical authority per economic fact |
| [synergy_ai_browser-](https://github.com/Shtenco/synergy_ai_browser-) | agi-agentic | **KEEP** | README_TRIAGED_SOURCE_PENDING | Keep as constrained browser execution primitive; not a full autonomous browser agent. |
| [synergy_ai_coder](https://github.com/Shtenco/synergy_ai_coder) | agi-agentic | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | AI capability modules; consolidate overlapping surfaces, retain unique implementations |
| [synergy_ai_company](https://github.com/Shtenco/synergy_ai_company) | agi-agentic | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | AI capability modules; consolidate overlapping surfaces, retain unique implementations |
| [synergy_ai_economic](https://github.com/Shtenco/synergy_ai_economic) | finance-economy | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | economic system of record / payment / finance |
| [synergy_ai_financial_system](https://github.com/Shtenco/synergy_ai_financial_system) | finance-economy | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | economic system of record / payment / finance |
| [synergy_ai_investment_committee](https://github.com/Shtenco/synergy_ai_investment_committee) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [synergy_ai_language](https://github.com/Shtenco/synergy_ai_language) | agi-agentic | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | AI capability modules; consolidate overlapping surfaces, retain unique implementations |
| [synergy_ai_llm_rwkv](https://github.com/Shtenco/synergy_ai_llm_rwkv) | compute-os | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | compute and runtime infrastructure |
| [synergy_ai_trade_terminal](https://github.com/Shtenco/synergy_ai_trade_terminal) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [synergy_ai_workspace](https://github.com/Shtenco/synergy_ai_workspace) | apps-interface | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | application surface; keep only demand-backed differentiators |
| [synergy_algotrading_graph_system](https://github.com/Shtenco/synergy_algotrading_graph_system) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [synergy_app](https://github.com/Shtenco/synergy_app) | apps-interface | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | application surface; keep only demand-backed differentiators |
| [synergy_app_family](https://github.com/Shtenco/synergy_app_family) | apps-interface | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | application surface; keep only demand-backed differentiators |
| [synergy_apps](https://github.com/Shtenco/synergy_apps) | apps-interface | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | application surface; keep only demand-backed differentiators |
| [synergy_binary_quantum_theory](https://github.com/Shtenco/synergy_binary_quantum_theory) | science-research | **RESEARCH-ONLY** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | research track; evidence and replication gates |
| [synergy_blochain_budget](https://github.com/Shtenco/synergy_blochain_budget) | finance-economy | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | economic system of record / payment / finance |
| [synergy_cashero](https://github.com/Shtenco/synergy_cashero) | finance-economy | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | economic system of record / payment / finance |
| [synergy_chain](https://github.com/Shtenco/synergy_chain) | blockchain-protocol | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | ledger / token protocol; one canonical authority per economic fact |
| [synergy_chain_print_money](https://github.com/Shtenco/synergy_chain_print_money) | finance-economy | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | economic system of record / payment / finance |
| [synergy_cold_nuclear](https://github.com/Shtenco/synergy_cold_nuclear) | research-other | **RESEARCH-ONLY** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | research track; evidence and replication gates |
| [synergy_complex_matrix_multiplication](https://github.com/Shtenco/synergy_complex_matrix_multiplication) | compute-os | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | compute and runtime infrastructure |
| [synergy_computing_topology](https://github.com/Shtenco/synergy_computing_topology) | compute-os | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | compute and runtime infrastructure |
| [synergy_crypto_pump](https://github.com/Shtenco/synergy_crypto_pump) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [synergy_eml_math](https://github.com/Shtenco/synergy_eml_math) | science-research | **KEEP** | README_TRIAGED_SOURCE_PENDING | Canonical EML home; distinguish proof, identity, bounded search, heuristic and empirical evidence. |
| [synergy_epstein_network](https://github.com/Shtenco/synergy_epstein_network) | graph-research | **RESEARCH-ONLY** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | research track; evidence and replication gates |
| [synergy_eurasian](https://github.com/Shtenco/synergy_eurasian) | finance-economy | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | economic system of record / payment / finance |
| [synergy_financial_os](https://github.com/Shtenco/synergy_financial_os) | finance-economy | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | economic system of record / payment / finance |
| [synergy_gguf_compress](https://github.com/Shtenco/synergy_gguf_compress) | compute-os | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | compute and runtime infrastructure |
| [synergy_gllm_nexus](https://github.com/Shtenco/synergy_gllm_nexus) | agi-agentic | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | AI capability modules; consolidate overlapping surfaces, retain unique implementations |
| [synergy_graph_print_money](https://github.com/Shtenco/synergy_graph_print_money) | finance-economy | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | economic system of record / payment / finance |
| [synergy_hierarchical_cognitive_memory_architecture](https://github.com/Shtenco/synergy_hierarchical_cognitive_memory_architecture) | agi-agentic | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | AI capability modules; consolidate overlapping surfaces, retain unique implementations |
| [synergy_lead_search_engline](https://github.com/Shtenco/synergy_lead_search_engline) | search-growth | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | distribution and discovery capability; validate demand and unique data |
| [synergy_long_term_harness](https://github.com/Shtenco/synergy_long_term_harness) | agi-agentic | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | AI capability modules; consolidate overlapping surfaces, retain unique implementations |
| [synergy_maps](https://github.com/Shtenco/synergy_maps) | apps-interface | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | application surface; keep only demand-backed differentiators |
| [synergy_market_graph](https://github.com/Shtenco/synergy_market_graph) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [synergy_market_maker](https://github.com/Shtenco/synergy_market_maker) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [synergy_marketvision](https://github.com/Shtenco/synergy_marketvision) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [synergy_matrix_sota](https://github.com/Shtenco/synergy_matrix_sota) | compute-os | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | compute and runtime infrastructure |
| [synergy_megaproject](https://github.com/Shtenco/synergy_megaproject) | research-strategy | **RESEARCH-ONLY** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | research track; evidence and replication gates |
| [synergy_messenger](https://github.com/Shtenco/synergy_messenger) | apps-interface | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | application surface; keep only demand-backed differentiators |
| [synergy_meta_api](https://github.com/Shtenco/synergy_meta_api) | protocol-transport | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | network and protocol infrastructure |
| [synergy_meta_os](https://github.com/Shtenco/synergy_meta_os) | compute-os | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | compute and runtime infrastructure |
| [synergy_metachain](https://github.com/Shtenco/synergy_metachain) | blockchain-protocol | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | ledger / token protocol; one canonical authority per economic fact |
| [synergy_metaverse](https://github.com/Shtenco/synergy_metaverse) | apps-interface | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | application surface; keep only demand-backed differentiators |
| [synergy_midas_ai](https://github.com/Shtenco/synergy_midas_ai) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [synergy_midas_ai_trading_system](https://github.com/Shtenco/synergy_midas_ai_trading_system) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [synergy_midas_institutional](https://github.com/Shtenco/synergy_midas_institutional) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [synergy_motherboard_xpu_xml](https://github.com/Shtenco/synergy_motherboard_xpu_xml) | compute-os | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | compute and runtime infrastructure |
| [synergy_net](https://github.com/Shtenco/synergy_net) | protocol-transport | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | network and protocol infrastructure |
| [synergy_nexus_science_agent](https://github.com/Shtenco/synergy_nexus_science_agent) | agi-agentic | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | AI capability modules; consolidate overlapping surfaces, retain unique implementations |
| [synergy_pay_system](https://github.com/Shtenco/synergy_pay_system) | finance-economy | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | economic system of record / payment / finance |
| [synergy_post_quantum_radio](https://github.com/Shtenco/synergy_post_quantum_radio) | protocol-transport | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | network and protocol infrastructure |
| [synergy_project](https://github.com/Shtenco/synergy_project) | architecture-governance | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | governance / contracts / architecture |
| [synergy_qe](https://github.com/Shtenco/synergy_qe) | finance-economy | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | economic system of record / payment / finance |
| [synergy_qr_compress](https://github.com/Shtenco/synergy_qr_compress) | compute-os | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | compute and runtime infrastructure |
| [synergy_quantlab](https://github.com/Shtenco/synergy_quantlab) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [synergy_relative_value](https://github.com/Shtenco/synergy_relative_value) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [synergy_riskguard](https://github.com/Shtenco/synergy_riskguard) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [synergy_search_engline](https://github.com/Shtenco/synergy_search_engline) | finance-economy | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | economic system of record / payment / finance |
| [synergy_shhts](https://github.com/Shtenco/synergy_shhts) | protocol-transport | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | network and protocol infrastructure |
| [synergy_shttps](https://github.com/Shtenco/synergy_shttps) | protocol-transport | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | network and protocol infrastructure |
| [synergy_skill_intelligence_repository](https://github.com/Shtenco/synergy_skill_intelligence_repository) | agi-agentic | **KEEP** | README_TRIAGED_SOURCE_PENDING | Strategic governed knowledge asset; 136 sources registered, 48 GitHub records checked; full ingestion not verified. |
| [synergy_system](https://github.com/Shtenco/synergy_system) | architecture-governance | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | governance / contracts / architecture |
| [synergy_trademux](https://github.com/Shtenco/synergy_trademux) | trading-quant | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | trading and analytics; consolidate overlapping products, retain differentiated research |
| [synergy_triangle_money_system](https://github.com/Shtenco/synergy_triangle_money_system) | finance-economy | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | economic system of record / payment / finance |
| [synergy_turbo_linux](https://github.com/Shtenco/synergy_turbo_linux) | compute-os | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | compute and runtime infrastructure |
| [synergy_usds](https://github.com/Shtenco/synergy_usds) | finance-economy | **KEEP** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | economic system of record / payment / finance |
| [synergy.github.io](https://github.com/Shtenco/synergy.github.io) | presentation | **ARCHIVE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | presentation artifact; retain source history, reassess active demand |
| [synergychain.github.io](https://github.com/Shtenco/synergychain.github.io) | blockchain-protocol | **MERGE-CANDIDATE** | PRIOR_REGISTRY_ONLY_SOURCE_REAUDIT_PENDING | ledger / token protocol; one canonical authority per economic fact |
| [tiimeweb_synergy_exactly_once_delivery](https://github.com/Shtenco/tiimeweb_synergy_exactly_once_delivery) | protocol-transport | **MERGE-CANDIDATE** | README_TRIAGED_SOURCE_PENDING | CI covers syntax/docs only; delivery semantics require integration verification. |
| [timeweb_synergy_agent_long_term_memory](https://github.com/Shtenco/timeweb_synergy_agent_long_term_memory) | agi-agentic | **RESEARCH-ONLY** | README_TRIAGED_SOURCE_PENDING | Prototype only; exact-key persistence, not semantic long-term memory. |
| [timeweb_synergy_ai_infrastructure_agent](https://github.com/Shtenco/timeweb_synergy_ai_infrastructure_agent) | agi-agentic | **MERGE-CANDIDATE** | README_TRIAGED_SOURCE_PENDING | Allowlist prototype; real sandbox execution not tested. |
| [timeweb_synergy_backtest_oos_lab](https://github.com/Shtenco/timeweb_synergy_backtest_oos_lab) | trading-quant | **KEEP** | README_TRIAGED_SOURCE_PENDING | Keep as validation control; no live-order profitability claim. |
| [timeweb_synergy_benchmark_statistics](https://github.com/Shtenco/timeweb_synergy_benchmark_statistics) | research-other | **RESEARCH-ONLY** | README_TRIAGED_SOURCE_PENDING | Depends on upstream binary-network experiment; not independent. |
| [timeweb_synergy_binary_neural_networks](https://github.com/Shtenco/timeweb_synergy_binary_neural_networks) | compute-os | **RESEARCH-ONLY** | README_TRIAGED_SOURCE_PENDING | Small Digits dataset; no universal acceleration claim. |
| [timeweb_synergy_codebase_intelligence](https://github.com/Shtenco/timeweb_synergy_codebase_intelligence) | agi-agentic | **MERGE-CANDIDATE** | README_TRIAGED_SOURCE_PENDING | Synthetic catalogue only; no large real repository evaluation. |
| [timeweb_synergy_cpu_gpu_cost_benchmark](https://github.com/Shtenco/timeweb_synergy_cpu_gpu_cost_benchmark) | compute-os | **RESEARCH-ONLY** | README_TRIAGED_SOURCE_PENDING | No paid GPU cloud bills; calculator/local CPU measurements only. |
| [timeweb_synergy_cpu_language_model](https://github.com/Shtenco/timeweb_synergy_cpu_language_model) | compute-os | **RESEARCH-ONLY** | README_TRIAGED_SOURCE_PENDING | Tiny Shakespeare short runs; not production LLM evidence. |
| [timeweb_synergy_fault_injection_lab](https://github.com/Shtenco/timeweb_synergy_fault_injection_lab) | protocol-transport | **MERGE-CANDIDATE** | README_TRIAGED_SOURCE_PENDING | Local replicas only; combine evidence with recovery and retry labs, not code automatically. |
| [timeweb_synergy_llm_memory_lab](https://github.com/Shtenco/timeweb_synergy_llm_memory_lab) | agi-agentic | **RESEARCH-ONLY** | README_TRIAGED_SOURCE_PENDING | Synthetic retrieval; no real LLM generation proven. |
| [timeweb_synergy_ml_validation_lab](https://github.com/Shtenco/timeweb_synergy_ml_validation_lab) | research-other | **RESEARCH-ONLY** | README_TRIAGED_SOURCE_PENDING | Limited UCI datasets; no production validation. |
| [timeweb_synergy_multiagent_benchmark](https://github.com/Shtenco/timeweb_synergy_multiagent_benchmark) | agi-agentic | **RESEARCH-ONLY** | README_TRIAGED_SOURCE_PENDING | Cost model only; no independent live agents. |
| [timeweb_synergy_python_cpp_performance](https://github.com/Shtenco/timeweb_synergy_python_cpp_performance) | compute-os | **RESEARCH-ONLY** | README_TRIAGED_SOURCE_PENDING | Local machine measurements only. |
| [timeweb_synergy_rag_quality_cost](https://github.com/Shtenco/timeweb_synergy_rag_quality_cost) | agi-agentic | **RESEARCH-ONLY** | README_TRIAGED_SOURCE_PENDING | Synthetic retrieval diagnostic; no live end-to-end RAG. |
| [timeweb_synergy_retry_storm_lab](https://github.com/Shtenco/timeweb_synergy_retry_storm_lab) | research-other | **RESEARCH-ONLY** | README_TRIAGED_SOURCE_PENDING | Local HTTP experiment; benchmark only, no production SLA. |
| [timeweb_synergy_rnn_transformer_benchmark](https://github.com/Shtenco/timeweb_synergy_rnn_transformer_benchmark) | compute-os | **RESEARCH-ONLY** | README_TRIAGED_SOURCE_PENDING | Specific bounded dataset/configuration only. |
| [timeweb_synergy_service_recovery](https://github.com/Shtenco/timeweb_synergy_service_recovery) | protocol-transport | **MERGE-CANDIDATE** | README_TRIAGED_SOURCE_PENDING | Local service restart experiment; not production cluster. |

## New repositories added in this reconciliation

- [synergy_agent_factory](https://github.com/Shtenco/synergy_agent_factory) — KEEP; Substantive runtime; live marketplace operation remains gated and needs end-to-end production checks.
- [synergy_agent_long_term_memory](https://github.com/Shtenco/synergy_agent_long_term_memory) — MERGE-CANDIDATE; README-only on main; compare with other memory projects before consolidation.
- [synergy_ai_browser-](https://github.com/Shtenco/synergy_ai_browser-) — KEEP; Keep as constrained browser execution primitive; not a full autonomous browser agent.
- [synergy_eml_math](https://github.com/Shtenco/synergy_eml_math) — KEEP; Canonical EML home; distinguish proof, identity, bounded search, heuristic and empirical evidence.
- [synergy_skill_intelligence_repository](https://github.com/Shtenco/synergy_skill_intelligence_repository) — KEEP; Strategic governed knowledge asset; 136 sources registered, 48 GitHub records checked; full ingestion not verified.
- [tiimeweb_synergy_exactly_once_delivery](https://github.com/Shtenco/tiimeweb_synergy_exactly_once_delivery) — MERGE-CANDIDATE; CI covers syntax/docs only; delivery semantics require integration verification.
- [timeweb_synergy_agent_long_term_memory](https://github.com/Shtenco/timeweb_synergy_agent_long_term_memory) — RESEARCH-ONLY; Prototype only; exact-key persistence, not semantic long-term memory.
- [timeweb_synergy_ai_infrastructure_agent](https://github.com/Shtenco/timeweb_synergy_ai_infrastructure_agent) — MERGE-CANDIDATE; Allowlist prototype; real sandbox execution not tested.
- [timeweb_synergy_backtest_oos_lab](https://github.com/Shtenco/timeweb_synergy_backtest_oos_lab) — KEEP; Keep as validation control; no live-order profitability claim.
- [timeweb_synergy_benchmark_statistics](https://github.com/Shtenco/timeweb_synergy_benchmark_statistics) — RESEARCH-ONLY; Depends on upstream binary-network experiment; not independent.
- [timeweb_synergy_binary_neural_networks](https://github.com/Shtenco/timeweb_synergy_binary_neural_networks) — RESEARCH-ONLY; Small Digits dataset; no universal acceleration claim.
- [timeweb_synergy_codebase_intelligence](https://github.com/Shtenco/timeweb_synergy_codebase_intelligence) — MERGE-CANDIDATE; Synthetic catalogue only; no large real repository evaluation.
- [timeweb_synergy_cpu_gpu_cost_benchmark](https://github.com/Shtenco/timeweb_synergy_cpu_gpu_cost_benchmark) — RESEARCH-ONLY; No paid GPU cloud bills; calculator/local CPU measurements only.
- [timeweb_synergy_cpu_language_model](https://github.com/Shtenco/timeweb_synergy_cpu_language_model) — RESEARCH-ONLY; Tiny Shakespeare short runs; not production LLM evidence.
- [timeweb_synergy_fault_injection_lab](https://github.com/Shtenco/timeweb_synergy_fault_injection_lab) — MERGE-CANDIDATE; Local replicas only; combine evidence with recovery and retry labs, not code automatically.
- [timeweb_synergy_llm_memory_lab](https://github.com/Shtenco/timeweb_synergy_llm_memory_lab) — RESEARCH-ONLY; Synthetic retrieval; no real LLM generation proven.
- [timeweb_synergy_ml_validation_lab](https://github.com/Shtenco/timeweb_synergy_ml_validation_lab) — RESEARCH-ONLY; Limited UCI datasets; no production validation.
- [timeweb_synergy_multiagent_benchmark](https://github.com/Shtenco/timeweb_synergy_multiagent_benchmark) — RESEARCH-ONLY; Cost model only; no independent live agents.
- [timeweb_synergy_python_cpp_performance](https://github.com/Shtenco/timeweb_synergy_python_cpp_performance) — RESEARCH-ONLY; Local machine measurements only.
- [timeweb_synergy_rag_quality_cost](https://github.com/Shtenco/timeweb_synergy_rag_quality_cost) — RESEARCH-ONLY; Synthetic retrieval diagnostic; no live end-to-end RAG.
- [timeweb_synergy_retry_storm_lab](https://github.com/Shtenco/timeweb_synergy_retry_storm_lab) — RESEARCH-ONLY; Local HTTP experiment; benchmark only, no production SLA.
- [timeweb_synergy_rnn_transformer_benchmark](https://github.com/Shtenco/timeweb_synergy_rnn_transformer_benchmark) — RESEARCH-ONLY; Specific bounded dataset/configuration only.
- [timeweb_synergy_service_recovery](https://github.com/Shtenco/timeweb_synergy_service_recovery) — MERGE-CANDIDATE; Local service restart experiment; not production cluster.

## Next source-audit gates

1. **Source tree and code:** enumerate root tree, languages, LOC, tests, packaging, licenses, secrets, generated artifacts and entry points.
2. **Dependencies:** parse pyproject/package manifests, lockfiles, SBOM, dependency freshness and known vulnerabilities.
3. **Tests and CI:** inspect workflow definitions, latest default-branch run, test jobs, exact commit SHA and failed/skipped jobs.
4. **Branches and PRs:** enumerate every branch, compare with default branch, map open PR stacks and dependencies, identify unique commits; no automatic deletion.
5. **Cross-repository overlap:** compare exact file hashes and API/schema contracts; distinguish shared boilerplate from duplicated domain logic.
6. **Product economics:** identify external users, revenue, switching costs, proprietary data, regulatory permissions and measurable network effects.
7. **Final decision:** upgrade provisional decision only with evidence; keep `ARCHIVE-CANDIDATE` non-destructive until human approval.

## Evidence already inspected in this pass

- `synergy/registry/repos.json`: 92 previous entries; reconciled to 115.
- README triage for all 23 newly added repositories.
- `synergy_agent_factory`: README, source package listing, tests listing, journal/recovery tests, CI workflow and latest Actions run metadata. Latest observed CI run #176 for PR #2 completed successfully on 2026-12-02; this is branch CI, not proof that the PR is merged or production deployment is healthy.
- `synergy_skill_intelligence_repository`: README, source registry claims and latest Actions metadata; latest observed ingestion run #60 failed on 2026-11-27. Its own README states 136 source candidates and 48 GitHub repository records checked, with full ingestion and runtime adapters still pending.
- `synergy_eml_math`: README, operating model, test-tree listing and latest Actions metadata; latest observed research run #17 failed on 2026-12-02. Research claims must remain separated into proofs, exact identities, bounded searches, heuristics and empirical benchmarks.
- `timeweb_synergy_retry_storm_lab`: README and latest Actions run #7 passed on 2026-11-24; its own README reports local-only measurements and three repetitions, not cloud SLA evidence.

## No destructive changes

No repository was deleted, archived, merged, renamed, or had branches deleted. This matrix is a decision aid, not an execution order.
