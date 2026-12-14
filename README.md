# Awesome Frugal AI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Curated resources for getting the same result from AI with less compute, so a lower bill and lower emissions.

## What frugal AI means

The term has two meanings that this list brings together. In the French and AFNOR sense, set out in [AFNOR Spec 2314](https://afnor.org/en/news/referential-for-measuring-and-reducing-environmental-impact-of-ia), frugal AI means justifying the need for AI, quantifying its environmental impact over the life cycle and reducing it. In the cost-led sense, used by the [Cambridge Judge Frugal AI Hub](https://www.jbs.cam.ac.uk/2026/frugal-ai-takes-the-stage-at-india-ai-impact-summit-2026/) and in India, it means affordable, compute-light AI that works under real constraints. Both reward the same habits: smaller models, fewer tokens, fewer calls, and measurement.

Most carbon figures for AI use are estimates built from energy models and grid factors, not direct measurements. Entries below say which is which.

## Contents

- [Standards and frameworks](#standards-and-frameworks)
- [Measure](#measure)
- [Choose smaller models](#choose-smaller-models)
- [Cut tokens and calls](#cut-tokens-and-calls)
- [Courses and challenges](#courses-and-challenges)
- [Books and papers](#books-and-papers)
- [Programmes and communities](#programmes-and-communities)
- [Related lists](#related-lists)

## Standards and frameworks

- [AFNOR Spec 2314](https://afnor.org/en/news/referential-for-measuring-and-reducing-environmental-impact-of-ia) - French voluntary reference framework for frugal AI, with a shared vocabulary, a life-cycle impact method and best-practice sheets by role.
- [AFNOR Spec 2314 download](https://telechargement.afnor.info/normalisation-afnor-spec-ia-frugale) - Free download of the AFNOR Spec 2314 document (French).
- [Ecolab engagement kit for frugal AI](https://www.sustainableaicoalition.org/wp-content/uploads/Engagement-Kit-for-Frugal-AI-.pdf) - Fifteen practices from qualifying the need through model choice to measurement, from the French ministry's Ecolab with Hub France IA and AFNOR.
- [Software Carbon Intensity (SCI) specification](https://sci.greensoftware.foundation/) - Green Software Foundation method for scoring the carbon intensity of a software system.
- [SCI for AI](https://github.com/Green-Software-Foundation/sci-ai) - Green Software Foundation work extending the SCI specification to AI systems.
- [GHG Protocol](https://ghgprotocol.org/) - Accounting standards that most corporate Scope 3 reporting of AI services builds on.
- [ENS Challenge Data Frugal AI guide](https://challengedata.ens.fr/static/Guide_IA_Frugale_EN.pdf) - Practical guide to frugal AI from the ENS Challenge Data.

## Measure

- [EcoLogits](https://github.com/genai-impact/ecologits) - Python library that estimates the energy and carbon footprint of generative AI API calls from model and token counts.
- [EcoLogits Calculator](https://huggingface.co/spaces/genai-impact/ecologits-calculator) - Web calculator to estimate the impact of LLM requests.
- [CodeCarbon](https://github.com/mlco2/codecarbon) - Library that tracks the power use of the machine running your code and converts it to CO2e using grid carbon intensity.
- [AI Energy Score](https://huggingface.co/AIEnergyScore) - Benchmark and leaderboard comparing energy use of models on standard tasks.
- [ML.ENERGY Leaderboard](https://ml.energy/leaderboard/) - Measured GPU energy per request for open models.
- [ML.ENERGY Benchmark](https://github.com/ml-energy/benchmark) - Open-source code for measuring the energy of LLM inference.
- [Zeus](https://github.com/ml-energy/zeus) - Library for measuring and optimising GPU energy use in deep learning.
- [CLEER](https://cleerdash.sustainableaigroup.com/) - Dashboard estimating per-token energy of commercial LLMs, from the Sustainable AI Group.
- [Fruggr](https://fruggr.io/) - Digital sustainability platform that includes an AI efficiency module.
- [Boavizta](https://boavizta.org/en) - French non-profit producing open methods and data for the environmental impact of IT.
- [Boavizta API](https://github.com/Boavizta/boaviztapi) - Open API estimating the footprint of hardware and cloud instances.
- [Green Algorithms](https://www.green-algorithms.org/) - Calculator that estimates the carbon footprint of a computation from hardware and runtime.
- [ML CO2 Impact calculator](https://mlco2.github.io/impact/) - Calculator for estimating emissions of training runs.
- [Cloud Carbon Footprint](https://www.cloudcarbonfootprint.org/) - Open-source tool estimating energy and emissions of cloud usage, including GPU instances.
- [Scaphandre](https://github.com/hubblo-org/scaphandre) - Agent that reports per-process power consumption on servers.
- [Kepler](https://github.com/sustainable-computing-io/kepler) - Kubernetes component that reports per-pod energy use.
- [SAEF (SOMA AI Emission Factors)](https://github.com/guillermollopis/soma-ai-emission-factors) - Versioned dataset of estimated per-token energy and CO2e factors for commercial AI models by model class and region. Free for non-commercial use; each release becomes CC BY 4.0 six months after publication.
- [Frugal LLM Index](https://somaai.earth/ai-footprint/most-frugal-llms) - Ranking of language models by estimated energy, carbon and list-price cost per task.
- [Electricity Maps](https://www.electricitymaps.com/) - Grid carbon-intensity data used by many carbon estimators.

## Choose smaller models

- [Open LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard) - Benchmark scores for open models, filterable by parameter count.
- [Artificial Analysis](https://artificialanalysis.ai/) - Independent comparison of model quality, speed and price across providers.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) - C/C++ inference engine that runs quantised models on CPUs and modest GPUs.
- [Ollama](https://ollama.com/) - Tool for running open models locally.
- [bitsandbytes](https://github.com/bitsandbytes-foundation/bitsandbytes) - Library for 8-bit and 4-bit quantisation of PyTorch models.
- [AutoGPTQ](https://github.com/AutoGPTQ/AutoGPTQ) - Weight quantisation package based on the GPTQ algorithm.
- [AutoAWQ](https://github.com/casper-hansen/AutoAWQ) - Package implementing activation-aware 4-bit weight quantisation.
- [Pruna](https://github.com/PrunaAI/pruna) - Open-source framework combining compression methods to speed up and shrink models.
- [Hugging Face Optimum](https://github.com/huggingface/optimum) - Toolkit for exporting, quantising and accelerating Transformers models on target hardware.
- [LLM Compressor](https://github.com/vllm-project/llm-compressor) - Library for applying quantisation and sparsity to models for vLLM deployment.
- [Distilling the Knowledge in a Neural Network](https://arxiv.org/abs/1503.02531) - Hinton, Vinyals and Dean paper that introduced knowledge distillation.
- [DistilBERT paper](https://arxiv.org/abs/1910.01108) - Shows distillation can shrink BERT by 40 percent while keeping most of its accuracy.
- [Multiverse Computing](https://multiversecomputing.com/) - Spanish company that sells compressed versions of large language models.
- [vLLM](https://github.com/vllm-project/vllm) - High-throughput inference engine with batching and quantisation support.

## Cut tokens and calls

- [Anthropic prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) - Documentation on reusing a cached prompt prefix to cut cost and latency.
- [OpenAI prompt caching](https://platform.openai.com/docs/guides/prompt-caching) - Documentation on automatic caching of repeated prompt prefixes.
- [OpenAI Batch API](https://platform.openai.com/docs/guides/batch) - Asynchronous batch processing offered at a lower price than real-time calls.
- [Anthropic Message Batches](https://docs.anthropic.com/en/docs/build-with-claude/batch-processing) - Asynchronous batch processing for the Claude API at reduced price.
- [RouteLLM](https://github.com/lm-sys/RouteLLM) - Framework for routing each query to a cheaper or stronger model.
- [LiteLLM](https://github.com/BerriAI/litellm) - Gateway that unifies many providers and tracks spend per key and team.
- [Portkey AI Gateway](https://github.com/Portkey-AI/gateway) - Open-source gateway with routing, caching and fallbacks.
- [Helicone](https://github.com/Helicone/helicone) - Open-source observability for LLM requests, including cost tracking.
- [Langfuse](https://github.com/langfuse/langfuse) - Open-source LLM tracing that records token usage and cost.
- [GPTCache](https://github.com/zilliztech/GPTCache) - Semantic cache that reuses answers to similar queries.
- [LLMLingua](https://github.com/microsoft/LLMLingua) - Prompt compression method and library that shortens prompts with limited quality loss.
- [FrugalGPT](https://arxiv.org/abs/2305.05176) - Paper on cascading and routing between LLMs to cut cost.
- [RouteLLM paper](https://arxiv.org/abs/2406.18665) - Paper describing learned routers between strong and weak models.

## Courses and challenges

- [Frugal AI Challenge](https://frugal-ai-challenge.github.io) - Hugging Face, Data for Good and French ministry challenge scoring models on accuracy and measured energy.
- [Frugal AI Challenge winners](https://huggingface.co/blog/frugal-ai-challenge/announcing-the-challenge-winners) - Results of the 2025 challenge across three tasks.
- [AFNOR Compétences IA frugale training](https://competences.afnor.org/formations/ia-frugale) - Training course on frugal AI based on the AFNOR spec (French).
- [Green IT frugal AI training](https://www.greenit.fr/?p=17535) - Green IT training page on frugal AI (French).
- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course) - Free course that includes fine-tuning and running small open models.
- [Le Dernier Clic, episode 11](https://podcast.ausha.co/le-dernier-clic/11-ia-frugale-les-vrais-couts-d-un-token) - Podcast episode on frugal AI and the real cost of a token (French).
- [Projet Celsius, what is frugal AI](https://projetcelsius.com/en/ai/analyses/what-is-frugal-ai/) - Explainer on the frugal AI concept.

## Books and papers

- [Energy and Policy Considerations for Deep Learning in NLP](https://arxiv.org/abs/1906.02243) - Strubell et al. paper that put a figure on training emissions of NLP models.
- [Power Hungry Processing](https://arxiv.org/abs/2311.16863) - Luccioni et al. measurement of inference energy across tasks and models.
- [Estimating the Carbon Footprint of BLOOM](https://arxiv.org/abs/2211.02001) - Life-cycle emissions of training and serving a 176B parameter model.
- [From Words to Watts](https://arxiv.org/abs/2310.03003) - Paper benchmarking the energy cost of LLM inference.
- [Green AI](https://arxiv.org/abs/1907.10597) - Schwartz et al. paper arguing for reporting efficiency alongside accuracy.
- [Carbon Emissions and Large Neural Network Training](https://arxiv.org/abs/2104.10350) - Patterson et al. analysis of training energy and the effect of hardware and data-centre choices.
- [Vers une IA frugale (Eyrolles)](https://www.calameo.com/books/00532236209f61d1973e4) - Book on frugal AI by Marrone, Courboulay and Drahon (French).
- [Minalogic white paper on AI and decarbonisation](https://www.minalogic.com/wp-content/uploads/2025/09/minalogic-livre-blanc-ia-decarbonation-2025.pdf) - French cluster white paper on AI and decarbonisation.
- [Five takeaways on frugal AI (The Climate Group)](https://www.theclimategroup.org/our-work/news/london-calling-five-takeaways-on-frugal-ai-from-serish-gandikota) - Summary of a talk on frugal AI by Serish Gandikota of the Cambridge Frugal AI Hub.

## Programmes and communities

- [Coalition for Sustainable AI](https://www.sustainableaicoalition.org/) - International coalition launched around the Paris AI Action Summit to align work on AI and the environment.
- [Green Software Foundation](https://greensoftware.foundation/) - Industry body for green software standards and tooling.
- [Cambridge Judge Frugal AI Hub](https://www.jbs.cam.ac.uk/2026/frugal-ai-takes-the-stage-at-india-ai-impact-summit-2026/) - Cambridge Judge Business School announcement of its Frugal AI Hub, with a focus on affordable, compute-light AI.
- [Hub France IA](https://www.hub-franceia.fr/) - French AI association that co-authored the Ecolab frugal AI kit.
- [Institut du Numerique Responsable](https://institutnr.org/) - French institute for responsible digital practice.
- [Data for Good](https://dataforgood.fr/) - French volunteer collective that co-organised the Frugal AI Challenge.
- [Sustainable AI Group](https://sustainableaigroup.com/) - Research group behind the CLEER dashboard.
- [FinOps Foundation](https://www.finops.org/) - Community on cloud financial management, increasingly covering AI cost.
- [Algoritmos Verdes](https://algoritmosverdes.gob.es/) - Spanish government programme on energy-efficient and sustainable AI (Spanish).

## Related lists

- [awesome-green-ai](https://github.com/samuelrince/awesome-green-ai) - Curated list of resources on green AI.
- [awesome-green-software](https://github.com/Green-Software-Foundation/awesome-green-software) - Curated list from the Green Software Foundation.
- [awesome (sindresorhus)](https://github.com/sindresorhus/awesome) - The main index of awesome lists.

## Contributing

Pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.

---

Maintained by [SOMA AI](https://somaai.earth/).
