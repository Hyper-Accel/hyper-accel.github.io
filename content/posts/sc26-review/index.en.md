---
date: '2026-11-30T10:00:00+09:00'
title: "SC26 Field Report: Questions About the LPU from the HPC Floor"
authors: ["Ryeowook Ko"]
tags: ["conference", "SC26", "Supercomputing", "report", "LPU", "BERTHA"]
categories: ["Conference Reports"]
summary: "A field report from SC26, where HyperAccel exhibited with a booth. It covers the show floor, our talk and live demo, and the questions visitors asked about BERTHA, along with our answers."
description: "A report from SC26 (Supercomputing 2026). It sums up the questions HPC and AI infrastructure professionals asked about the LPU BERTHA at the HyperAccel booth, covering memory, on-premises deployment, multi-chip scaling, software, and supply, and how HyperAccel answers them."
keywords: ["SC26", "Supercomputing 2026", "HPC", "LPU", "BERTHA", "AI inference", "Legato"]
cover:
  image: "images/sc26-cover.webp"
  alt: "The HyperAccel booth in the Korea Pavilion on the SC26 show floor"
  relative: true
comments: true
---

Hello, I'm Ryeowook Ko, a compiler engineer at HyperAccel.

LLM inference is no longer a new topic. In 2026 the question is not "Can we run it?" but "How much can we run, how cheaply, and for how long?" As agents call tools and move through long contexts, the number of tokens a single task consumes has grown sharply. The center of gravity in AI infrastructure is shifting from training to inference, and data centers that try to grow now hit the limits of power and cooling before they run short of chips.

High-performance computing (HPC) is no different. Research institutes and universities that have long run scientific simulations on supercomputers now need to run LLM inference as an always-on service right next to them. Public institutions that cannot send data outside want to run models inside their own facilities. How many tokens you can get out of a fixed budget of power, cooling, and money, in other words tokens per watt and per dollar, has become the yardstick for choosing infrastructure.

**SC26 (Supercomputing 2026)**, held in Chicago last November, was a chance to see this shift up close. The slogan of this flagship HPC event was "HPC Unites," and across the show floor we could see HPC and AI infrastructure coming together.

HyperAccel took part in the event with a booth. Over three days of conversations with visitors, we heard firsthand what people in HPC expect from an AI inference chip. This post shares what we saw and learned while running the booth.

**💡 This post is for you if you:**

- Want to know the trends at HPC events like SC
- Want to know what people evaluating AI inference infrastructure actually ask
- Are curious about the memory, performance, and software support of the LPU BERTHA

## About SC26

{{< pair >}}
![The McCormick Place lobby with the SC26 logo and the 'HPC Unites' slogan](images/sc26-venue.webp "McCormick Place in Chicago, home of SC26")
![The HyperAccel booth among the Korea Pavilion booths under the 'AI Semiconductor Korea' banner](images/sc26-korea-pavilion.webp "The Korea Pavilion and the HyperAccel booth")
{{< /pair >}}

SC (the International Conference for High Performance Computing, Networking, Storage, and Analysis) is the leading HPC conference and exhibition, held in the US every November; the TOP500 list of supercomputers is announced alongside it. This year's SC26 took place at McCormick Place in Chicago from November 15 to 20, a large event that drew close to 24,000 attendees and 595 companies and organizations from 28 countries. Workshops and tutorials ran on the 15th, 16th, and 20th, and the exhibition ran for three days, from the 17th to the 19th.

### HyperAccel at SC26: The Korea Pavilion

HyperAccel exhibited at SC26 as part of the Korea Pavilion, at booth 1411 in McCormick Place West. The Korea Pavilion also included SEMIFIVE, FADU, XCENA, KOOLMICRO, and SUPERGATE.

## The Show Floor

{{< pair >}}
![An SC26 show floor aisle lined with company booths and attendees passing by](images/sc26-hall-1.webp "The SC26 show floor")
![Attendees gathered in a high-ceilinged McCormick Place exhibit hall](images/sc26-hall-2.webp "Booths showing servers and racks")
{{< /pair >}}

The exhibition was split into a main hall and a sub hall. Big tech companies such as NVIDIA, Intel, AMD, Google Cloud, and Microsoft set up large booths to show their latest hardware. Many went beyond a single chip or card and showed entire systems at the server and rack level. NVIDIA also announced at the show that it will ship rack-scale systems built on its Vera CPU for HPC in early 2027. It was a scene typical of an HPC event, where the focus is the system rather than the chip.

