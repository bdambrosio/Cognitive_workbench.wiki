Reasoning needs a working memory. Cognitive Scientists have lots of elaborate models of working memory that have influenced the design of LLM cognitive agents, but I get confused trying to understand how they all fit together. So.
 - Cognitive workbench implements (currently) 4 *layers* at which it can work with memory.
 - Base layer: pieces of text, called Notes, and sets of these, called Collections. These come with basic CRUD and set-theoretic operations like *create-note*, *create-collection*, add (Note or Collection to Collection), remove (Note from Collection), union, set-difference, intersection, is-empty, size, etc. These primitives operate structurally on the Notes and Collections, they do not operate on Note *content* (well, trivially is-empty and size do)
 - 
 