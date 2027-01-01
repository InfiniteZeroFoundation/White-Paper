# Research

A reading list for anyone building or thinking about Infinitezero. We collected most of it while writing the [white paper](Infinitezero-Whitepaper.pdf).

Each entry says what the work found in plain words, and why it matters to us. Being listed doesn't mean the authors are connected to Infinitezero, or that we agree with everything in the paper.

**On this page:** [Start here](#start-here) · [Privacy](#privacy) · [Honest checking](#honest-checking) · [Everyone gets the same answer](#everyone-gets-the-same-answer) · [Slow and missing devices](#slow-and-missing-devices) · [Fairness and incentives](#fairness-and-incentives) · [AI agents](#ai-agents) · [Who else is building](#who-else-is-building) · [Add a paper](#add-a-paper)

## Start here

New to this? Read these five, in this order.

1. **[Communication-Efficient Learning of Deep Networks from Decentralized Data](https://arxiv.org/abs/1602.05629)** (2017). Where federated learning began: train on each device, then average the results.
2. **[Advances and Open Problems in Federated Learning](https://arxiv.org/abs/1912.04977)** (2021). The standard map of the field. Long, so use it as a reference.
3. **[Deep Leakage from Gradients](https://arxiv.org/abs/1906.08935)** (2019). Why "we only share updates" is not enough: training data can be rebuilt from them.
4. **[Optimistic Verifiable Training by Controlling Hardware Nondeterminism](https://arxiv.org/abs/2403.09603)** (2024). Why two honest computers can get different answers, and how to stop that.
5. **[Covenant-72B: Pre-Training a 72B LLM with Trustless Peers Over-the-Internet](https://arxiv.org/abs/2603.08163)** (2026). How far open, blockchain-coordinated training has already come.

## Privacy

What an update can give away, and how to protect it.

| Paper | In plain words | Why it matters to us |
| :--- | :--- | :--- |
| [Inverting Gradients](https://arxiv.org/abs/2003.14053) (2020) | Rebuilding training data still works after many local training steps. | Training for longer on the device doesn't make an update safe. |
| [No More Guessing](https://arxiv.org/abs/2604.15063) (2026) | Whoever sends out a rigged model can rebuild training records and *know* the result is right. Shown on simple, fully connected networks. | The model itself can be the attack, so it matters who can start one and how it is checked. |
| [Learning Differentially Private Recurrent Language Models](https://arxiv.org/abs/1710.06963) (2018) | Adds noise to federated averaging, with a formal privacy measure. | The basis for optional client-side noise. |
| [Distributed Discrete Gaussian Mechanism](https://arxiv.org/abs/2102.06387) (2021) | Each device adds a little noise, and only the noisy total is ever revealed. | A route to privacy with no trusted server. |
| [Federated Learning of Gboard Language Models with DP](https://arxiv.org/abs/2305.18465) (2023) | Google trained and launched more than twenty keyboard models this way. | Proof that it works in daily use, and at what scale. |
| [Confidential Federated Computations](https://arxiv.org/abs/2404.10764) (2024) | Uses secure hardware so people needn't trust the company running the service. | An alternative to cryptography-only designs. |
| [PRoVeFL](https://arxiv.org/abs/2607.06612) (2026) | Tries for privacy, protection from bad updates and checkable results all at once. | The combination we need most, and still an open problem. |

**Related work here:** [privacy design, DevNet #400](https://github.com/InfiniteZeroFoundation/DevNet/pull/400)

## Honest checking

Keeping bad updates out.

| Paper | In plain words | Why it matters to us |
| :--- | :--- | :--- |
| [Machine Learning with Adversaries](https://arxiv.org/abs/1703.02757) (2017) | One bad update can drag a plain average anywhere. | Why updates are scored *before* they are averaged. |
| [Byzantine-Robust Distributed Learning](https://arxiv.org/abs/1803.01498) (2018) | The theory behind using medians and trimmed averages. | Supports the median score. |
| [FLTrust](https://arxiv.org/abs/2012.13995) (2020) | The server judges updates against a small, clean dataset of its own. | The closest match to auditors with held-back test data. |
| [How To Backdoor Federated Learning](https://arxiv.org/abs/1807.00459) (2020) | One participant can hide a secret behavior while the model still scores well. | Our scoring won't catch this. The white paper says so. |
| [Do We Really Need New Byzantine-robust Aggregation Rules?](https://arxiv.org/abs/2501.17381) (2025) | Strengthening the simple old rules can work as well as inventing new ones. | A reason to keep things simple. |
| [DAO-FL](https://doi.org/10.36227/techrxiv.24546502) (2023, preprint) | Uses smart-contract DAOs and membership tokens to check incoming local updates and approve global model updates by multisignature, evaluated qualitatively. | An earlier design for separating on-chain input checking from update approval, though without our staked validators or scoring. |
| [CurvedJury](https://doi.org/10.1109/dapps69803.2026.00012) (2026) | Draws jurors for a dispute using both stake and voting record, so that, with the right setting, splitting one stake across fake identities lowers its total weight. Anyone can re-check the draw from a published seed. Tested in simulation, with a prototype smart contract. | We have not settled whether disputes should go to freshly drawn Validators. The checkable draw is the part to study: we [decided against weighting selection by stake](https://github.com/InfiniteZeroFoundation/DevNet/blob/develop/Developer/rejected-ideas/stake-weighted-validator-selection.md). |
| [RzkFL](https://doi.org/10.1109/blockchain67634.2025.00028) (2025) | Proves, layer by layer, that a trained model's answer was computed correctly, without revealing the input or the model. The proof can be checked on Ethereum. | It covers *using* a model, not training it, so it would add to our scoring and not replace it. |

**Related work here:** [an untrained copy passes the audit, DevNet #442](https://github.com/InfiniteZeroFoundation/DevNet/issues/442)

## Everyone gets the same answer

Aggregators must produce identical files, or honest ones could be penalized.

| Paper | In plain words | Why it matters to us |
| :--- | :--- | :--- |
| [Optimistic Verifiable Training](https://arxiv.org/abs/2403.09603) (2024) | Computes at higher precision and controls the rounding, so different graphics cards agree exactly. | The method to test for our averaging step. |
| [Verde](https://arxiv.org/abs/2502.19405) (2025) | Settles a dispute by re-running only the one step in question. | Could make our disputes much cheaper than redoing a whole batch. |
| [Proof-of-Learning is Currently More Broken Than You Think](https://arxiv.org/abs/2208.03567) (2022) | Attempts to prove that someone really did the training can be faked. | Supports judging the *result* instead of the effort. |

**Related work here:** [determinism probe, DevNet #430](https://github.com/InfiniteZeroFoundation/DevNet/pull/430)

## Slow and missing devices

| Paper | In plain words | Why it matters to us |
| :--- | :--- | :--- |
| [Federated Learning with Buffered Asynchronous Aggregation](https://arxiv.org/abs/2106.06639) (2022) | Waiting for everyone stops paying off beyond a few hundred devices at once. Collect updates in a buffer instead. | Our rounds open and close for everyone at once. This is one way to relax that. |
| [Semi-asynchronous Federated Learning in Flower](https://arxiv.org/abs/2606.24230) (2026) | Moves on once enough devices finish. It beat waiting when some were slow, in simulation. | A practical middle step, built in open-source code. |
| [On the Convergence of FedAvg on Non-IID Data](https://arxiv.org/abs/1907.02189) (2020) | Averaging still gets there when everyone's data is different, but more slowly. | Real homes and farms are never alike. |
| [MultiConfederated Learning](https://arxiv.org/abs/2404.13421) (2024) | Trains several models side by side and lets each learner pick which to join, instead of forcing one average on everyone. Simulated with 38 learners on small image datasets; bad actors are not covered. | An option if one shared model fits some groups badly. Each extra model would also need checking. |
| [Device-Tier Heterogeneity in Federated Health-Risk Scoring](https://arxiv.org/abs/2611.35495) (2026) | On public health survey data (n ≈ 9,360) and a consumer CPU, training only on features every device shares lost 15.6 AUROC points; averaging each weight over only the devices that observe that feature recovered 13.9 points and converged in 2 rounds instead of 26. | Real devices differ in what they can measure, not just how fast they are; also shows how per-tier contribution maps to a simple reward ladder. |

**Related work here:** [a round that can't finish gets stuck, DevNet #222](https://github.com/InfiniteZeroFoundation/DevNet/issues/222) and [#440](https://github.com/InfiniteZeroFoundation/DevNet/issues/440)

## Fairness and incentives

| Paper | In plain words | Why it matters to us |
| :--- | :--- | :--- |
| [Mechanisms that Incentivize Data Sharing in Federated Learning](https://arxiv.org/abs/2207.04557) (2022) | People are tempted to take the model and give little. Giving better models to those who contribute more fixes that, with no money involved. | A way to make taking part worthwhile without paying for it. |
| [A Principled Approach to Data Valuation for Federated Learning](https://arxiv.org/abs/2009.06192) (2020) | A fair way to work out how much each contribution was worth. | Relevant to enterprise use, where a price is needed. |
| [Threshold KNN-Shapley](https://arxiv.org/abs/2308.15709) (2023) | A faster and more private way to value data. | Shows that valuing data and protecting it can go together. |
| [FL-Incentivizer](https://doi.org/10.1109/ACCESS.2023.3235484) (2023) | Smart contracts pay participating devices with ERC-20 tokens and turn the resulting global model into a tradeable ERC-721 NFT, evaluated qualitatively on a single-round prototype. | An early on-chain pattern for rewarding trainers and representing model ownership, though it doesn't score update quality. |
| [FL-MAB](https://doi.org/10.1145/3477314.3507050) (2022) | A smart contract runs an auction to choose devices by computing power, network and data quality, then pays each by its Shapley value, a measure of how much it added. | Shows selection and payment in one contract. We stay open to anyone instead of choosing devices by auction. |
| [DP-Shapley](https://doi.org/10.1109/dapps69803.2026.00017) (2026) | Exact Shapley values cost too much to work out on a blockchain, so it compares five ways to estimate them on a fixed budget. Stratified sampling (splitting the options into groups and drawing from each, without repeats) kept the ranking most reliably. "DP" here means deterministic-practical, not differential privacy. | A candidate to test against the random orderings in our contribution scoring. It also relies on secure hardware, which our design does not require. |
| [ShaRP-FL](https://neurips.cc/virtual/2026/179504) (2026) | Devices share the work of measuring each other's contribution, each using its own test data. Those who contribute more earn more and get stronger privacy noise. Tested on small image datasets. | Links reward to privacy, which we treat separately. Devices there score one another; we keep checking as a separate, staked role. |

## AI agents

| Paper | In plain words | Why it matters to us |
| :--- | :--- | :--- |
| [Retrieval-Augmented LLM Agents: Learning to Learn from Experience](https://arxiv.org/abs/2603.18272) (2026) | Studies training agents to make use of their own past experience. | That experience is often private, which is where learning in place could help. |
| [Identity Management for Agentic AI](https://arxiv.org/abs/2510.25819) (2025) | How an agent can show who it acts for and what it may do. | We need an answer before agents can take part. |

## Who else is building

Others share computing power, models or data. Infinitezero shares learning: the data stays, the model travels, and what it learned is checked in the open. The white paper covers this in section 3.

**Learning from data where it lives**

| Project | What it does | How we differ |
| :--- | :--- | :--- |
| [FLock](https://arxiv.org/abs/2211.04344) | Federated learning on a blockchain. Everyone stakes, and a random committee votes on the combined model. | The closest to us. Our Participants don't stake, checking is a separate role, and each update is scored *before* it is combined. |
| [BFLC](https://arxiv.org/abs/2004.00773) | Replaces the central server with a committee that checks updates. | Community managers approve devices. We are open to anyone, and checking is a separate role. |
| [Swarm Learning](https://doi.org/10.1038/s41586-021-03583-3) | Clinical models trained together over a permissioned blockchain. | Known institutions only. We are open to anyone. |
| [ST-BFL](https://doi.org/10.1109/ACCESS.2021.3128622) | Cross-silo federated learning on a blockchain using homomorphic encryption, aggregators, verifiers and smart contracts. In simulation it matched plain federated learning's accuracy at higher compute and communication cost. | Targets cross-silo setups with heavier encryption; we coordinate open participation and check updates by scoring them. |
| [FLchain](https://doi.org/10.23919/APNOMS.2019.8892848) | Edge-network blockchain architecture that uses separate channels per model, logs local updates on-chain and tracks the global model in a state trie. Evaluated qualitatively for provenance and auditability. | Stores local model parameters on the ledger itself; we keep model artifacts off-chain and coordinate rounds and checks on-chain. |

**Computing power, to train a model together**

| Project | What it does | How we differ |
| :--- | :--- | :--- |
| [Prime Intellect](https://arxiv.org/abs/2412.01152), [Nous Research](https://nousresearch.com/introducing-hermes-4-3/), [Pluralis](https://arxiv.org/abs/2607.13332), [Covenant](https://arxiv.org/abs/2603.08163) | Train large language models across the internet on contributed computers. | They train on public or gathered data. We send the model to private data. |
| [Gensyn](https://arxiv.org/abs/2502.19405), [0G](https://arxiv.org/abs/2506.21263), [Macrocosmos](https://arxiv.org/abs/2507.17766) | Methods for training across many machines, or for checking that it was done correctly. | A checker there can re-run the work. Nobody can re-run training on private data, so we score the result. |

**Other neighbors**

| Project | What it does | How we differ |
| :--- | :--- | :--- |
| [Akash](https://akash.network/docs/getting-started/what-is-akash/), [io.net](https://docs.io.net/docs/faq), [Render](https://know.rendernetwork.com/) | Computing power for rent. | They supply machines for any job. Our Participants train on their own devices. |
| [Bittensor](https://bittensor.com/whitepaper), [Allora](https://allora.network/allora-litepaper.pdf), [Fortytwo](https://arxiv.org/abs/2510.24801), [Sentient](https://arxiv.org/abs/2411.03887) | Rank, combine or protect the output of models. | Here many people improve one model together. |
| [Vana](https://vana.org/posts/vana-whitepaper), [Sahara AI](https://saharaai.com/learn/litepaper) | Pool or license data for AI. | We send the model to the data. Raw data is not pooled or handed over. |
| [Ocean Protocol](https://oceanprotocol.com/learn/compute-to-data), [OpenMined](https://openmined.org) | Let approved work run on private data that stays with its owner. | Many owners train one model together, and every update is scored. |
| [Phala](https://docs.phala.network/phala-cloud/confidential-ai/overview), [Nillion](https://docs.nillion.com/blind-computer/build/llms/overview) | Run AI inside protected hardware. | We take the model to the data's own device. |
| [Flower](https://arxiv.org/abs/2007.14390), [NVIDIA FLARE](https://arxiv.org/abs/2210.13291), [FedML](https://arxiv.org/abs/2007.13518) | Open-source software for federated learning. | An organization uses these tools to run its own group. We are an open network. |
| [Solid](https://solidproject.org) | An open standard for keeping personal data in your own "pod". | A natural home for the data our network would learn from. |

The list isn't complete, and many of these could work together with Infinitezero. If we've missed or misdescribed a project, please open a pull request.

For the bigger picture, see the Decentralization Research Center's report, [Alternatives to Concentrated AI](https://thedrcenter.org/research/alternatives-to-concentrated-ai) (October 2026), based on 36 interviews with people building and studying these systems.

## Add a paper

Found something good? Open a pull request that adds a row, with a link, one plain sentence on what it found and one on why it matters to us. Please read at least the abstract first, and say so if a result comes only from simulation.