The biggest change from SC24 two years ago was quantum computing. This year 59 exhibitors featured quantum technology, up from 7 at SC22. Quantum computing companies such as IQM brought life-size models, and the Dell booth showed a rack-mounted quantum computer running in the same rack as conventional servers. Quantum computers we had only heard about were right there on the show floor.

There were still plenty of cooling vendors. But the mood was different from SC24, where full liquid cooling took center stage. Liquid cooling now seemed less like a new technology and more like a given for large AI systems, and cooling no longer felt like the main act.

That spot was taken by agentic AI. NVIDIA presented agents as a new kind of actor that carries out scientific research. Talks, BoF (Birds of a Feather) sessions, and meetups across the event focused on how to run agent workloads efficiently. One BoF brought together university and public HPC centers to discuss how to operate inference services and agents. Much of that discussion centered on serving open models on existing GPUs and how to bill users for it, and the Swiss National Supercomputing Centre (CSCS) presented its work letting agents operate supercomputers through MCP (Model Context Protocol). Ways to handle agents were being actively discussed at every layer: infrastructure, hardware, and software.

The attendees were just as varied. Students, infrastructure managers at universities and public institutions, data center and infrastructure providers from around the world, and engineers from semiconductor companies all came together to talk. We cover the questions they brought to the HyperAccel booth later in this post.

## HyperAccel at SC26: A Talk and a Live Demo

### 1. CFO Talk: Redrawing AI Infrastructure Around Token Efficiency

