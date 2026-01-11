ScienceWorld is a playground for RL agents (or at least those willing to explore, since information is minimal).

**Standard 'world' disclaimer: Worlds are intended to drive platform research, not as useful places in themselves. As such they are bare skeletons to find where the platform breaks, or as challenges for tool construction. Don't expect this one to do anything useful **

**Change 12/25/2025** .yaml files now define worlds, and all saved data is local to science world now

Jill-Waterplant will initialize ScienceWorld. You can then give her a goal.
*Very* experimental, usually will fail. Can also go off on a tangent unless you explicitly add to the goal: 
- Do not use search-web. 
- Do not use semantic-scholar

Downstream experiments will be to add to goal instructions to write what she learned to a note and put it in a 'scienceworld' collection, to see if she can use that to improve performance. 

As I said, early experiment, expect major changes to existing code.