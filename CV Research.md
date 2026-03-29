### Agentic IR

AN INTELLIGENT AGENTIC SYSTEM FOR COMPLEX IMAGE RESTORATION PROBLEMS
https://arxiv.org/pdf/2410.17809
https://github.com/Kaiwen-Zhu/AgenticIR/tree/main

> too many downloads to just try agentic framework
> #todo it later
#### Ideas
1.  same framework new task
2. new tools
3. Memory -> DSPY
---

### PaperBanana
#google #tried 
https://arxiv.org/pdf/2601.23265
https://github.com/dwzhu-pku/PaperBanana
very very slow
- it reference 10 images (so maybe decrease it)
- also min quality 2k (can decrease it)
I am just afraid it will take such money and time to test

#### Results
<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px;">
  <img src="Pasted image 20260308235936.png" style="width: 100%;" />
  <img src="Pasted image 20260309000004.png" style="width: 100%;" />
  <img src="Pasted image 20260309000024.png" style="width: 100%;" />
  <img src="Pasted image 20260309000036.png" style="width: 100%;" />
  <img src="Pasted image 20260309000046.png" style="width: 100%;" />
</div>
#### My Suggestions
1. try to optimize models and try different small or local VLMs
   create new results using different reasoning models and VLMs
   it solve my fear of price (bonus PR on Github)
2. optimize rag to not have retreive TOP 10 Similar Results 
3. enhancing arabic diagrams by introduce more arabic examples (any multi lingual) or by some prompt engineering

#### Paper Suggestions on What we Can do?
##### 1. instead of output  Image - output editable types (eg., Vector, SVG, Python-PPTX or Code)
- most papers use vectorized images to make it (editable, infinite scale)
* **first solution:** implement model to output Vector (فاكس) (وقت طويل)
* **second solution:** after Gemini Pro output raster image (convert it into vector) using (OCR and SAM3 to segment and reconstruct elements)
##### 2. Visual Diversity of Output (prompt  engineering)
define prompt templates foreach multiple styles
==But how we can evaluate results?? ==

#####  3. Fine-Grained errors (misaligned start/end points or incorrect arrow directions.)
* *notice:* critic model should fix it but it didn't observe it correctly
* we can fine-tune a specialized, lightweight critic model specifically for connectivity and arrow detection
* فاكس risky
##### 4. Advanced Evaluation Metrics
instead of **VLM as judge** using other  metrics to evaluate output
suggested metrics (Structured/Rubric)
#TODO: talk more about metrics
##### 5. implement Human in the loop
very easy just add a new node to wait for human input between planner node and critic loop
(actually can skip critic if human enough IDK which is UX better) 
##### 6. Apply it on new areas like UI/UX design, patent drafting, or industrial schematics
very easy just need to search or scrape other data
main fear still exist

---
### AGUVIS
fully opensource
https://arxiv.org/pdf/2412.04454
https://github.com/xlang-ai/aguvis
models size for 7B model 14.89 GB there's quantized version with just 4.6 GB
