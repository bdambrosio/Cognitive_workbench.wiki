## SGLang and incremental planning

### much of the following is probably wrong or at best a gross oversimplification of SGLang, my apologies

an SGLang (sgl) @function decorator in front of a python def declares it to contain a special object, an SGLang <state>. 
 - the bad news is you can only do this in the same python app that launched the sgl runtime you want to use.
 - the good news is this allows you to add a few tokens, run forward (gen), run some python code, add a few more tokens, etc!
 - So? I can do that in any chat model, right?
 - No! in an sgl function this does nothing else at each step! No retransmittal of the entire context prefix, no retokenization, no resending of all those tokens back to re-initialize context, etc etc.
 - So? doesn't KV caching take care of that? Well, some of it maybe, but not all of it. And if you have a 15k token prefix (e.g. your planning language spec) and all you want to do is a few tokens of next-step reasoning, the cost of sending those 15k tokens into the engine so it can lookup the KV cache entries is prohibitive. A typical internal reasoning 'step' (ie, single tool use) in Cognitive Workbench can involve 6 such gen calls - so 6 such token prefix re-ingests per reasoning step * ~ 10 reasoning steps = 900k tokens!

The Cognitive Workbench incremental planner is at its core a basic React loop over a set of primitives and tools, which in turn operate over a simple data model [[Data Model]].
 - tools can be complex, as can be their descriptions. the incremental planner starts with a simple list of all available tools, and imports details about specific tools as needed into the current reasoning context (sgl state)

