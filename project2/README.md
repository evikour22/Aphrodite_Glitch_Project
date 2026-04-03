## Glitch Generator
Based on the previous analysis, the next step is to develop a **glitch generator**.

Instead of generating isolated glitches, the idea is to simulate:
- Different glitch classes  
- Their typical shapes and frequency characteristics  
- Their behavior over time (e.g. repetition, clustering, randomness)  

This means the generator should be able to reproduce not just *what a glitch looks like*, but also *how glitches appear in sequence*.

Possible approaches include:
- Statistical/parametric modeling based on extracted distributions  
- Machine learning generative models (e.g. VAE, GAN, diffusion models)  
- Time-series modeling techniques  

Such a tool can later be used for:
- Testing detection pipelines  
- Injecting realistic noise into data  
- Improving robustness of ML models  

**Goal:** Create a realistic and behavior-aware glitch simulation framework  