{{< pair >}}
![HyperAccel's CFO presenting on the Backend.AI booth stage with a HyperAccel software stack slide](images/sc26-cfo-talk-stack.webp "HyperAccel's CFO presenting at the Lablup booth")
![A talk slide introducing the remote live demo of LLM inference running on servers in Korea](images/sc26-cfo-talk-demo.webp "The remote live demo shown during the talk")
{{< /pair >}}

On November 18, the second day of the exhibition, HyperAccel CFO Joonyeon Kim took the booth-talk stage at the Lablup (Backend.AI) booth (#4630) and spoke on "Redefining AI Infrastructure Through Token Efficiency." Over three days, Lablup hosted a series of 15-minute talks from AI infrastructure companies and organizations at its booth, and HyperAccel was one of them.

The message was the talk's subtitle: "More Tokens. Less Power. Lower Cost." As inference becomes the center of AI computing, power has become what holds data centers back, so the yardstick for infrastructure should be tokens per watt and per dollar. HyperAccel's LPU uses LPDDR5X instead of HBM to deliver large memory capacity and high inference efficiency within 250W, and in internal benchmarks it produced up to 3.7x more tokens per watt and per dollar than a current GPU server.

BERTHA is a PCIe card that plugs into standard servers, and with an OpenAI-compatible API and vLLM, existing services can move over as they are. HyperAccel is also working with Lablup to run LPU and GPU workloads side by side on one platform in Backend.AI. The talk closed with a live inference demo from BERTHA servers running in Korea and a call for partners among server, cloud, and AI infrastructure companies.

🎬 [To be added: link to the CFO talk and interview video]

### 2. BERTHA Live Demo: Real-Time Inference in Front of Visitors

{{< pair >}}
![A demo server fitted with several blue BERTHA PCIe cards, next to a BERTHA chip display](images/sc26-bertha-server.webp "A server with eight BERTHA cards")
![A BERTHA PCIe card displayed on an acrylic stand](images/sc26-bertha-card.webp "A BERTHA PCIe card on display at the booth")
{{< /pair >}}

At the HyperAccel booth (#1411) in the Korea Pavilion, we showed an LPU server fitted with eight BERTHA cards. The live demo ran LLM inference on BERTHA servers that are in actual operation.

The demo cycled through several models on BERTHA. With Qwen3-8B as the main model, it generated answers in real time to questions visitors typed in, while the screen showed tokens per second (TPS), time to first token (TTFT), and time per output token (TPOT). Alongside a chat demo handling one conversation, we also showed batch inference processing 64 requests at once in real time. Visitors were especially interested to see performance hold up under the conditions of a real service, where many users make requests at the same time.

{{< pair >}}
![Visitors listening to an explanation at the HyperAccel booth desk](images/sc26-booth-visitors.webp "Visitors at the booth")
![A HyperAccel engineer showing the demo on a booth laptop while talking with a visitor](images/sc26-booth-demo.webp "Walking a visitor through the demo")
{{< /pair >}}

Many visitors came by the booth over the three days. They came from around 15 countries: the host country, the US, and neighboring Canada, as well as Korea, Japan, the UK, and South America. Their organizations varied just as widely, from public research institutes that run supercomputing infrastructure to AI cloud companies, telecom operators, university labs, server, cooling, and component vendors, edge AI companies, and tech media. Some visitors were seriously evaluating purchasing and deploying BERTHA, and we agreed to continue the conversation with several companies.

## AI Chip Trends Seen Through Booth Questions

Looking back at three days of booth questions, the same concerns came up again and again, regardless of industry. The shared interests behind the questions were more interesting than any single question.

### 1. A Focus on Memory Capacity

The questions we heard most were "How much memory does the board have in total?" and "How large a model can it hold?" Almost every visitor, whatever their industry, asked this before asking about performance numbers.

Behind these questions was the growing range of model sizes. The models visitors use ranged from large models with hundreds of billions of parameters to small ones, and visitors started by working out how many chips they would need to run their model. Even if a single chip computes quickly, a model that must be split across chips needs many of them, and servers and costs rise accordingly. One server manufacturer asked whether a server with 16 devices on PCIe would pay off, a question that also came from wanting to fit a large model in a single server.

Talk about agent workloads followed the same line. As agents call tools and handle long contexts, the tokens and memory a single task uses keep growing together. Some visitors asked how many concurrent requests a system could handle for a model of a given size. Because memory must hold not only the model weights but also the KV cache that builds up for each request, memory capacity translates directly into how many requests can be served at once.

### 2. Why People Look Beyond GPUs: Cost, Security, and On-Premises

"Most people would just use the latest NVIDIA GPUs. Do you think you can compete in this market?" We heard this from many visitors. Interestingly, visitors often raised the topic themselves. They were looking for an option other than GPUs on their own.

Their reasons varied. Universities and research institutes said GPUs are too expensive and draw too much power. Public and energy-sector institutions said security requires them to run LLMs in their own facilities (on-premises) rather than in an external cloud. A Korean public institution also told us it is considering running LLMs on-premises because it cannot send sensitive data outside.

In the end, the more an organization cares about security, the more it wants to run LLMs inside its own facilities instead of handing them to an external cloud. But on-premises infrastructure cannot add resources on demand the way a cloud can. It has to handle the inference it needs within the power and cooling it already has and a fixed budget. So for these organizations, a chip with high performance per watt and per dollar that fits straight into existing facilities matters more than the fastest chip. On-premises demand that started with security is changing how chips are chosen.

### 3. A Focus on Multi-Chip: How to Connect Chip to Chip

As expected at an HPC event, many questions were about multiple chips working together rather than the specs of one chip. Compared with AI infrastructure events, this was the clearest difference we felt at SC26.

Graduate students and corporate researchers working on interconnects came by especially often. They asked how chips communicate with each other inside a server, how fast peer-to-peer (P2P) communication between chips is, and whether chips can connect beyond a single server to others. Visits from companies that build PCIe boards and servers also stood out. They did more than ask about BERTHA; some turned the pitch around and proposed putting BERTHA into their own PCIe boards or servers. Fitting many cards into one system is their business.

In short, as models grow and the number of concurrent requests rises, less and less inference finishes on a single chip. Inference performance depends not only on the speed of one chip but on how efficiently many chips are connected and combined. The people who research chips and the people who build systems were all looking at what happens between chips.

### 4. Software Is the Barrier to Adoption

Even at an HPC event, visitors asked about software as much as hardware specs. As a compiler engineer, these were the questions I was happiest to hear.

The most common questions were which serving frameworks we support and how quickly we support the latest models. Companies with their own models, such as healthcare companies, most wanted to know whether they could run those models themselves. Many also asked to try it themselves. Several visitors wanted to run their own model through a remote PoC (Proof of Concept) before buying chips, and some wanted to build a workstation for personal use.

In the end, what mattered most to people who buy and use chips was how easily they could adopt a new chip while keeping their current services running. The starting point is not the chip but the serving framework they already use. It reminded me once again that a chip company cannot stop at hardware; it has to think all the way up to the top serving layer, such as vLLM and SGLang.

### 5. Beyond Design to the Supply Chain

As the last day of the exhibition approached, questions shifted from technology to supply. They were questions about what needs to be in place to actually bring chips in.

The topic that came up most was memory. For a chip with large memory capacity, many visitors asked whether enough memory could be secured on time. One company even proposed a partnership, offering to handle memory sourcing for us. Production readiness came up too. As a semiconductor distributor put it, "We would need production to be underway before we can work together. Have the production issues been resolved?" Many treated production as a precondition for working together. Some saw being a Korean company as an advantage, saying that having a semiconductor supply ecosystem, including memory and foundry, close at hand should help.

In the end, visitors' interest did not stop at chip design; it extended to the entire semiconductor infrastructure that actually produces the chip. However good the architecture, if memory supply, production, or any part of the supply chain gets stuck, the chip never reaches the field. It brought home that semiconductors capable of handling the AI of the future can only come about when all of these processes work together on top of a good design.

## Introducing the LPU: HyperAccel's Answer to These Trends

HyperAccel answers these concerns with the LPU BERTHA. The [LPU Deep Dive](/posts/lpu-deep-dive/) post covers the LPU architecture in more detail.

### 1. Memory Capacity: 192GB per Card

BERTHA carries 192GB of LPDDR5X memory per card. This number drew the biggest reaction at the booth. A single card can hold models up to 70B, and several cards together can run even larger models.

Ample memory does more than hold the model. With room left after loading the model weights, it can hold the KV cache that builds up for each request, which raises the number of requests served at once. That is also what let us show batch inference processing 64 requests at once in the booth demo.

### 2. On-Premises: 250W That Fits Existing Facilities

BERTHA has a TDP of 250W per card. It runs comfortably on air cooling, so it can go straight into the data centers and research facilities you already operate, without adding equipment such as liquid cooling.

This matters for organizations that must run LLMs in their own facilities for security reasons. They can run inference services within the power and cooling they already have, without sending data outside. This is also the market HyperAccel is focused on: the many organizations that do not or cannot use the latest GPUs because of cost, power, or security.

### 3. Multi-Chip: Connecting Chips and Servers over Standard PCIe

BERTHA cards in a server communicate with each other over PCIe Gen5. Server-to-server communication is also supported, and we are implementing a range of modern parallelism techniques in software, including tensor parallelism (TP) and expert parallelism (EP). As models grow past one card or one server, they can scale out the same way.

BERTHA is a standard PCIe card, so it is not tied to any particular server vendor. It fits into systems from partners that build PCIe boards and servers, and we supply it both as cards and as servers.

### 4. Software: Keep Your Services, Change Only the Chip

HyperAccel develops a full software stack, from the hardware up to the serving framework. We support vLLM and SGLang as serving frameworks and provide an OpenAI-compatible API, so applications can move to BERTHA without code changes.

We can support a wide range of models built on the latest LLM architectures, and we aim for 0-day support, supporting new models on the day they are released. For organizations with their own models, there is Legato, HyperAccel's compiler stack. Legato is an eDSL (Embedded Domain-Specific Language) for the LPU that connects all the way up to vLLM, so users can run their own models on BERTHA themselves. We plan to release Legato as open source. The [Legato introduction post](/posts/what-is-legato/) covers it in detail.

## Closing Thoughts

SC26 was a place where we saw, again and again, what hardware needs in order to run agentic AI as a real service. Every question we received at the booth, about memory, power, connections between chips, software, and the supply chain, was part of working out that answer together.

HyperAccel will answer the questions we heard on the floor with its LPU technology, and will keep delivering efficient AI inference solutions to the global AI infrastructure market.

For questions about BERTHA's technical specifications or adopting LPU-based inference infrastructure, please contact us through the [HyperAccel official channel](https://hyperaccel.ai/contact/).

✉️ **Contact:** [contact@hyperaccel.ai](mailto:contact@hyperaccel.ai)  
🔗 **LinkedIn:** [HyperAccel](https://www.linkedin.com/company/hyperaccel)  
🌐 **Website:** [www.hyperaccel.ai](https://www.hyperaccel.ai)

---

## P.S.

### Join HyperAccel

HyperAccel develops the LPU, an AI chip for LLM inference, and BERTHA, a server built on it. We are looking for teammates to build everything from hardware to compilers and serving frameworks with us.

**Career Site**: [https://hyperaccel.career.greetinghr.com/en/guide](https://hyperaccel.career.greetinghr.com/en/guide)
