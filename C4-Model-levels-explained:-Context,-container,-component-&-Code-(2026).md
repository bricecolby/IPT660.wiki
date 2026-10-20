Resource: “C4 Model levels explained: Context, container, component & Code (2026)” by Visual C4 architecture Team. 10-31-24 c4-panel-blog-slamer59s-projects.vercel.app/blog/4-cluster-understanding-c4-model-levels 
What it's about: This explains the C4. It has images for examples. 
Common mistakes:
•	Boundary level confusion
•	Context diagram
o	Showing technology in context diagrams. Correct: name the system by what it does not how it is built.
o	Omitting actors. Correct: include humans. 
•	Container
o	Showing internal code classes. Correct: ask if this runs on its own
o	Forgetting queues. Correct: include every unit: database, caches, storage, message broker, 3rd party that containers talk to.
•	Component
o	Drawing diagrams for trivial containers
o	Mixing levels. Correct: only 1 level per component diagram.
•	Code
o	Handmade – become outdated quickly. Correct: auto-generate code diagrams.
My Takeaway: I got a good list of what should be in a container diagram. This is what I was seeking. Now I need to rework my container diagram.
The 4th diagram is optional.
Questions I have: Do I have everything I’m supposed to have in my container diagram?
