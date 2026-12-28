# Infinitezero Papers

**Decentralized intelligence: training AI where the data lives**

Infinitezero is an open network for training AI. The model travels to the data, learns there, and brings back only what it learned. The raw data stays where it is.

<table>
<tr>
<td width="50%" align="center" valign="top">
<a href="Infinitezero-Litepaper.pdf"><img src="assets/litepaper-cover.jpg" width="270" alt="Cover of the Infinitezero litepaper"></a>
<h3><a href="Infinitezero-Litepaper.pdf">Litepaper</a></h3>
<b>Start here.</b> The idea in pictures and plain words.<br>
<sub>6 pages · December 2026</sub>
</td>
<td width="50%" align="center" valign="top">
<a href="Infinitezero-Whitepaper.pdf"><img src="assets/whitepaper-cover.jpg" width="270" alt="Cover of the Infinitezero white paper"></a>
<h3><a href="Infinitezero-Whitepaper.pdf">White paper</a></h3>
<b>The full design.</b> Protocol, threat model and references.<br>
<sub>39 pages · December 2026</sub>
</td>
</tr>
</table>

## One training round

<p align="center"><img src="assets/one-round.png" width="900" alt="Six steps: someone brings a model; it travels to the data; it learns at home; only the update leaves; auditors check it; aggregators combine it into a better model and the next round begins."></p>

## What's in the white paper

| If you want to know | Read |
| :--- | :--- |
| The problem, and why data stays put | Sections 1 and 2 |
| How it differs from other decentralized AI projects | Section 3, Tables 1 and 2 |
| How a round runs, step by step | Sections 4 and 5 |
| What could go wrong, and the defenses | Section 6, Table 3 |
| Where it sits, what it trains and where it could be used | Section 7, Figure 4 |
| Staking, how decisions are made, and how far data travels | Section 8, Table 7, Figure 5 |
| What is still unsolved, and what test networks should measure | Section 9, Table 8 |

<details>
<summary><b>Read the abstract</b></summary>
<br>

AI runs on data, yet much of the world's most valuable data sits at the edges, often idle: on phones and laptops, in vehicles and home devices, and in the systems of small firms, farms, schools and clinics. Learning from it usually means sweeping it into a few large data centers, which leaves most of it out and leaves the resulting AI in few hands. Infinitezero Network is designed as a background layer for shared learning, open to build on in the way the web is. It is meant to sit behind apps and services, out of sight: many small contributions, made where the data already is, together improve open-source AI models that anyone can use.

It uses three elements:

1. decentralized data stores, this paper's name for the many places where data already lives, so that it stays with its owners;
2. a scalable federated learning protocol implemented on a public blockchain for decentralized AI training, in which the model travels to the data and only model parameter updates are shared; and
3. a trustless mechanism, meaning one where work is checked instead of taken on trust, that audits every contribution and pays the independent Validators who check and combine the work.

The aim is to avoid a central gatekeeper: a single company or institution that decides who may take part and who benefits. Data is used only if its holder agrees, and training follows open rules that anyone can inspect. In this way Infinitezero opens access to, and contribution toward, AI training resources, so that AI can improve quietly in the background, for everyone, with no single owner.

</details>

<details>
<summary><b>Cite the white paper</b></summary>
<br>

```bibtex
@misc{nash2026infinitezero,
  title  = {Infinitezero Network. Decentralized intelligence: training AI where the data lives},
  author = {Nash, Abraham},
  year   = {2026},
  month  = dec,
  url    = {https://github.com/InfiniteZeroFoundation/White-Paper}
}
```

</details>

## Go further

- **[Research](RESEARCH.md)**: the reading list behind the paper, in plain words
- **[Website](https://infinitezero.network)**
- **[DevNet](https://github.com/InfiniteZeroFoundation/DevNet)**: the code, and [how the network works today](https://github.com/InfiniteZeroFoundation/DevNet/tree/develop/Documentation)
- **[Protocol proposals (IZPs)](https://github.com/InfiniteZeroFoundation/IZPs)**: how changes are proposed and agreed

Questions: hello@infinitezero.network

## Archive

**[Decentralized Intelligence Network (DIN)](archive/Decentralized%20Intelligence%20Network%20%28DIN%29.pdf)**, the original white paper

📄 [Read the PDF](archive/Decentralized%20Intelligence%20Network%20%28DIN%29.pdf) (23 pages) · [Read it on arXiv](https://arxiv.org/abs/2407.02461) (first published 2024)

Abraham Nash wrote it as a PhD student in the Department of Computer Science, University of Oxford. The project has since been renamed from DIN to Infinitezero, and the white paper above is now the description of the design.

---

<sub>These papers describe the design of the protocol, which may change. They are not an offer of any token, or financial or legal advice. Please read the notice on page 2 of the white paper.</sub>
