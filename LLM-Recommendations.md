SGLang can be quite frustrating if, like me, you don't have enough GPU Ram and are always looking for a better quantized model.
Most Qwen3, for example, *won't* run in FP8 or nv..4, something about kernel dimension mismatch (Yeah, I've tried patches, triton, ... ideas welcome. Probably just have to wait for SGLang update. Maybe next month...)

- My go to is Qwen/Qwen3-30B-A3B-Instruct-2507
- Qwen/Qwen3-Coder-30B-A3B-Instruct had been my goto, but it is substantially slower than Instruct. 
- Most FP8 quants of most models won't run. 
- Somewhat to my surprise, just discovered all the following run and score >= 0.90 on high_school_physics mmlu_eval
    - Qwen/Qwen3-4B-Instruct-2507 reasons well!
    - Qwen/Qwen3-VL-8B-Instruct reasons well.
    - Qwen/Qwen3-8B reasons well
    - Qwen/Qwen3-VL-2B-Instruct - reasons well, *Blazing fast!*
    - Qwen/Qwen2.5-14B-Instruct is a second choice, scores lower on mmlu, but does run, and would pbly run in 4 bit AWQ. 

Most smaller models can't follow the large complex plan language spec. 

Most 28B or larger coder models (figures a coder could follow a language spec, right?) I can't get to run in SGLang on my RTX6000 pro (Blackwell) - the card is *Not* well supported yet in SGLang. Another issue is SGLang assumes the wrong size for shared-memory on this card.

You may need to play with --attention-backend. e.g., I just updated sglang, and now I need --attention-backend flashinfer. Yesterday I didn't. Hmm 

Sigh. 