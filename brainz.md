Things to try:

- generate text
- generate text from examples given in the prompt ittself (?)
- suggest improvements to existing text
- change style of existing text (?)
- summarize text (perhaps down to only a few words)

[The surprising ease and effectiveness of AI in a loop](https://interconnected.org/home/2023/03/16/singularity)

[the dreaded first steps](https://twitter.com/thorstenball/status/1637064266095239168)

[Using GPT-4 to measure the passage of time in fiction](https://tedunderwood.com/2023/03/19/using-gpt-4-to-measure-the-passage-of-time-in-fiction/)

[ChatGPT is aware of today's date](https://ai.stackexchange.com/questions/39686/chatgpt-is-aware-of-todays-date)

> For ChatGPT 3, the current date is inserted into a long pre-prompt, along
> with instructions like "this is a conversation between an AI chatbot and a
> human" plus "be nice" and "be truthful", which are part of the attempts to
> frame the next-word-predicting engine at the core of ChatGPT as a chatbot.
> OpenAI confirm this approach in their general GPT documentation.

> Inherently, the core of ChatGPT - the GPT large language model - is not a
> chatbot. It has some resemblance conceptually to an image inpainting system —
> it predicts text that is likely, given preceding text.

[ChatGPT plugins](https://twitter.com/OpenAI/status/1638952876281335813). [hn](https://news.ycombinator.com/item?id=35277677). [comment](https://hachyderm.io/@mitchellh/110073950210671765). [lock-in](https://twitter.com/rickasaurus/status/1638572469282918400)

[talking to docs](https://twitter.com/dan_abramov/status/1638674605635239938)

>  i was wondering how much i am writing for humans and how much for the model

[The whole thing is parasitic on a substrate of solid technical writing](https://twitter.com/kevinbaker/status/1638974920074960896)

> In the long term, I think this is going to reshape technical writing and code documenting practices. People are going to write targeting LLMs and not just users.

[q: how do I use TLS here?](https://www.reddit.com/r/haskell/comments/11z50ks/comment/jdd5qcs/)

[glad I never learned X](https://twitter.com/dan_abramov/status/1639253192926978050)

[increasingly absurd](https://twitter.com/birchlse/status/1639258703961415680)

[non-native speakers](https://twitter.com/KrebsVerena/status/1638965122390450176)

[for learning](https://twitter.com/simonw/status/1639707628778692608)

["It's fine not to provide direct answers"](https://twitter.com/bgavran3/status/1639326236487843855)

[an explanation](https://news.ycombinator.com/item?id=35312969)

> The pre-trained model is stage 1 - it has seen everything, but it is wild. If you ask it "What is the capital of US?" it will reply "What is the capital of Canada?"...

> Stage 2 is task solving practice. We use 1000-2000 supervised datasets, formatted as prompt-input-output texts. They could be anything: translation, sentiment classification, question answering, etc. We also include prompt-code pairs. This teaches the model to solve tasks (it "hires" this ability from the model). Apparently training on code is essential, without it the model doesn't develop reasoning abilities.

> But still the model is not well behaved, it doesn't answer in a way we like. So in stage 3 it goes to human preference tuning (RLHF). This is based on human preferences between pairs of LLM answers. After RLHF it learns to behave and to abstain from certain topics.

> You need stage 1 for general knowledge, stage 2 for learning to execute prompts, stage 3 to make it behave.

[you can ask LLMs to critique their outputs](https://twitter.com/ericjang11/status/1639882111338573824)

[put some relevant information in the prompt](https://twitter.com/Ted_Underwood/status/1640366868975308801). [prompt pattern catalog](https://medium.com/@gravity7/towards-gpt-design-patterns-4df8f892cf38)

[An Introduction to Autoencoders](https://www.pinecone.io/learn/autoencoders/)

[good at helping with writing `jq` queries](https://twitter.com/jbrancha/status/1641461163203477506). [the coolest thing is the iteration](https://twitter.com/dan_abramov/status/1641190842080665604)

> and then I used that context to iterate.

[more ambitious](https://news.ycombinator.com/item?id=35382698)

[why not use a decompiler here?](https://twitter.com/moyix/status/1641951052202123264)

[compression](https://twitter.com/alicemazzy/status/1643607089128898561). [not compression, but summary](https://twitter.com/Ted_Underwood/status/1643837637793382400).

[the philosophy of deep learning YouTube list](https://www.youtube.com/watch?v=x10964w00zk&list=PLY_s7b9LrR8W-AGC95PU43oYlERY2IQAk)

[The Post-Human Desert](https://www.project-syndicate.org/commentary/ai-post-human-future-by-slavoj-zizek-2023-04)

[Yaml is streamable](https://twitter.com/goodside/status/1644416197868363779)

[describe and prompt](https://twitter.com/sureailabs/status/1644430593185181723)

[I wish GPT4 had never happened](https://news.ycombinator.com/item?id=35492730)

[sunk cost fallacy](https://twitter.com/IgorBrigadir/status/1644686372966395904)

[Parquet: more than just "Turbo CSV"](https://twitter.com/gunnarmorling/status/1645065940323762177)

[a complex prompt](https://twitter.com/vboykis/status/1645033601392680961)

[baby GPT](https://twitter.com/karpathy/status/1645115622517542913)

[ pushing you to come up with good variable/function names](https://twitter.com/threepointone/status/1645411361038450688)

[creating a database benchmarking project](https://twitter.com/simonw/status/1645981621244534784). [code interpreter alpha](https://twitter.com/simonw/status/1645959248629886978)

[bye abstraction](https://twitter.com/rakyll/status/1645987860460482561)

[the wrong level of abstraction](https://twitter.com/kelseyhightower/status/1646538701818986501)

>  consider using a template to abstract away the details, and only expose the decisions a human needs to make

[if you do it fast enough](https://twitter.com/DavidKPiano/status/1646533664874831872)    

[prompt injection is difficult to fix](https://twitter.com/simonw/status/1645915352734507010). [prompt injection](https://twitter.com/simonw/status/1646931087195791360)

[so, is there a trick?](https://twitter.com/katelelkins/status/1646129651243270144)

> 1) Focus on tasks where you are an expert & get GPT to help
> 2) Give the AI context
> 3) Give it step-by-step directions
> 4) Get an initial answer. Ask for changes and edits
    
[An example of LLM prompting for programming](https://martinfowler.com/articles/2023-chatgpt-xu-hao.html). [tweet](https://twitter.com/martinfowler/status/1646505842416525314)

[explore / exploit](https://twitter.com/headinthebox/status/1647087929821650946)

[the output of the output of optimization](https://twitter.com/rickyflows/status/1648294899211714560)

[grandma exploit](https://twitter.com/jjvincent/status/1648594881198039040). [what's the worst that can happen?](https://twitter.com/migueljogja/status/1648643829845860352)

[why RL](https://twitter.com/Ted_Underwood/status/1649801405731930112)

[unusable](https://twitter.com/lurker_tech/status/1649513550665355264)

[role switching](https://twitter.com/lcamtuf/status/1652136156207923200)

[copilot chat leaked prompt](https://news.ycombinator.com/item?id=35921375)

[bard and json](https://twitter.com/goodside/status/1657396491676164096)

[second pair of eyes](https://twitter.com/JoshDesignNz/status/1657687559651340288)

[The Silent (R)evolution of SAT](https://news.ycombinator.com/item?id=36079115)

[positional encoding in transformers](https://twitter.com/moultano/status/1664691765624840193)

[Chain-of-Thought Prompting](https://twitter.com/bohang_zhang/status/1664695084875501579)

[GPT best practices](https://platform.openai.com/docs/guides/gpt-best-practices/strategy-write-clear-instructions). [hn](https://platform.openai.com/docs/guides/gpt-best-practices/strategy-write-clear-instructions).

> Delimiters like triple quotation marks, XML tags, section titles, etc. can help demarcate sections of text to be treated differently.

> Tactic: Specify the desired length of the output

[self-distillation](https://twitter.com/revhowardarson/status/1667316201977188353)

[Function calling](https://openai.com/blog/function-calling-and-other-api-updates). [the new openAI function call interface is basically 'make your reply confirm to a provided algebraic data type'](https://twitter.com/disconcision/status/1669082221964058624)

[Illustrating Reinforcement Learning from Human Feedback (RLHF)](https://huggingface.co/blog/rlhf)

[textbooks are all you need](https://news.ycombinator.com/item?id=36413768)

[but so are markets](https://twitter.com/henryfarrell/status/1671547591262191618)

Things for which I found ChatGPT useful:

    - identifying a dumb React component syntax issue (not using a props
      object) which would be difficult to Google. 
    - nomenclature: what is the type of web proxy that is the main alternative to "intercepting proxies"? (did I get the correct response?)
    - trying to gauge the consensus between two alternatives, according to some criterium: "should we expect shorter compile times with package-by-layer or with package-by-feature". 

[staying ahead](https://news.ycombinator.com/item?id=36586248)

[always expanding](https://twitter.com/bildoperationen/status/1678691294242041856)

[overuse?](https://twitter.com/hot_girl_spring/status/1681556263526707200). [more](https://twitter.com/hrstmr98/status/1681571051619356673).

[ review fatigue](https://martinfowler.com/articles/exploring-gen-ai.html#in-line-assistance---when-is-it-more-useful). [tweet](https://twitter.com/martinfowler/status/1687132532989661184).

[catching up](https://twitter.com/simonw/status/1687117410984431616)

[isn't that awful](https://twitter.com/masa_morioka/status/1689668427328241664)

[copilot and remembering the details](https://twitter.com/Rich_Harris/status/1690535688582651904) 

[the use-cases that you don't want](https://twitter.com/ShriramKMurthi/status/1690640165486616577)

[How Is LLaMa.cpp Possible? ](https://news.ycombinator.com/item?id=37140013)

[don't ask them about themselves](https://twitter.com/random_walker/status/1692863292178301110)

[wealth concentration](https://news.ycombinator.com/item?id=37210953)

[Changing my relationship with GitHub Copilot ](https://news.ycombinator.com/item?id=37303357)

[Making deep learning go brrrr from first principles (2022)](https://news.ycombinator.com/item?id=37361711)

[OpenAI Cookbook](https://twitter.com/simonpfish/status/1705255275488551213)

[German Large Language Model Released](https://laion.ai/blog/leo-lm/). [hn](https://news.ycombinator.com/item?id=37699465).

[extract Latex code from image](https://twitter.com/rasbt/status/1709173115245170741)

[for writing tests](https://twitter.com/rakyll/status/1708937806859624523)

[veggies](https://twitter.com/sherjilozair/status/1708604719881765111)

[prompting techniques](https://twitter.com/_jasonwei/status/1712551642275655770)   

[ChatGPT’s system prompts](https://news.ycombinator.com/item?id=37879077). [tweet](https://twitter.com/browserdotsys/status/1713330387852648685).

[internet big](https://twitter.com/rao2z/status/1713173089947890043)

[embeddings](https://simonwillison.net/2023/Oct/23/embeddings/). [tweet](https://twitter.com/simonw/status/1716449601505657224). [hn](https://news.ycombinator.com/item?id=37985489)

[v0](https://news.ycombinator.com/item?id=37974743)

[the human name schema](https://twitter.com/patio11/status/1720481037002608922)

[under pressure](https://news.ycombinator.com/item?id=38136863)

[An Introduction to Transformers](https://arxiv.org/abs/2304.10557)

[New models and developer products announced at DevDay (2023)](https://openai.com/blog/new-models-and-developer-products-announced-at-devday). [HN](https://news.ycombinator.com/item?id=38166420)

[storing data for Assistant](https://twitter.com/simonw/status/1721991569577009489)

[so simple](https://twitter.com/quantian1/status/1723421715391270923)

[a survery of techniques](https://www.youtube.com/watch?v=ahnGLM-RC1Y)

[Catching up on the weird world of LLMs](https://www.youtube.com/watch?v=h8Jth_ijZyY)

[an use for it](https://twitter.com/peligrietzer/status/1725932982920229307)

[some papers](https://twitter.com/jxmnop/status/1725949517940294055)

[The architecture of today’s LLM applications](https://github.blog/2023-10-30-the-architecture-of-todays-llm-applications/)

[posting screenshots](https://twitter.com/garybernhardt/status/1727441786040373696)

[intro to LLMs](https://www.reddit.com/r/LocalLLaMA/comments/181wiqg/intro_to_large_language_models_andrew_karpathy/)

[synthetic data and distillation](https://twitter.com/moultano/status/1727813093697474678)

[Generative AI for Beginners (Microsoft)](https://news.ycombinator.com/item?id=38405823). [hn](https://news.ycombinator.com/item?id=38405823)

>  with chain of thought attention starts being applied to the user input in a fundamentally different way than it normally is

[what the bitter lesson says](https://twitter.com/davidad/status/1728165673786847607)

["chain of thought" is just some weird form of continuation semantics for code written in natural language](https://twitter.com/headinthebox/status/1725336551427883420) ??

[create structured (genealogical) data using unstructured text](https://twitter.com/kishau/status/1728220318031052948)

[What does x mean here?](https://twitter.com/s_r_constantin/status/1728783142578725199).

[the "more and more" pattern](https://twitter.com/moultano/status/1729242982589792459). [another example](https://twitter.com/TobiasJolly/status/1729061707925069928)

[understanding deep learning](https://news.ycombinator.com/item?id=38424939)

[How to tackle unreliability of coding assistants](https://news.ycombinator.com/item?id=38456726)

[Seamless: Meta's New Speech Models](https://news.ycombinator.com/item?id=38487359)

[wishper](https://twitter.com/emollick/status/1730653385206968418)

[the linguistic echo chambers of LLMs](https://lobste.rs/s/suk9dd/multifaceted_linguistic_echo_chambers)

[Lena](https://news.ycombinator.com/item?id=38538122)

[what quants do](https://twitter.com/macrocephalopod/status/1732385664153358474)

[llama 2](https://www.youtube.com/watch?v=NvTSfdeAbnU)

[LLMs make Programming Language Learning Curves Shallower](https://lobste.rs/s/67brng/llms_make_programming_language_learning)

[prompt engineering guide](https://platform.openai.com/docs/guides/prompt-engineering/prompt-engineering)

[Pushing ChatGPT's Structured Data Support To Its Limits](https://minimaxir.com/2023/12/chatgpt-structured-data/). [openai reference](https://platform.openai.com/docs/guides/function-calling)

> OpenAI introduced function calling last June, but what’s *really* the big feature is ChatGPT’s ability to output structured data in, even complex nested schema!

[code for code's sake](https://twitter.com/BHolmesDev/status/1739037983334867009)

[Macondo](https://twitter.com/GrantSlatton/status/1741149378516263243)

[Stuff we figured out about AI in 2023](https://simonwillison.net/2023/Dec/31/ai-in-2023/)

[LLMs and Programming in the first days of 2024](http://antirez.com/news/140). [hn](https://news.ycombinator.com/item?id=38840626)

[ReAct-style reasoning is essentially continuation semantics](https://twitter.com/headinthebox/status/1748579429234901248)

[agents](https://twitter.com/revhowardarson/status/1748799648343687301)

[curating, synthesizing, and organizing knowledge](https://twitter.com/vboykis/status/1748839726470066396)

[translation](https://twitter.com/kendrictonn/status/1752004719440994793)

[post-redirect-get](https://twitter.com/colin_fraser/status/1750289872420815087)

[Prompt Design and Engineering: Introduction and Advanced Methods](https://arxiv.org/abs/2401.14423). [tweet](https://twitter.com/xamat/status/1752565060864704789). [tweet](https://twitter.com/zswitten/status/1752700765380997591)

[a multilingual paradox](https://twitter.com/Dorialexander/status/1752817852006990050)

[ditching copilot](https://twitter.com/mariofusco/status/1753800199116406968)

[what do people use LLMs for](https://twitter.com/vboykis/status/1754225996973158461)

[just putting in more stuff](https://nostalgebraist.tumblr.com/post/741247180226052096/i-dont-think-youre-drawing-the-right-lesson-from)

[self-attention](https://twitter.com/mattecapu/status/1756999384338670067)  

[describing potential errors](https://twitter.com/patio11/status/1757426785837298055). [language translation](https://twitter.com/tallinzen/status/1757202478683013544).

[how a transformer works](https://twitter.com/revhowardarson/status/1757304946788274391)

[Memory and new controls for ChatGPT](https://openai.com/blog/memory-and-new-controls-for-chatgpt). [hn](https://news.ycombinator.com/item?id=39360724).

[Representation Engineering: Mistral-7B on Acid](https://news.ycombinator.com/item?id=39414532)

[Claude 3's system prompt](https://twitter.com/AmandaAskell/status/1765207842993434880)

[The GPT-4 barrier has finally been broken](https://simonwillison.net/2024/Mar/8/gpt-4-barrier/)

[Claude for vuln analysis](https://twitter.com/ShriramKMurthi/status/1766484834841436227)

[#Claude3 does function calling purely in "user space".](https://twitter.com/headinthebox/status/1769187308006527135).

[overparameterization](https://twitter.com/revhowardarson/status/1774221186232369611)

> the idea of overparameterization beating any sort of domain understanding is genuinely embittering 

[put the question last](https://twitter.com/emollick/status/1774255147960430931)

[inhuman errors](https://twitter.com/qntm/status/1773779967521780169)

[RAG vs. finetuning](https://twitter.com/jerryjliu0/status/1772677211545543094)

[how self-attention & multi-head attention in transformers work](https://twitter.com/DanAkarca/status/1772565907350372651)

[better crap is worse](https://twitter.com/Lucretiel/status/1772763504577028119)

[A Very Gentle Introduction to Large Language Models without the Hype](https://mark-riedl.medium.com/a-very-gentle-introduction-to-large-language-models-without-the-hype-5f67941fa59e)

[standard transformer architecture](https://twitter.com/Muhtasham9/status/1772469982485438485)

[training a model vs building a RAG system](https://twitter.com/simonw/status/1772273715851473337)

[Compile from withing ChatGPT](https://twitter.com/simonw/status/1771684378990522575)

["hard to overstate the impact of LoRas"](https://twitter.com/francoisfleuret/status/1770704814910898630).

[When will LLMs be able to interrupt or interject?](https://news.ycombinator.com/item?id=39659087)

[offering a tip](https://news.ycombinator.com/item?id=39495476)

[function calling support in Claude](https://twitter.com/simonw/status/1775981308856193354). [hn](https://news.ycombinator.com/item?id=39936048).

[tutorial on the self-attention mechanism used in transformers.](https://twitter.com/aprilkhademi/status/1776346652241977375)

[stream-of-search](https://twitter.com/headinthebox/status/1777387903666246028)

[Embeddings are a good starting point ](https://news.ycombinator.com/item?id=40067486)

[Weeknotes Apr 23 2024: Llama 3, AI for Data Journalism, llm-evals and datasette-secrets](https://simonwillison.net/2024/Apr/23/weeknotes/)

[A guidance language for controlling large language models](https://github.com/guidance-ai/guidance). [video](https://www.youtube.com/watch?v=4Wz61w5zbCk)

[tokenizer playground](https://twitter.com/simonw/status/1782862006095343757)

[ LMSYS Chatbot Arena Leaderboard](https://chat.lmsys.org/?leaderboard). [tweet](https://twitter.com/simonw/status/1782872174967287999).

[llama 3](https://llama.meta.com/llama3/). [github](https://github.com/meta-llama/llama3)

[hugging face](https://huggingface.co/). [llama on hf](https://huggingface.co/meta-llama).

[Getting access to Claude](https://docs.anthropic.com/claude/docs/getting-access-to-claude)

[Apple CoreNet](https://twitter.com/simonw/status/1782970554611593683). [HN](https://github.com/apple/corenet/blob/main/projects/openelm/README-pretraining.md). [hn](https://news.ycombinator.com/item?id=40139398).

[getting unstuck](https://twitter.com/GergelyOrosz/status/1783124079844770045)

[ollama](https://ollama.com/library/llama3). [llamafile](https://twitter.com/JustineTunney/status/1783318018317271241)

[the little book of deep learning](https://fleuret.org/francois/lbdl.html)

[Berkeley Function-Calling Leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html). [tweet](https://twitter.com/shishirpatil_/status/1783960177051627706). [tweet](https://twitter.com/HamelHusain/status/1783999121927598369).

[different uses](https://twitter.com/vboykis/status/1784279327250485595)

[pydantic all you need?](https://twitter.com/latentspacepod/status/1781400226793673137)

[code assistance](https://twitter.com/vboykis/status/1785028286017368289)

[ differentiable wonderland](https://www.sscardapane.it/alice-book). [arxiv](https://arxiv.org/abs/2404.17625).

[System prompts are adding unnecessary complexity, change my mind!](https://www.reddit.com/r/LocalLLaMA/comments/19dscer/system_prompts_are_adding_unnecessary_complexity/). [ChatGPT-System-Prompts](https://github.com/mustvlad/ChatGPT-System-Prompts).

[LoRA+](https://news.ycombinator.com/item?id=40188511)

[GPT-4o](https://news.ycombinator.com/item?id=40345775)

[GPUs Go Brrr](https://news.ycombinator.com/item?id=40337936)

[replaced](https://twitter.com/BlancaWrites/status/1790403709119414321)

[function calling vs. ReAct](https://x.com/headinthebox/status/1791575481709707653)

[golden gate claude](https://www.anthropic.com/news/golden-gate-claude). [twitter](https://x.com/i/bookmarks?post_id=1793844076972015733). [twitter](https://x.com/raphaelmilliere/status/1793832549472743551). [tweet](https://x.com/zswitten/status/1793748330796978589).

[power users](https://x.com/max_paperclips/status/1799462483163332773). [compile C code](https://x.com/simonw/status/1799465170198310961)

[tool calling prompts](https://x.com/lgrammel/status/1801213236081004809). [page](https://sdk.vercel.ai/docs/ai-sdk-core/tools-and-tool-calling#prompt-engineering-with-tools).

[A Systematic Survey of Prompting Techniques](https://arxiv.org/abs/2406.06608). [tweet](https://x.com/sophiamyang/status/1801340351447203917). [a prompt](https://x.com/teej_m/status/1801388306627969126).

[Claude 3.5 Sonnet](https://x.com/simonw/status/1803819993416466573). [for coding](https://x.com/AndyMasley/status/1803981639736869108).

[LLMs for financial applications](https://arxiv.org/abs/2406.11903).

[Every Way To Get Structured Output From LLMs](https://www.boundaryml.com/blog/structured-output-from-llms). ["declarative prompting"](https://www.iqvia.com/blogs/2024/04/prompt-and-proper-how-iqvia-is-using-declarative-llm). [some notes](https://methexis.substack.com/p/some-llm-framework-lessons). [lmql constraints](https://lmql.ai/docs/language/constraints.html).

[claude Sonnet](https://www.anthropic.com/news/claude-3-5-sonnet)

[Building search-based RAG using Claude, Datasette and Val Town ](https://lobste.rs/s/iyq4pf/building_search_based_rag_using_claude). [tweet](https://x.com/sh_reya/status/1804572296855830602). [rag](https://x.com/sh_reya/status/1804572296855830602).

[LLM101n: Let's build a Storyteller](https://github.com/karpathy/LLM101n?tab=readme-ov-file). [generative AI for beginners](https://github.com/microsoft/generative-ai-for-beginners/tree/main).

[using artifacts with Claude](https://x.com/emollick/status/1804928079048946157). [cot](https://arxiv.org/html/2401.04925v3). [moar claude](https://x.com/BHolmesDev/status/1804530759165702594).

- 1) Ask it to create a design document first, it serves a CoT function
- 2) Just talk to it and ask for improvements
- 3) Show it screenshots

[suspicious lists](https://x.com/whitequark/status/1805543290185376244) 

["Explain it with gradually increasing complexity."](https://www.reddit.com/r/LocalLLaMA/comments/1dp378t/very_powerful_prompt_explain_it_with_gradually/)

[asking questions from code](https://x.com/penberg/status/1807064051966419338)

[building a web UI](https://x.com/simonw/status/1808233468175999127)

[home-cooked software](https://x.com/simonw/status/1810335524017877240)

[Long context windows don't replace RAG](https://x.com/simonw/status/1811060073806090742). [more](https://x.com/HamelHusain/status/1811413934420926970).

[art experiments](https://x.com/revhowardarson/status/1812388631996477691)

[Imitation Intelligence](https://x.com/simonw/status/1812498751535419742)

[role prompting superstition](https://x.com/simonw/status/1812699159625138543).

[promting useinstructor](https://python.useinstructor.com/prompting/).

[Awesome-LLM-Constrained-Decoding](https://github.com/Saibo-creator/Awesome-LLM-Constrained-Decoding)

[AI Search: The Bitter-er Lesson](https://www.reddit.com/r/reinforcementlearning/comments/1dgxmnj/ai_search_the_bitterer_lesson_mclaughlin/)

[EVALUATING RETRIEVAL IN RAGS: A PRACTICAL FRAMEWORK](https://www.tweag.io/blog/2024-03-21-evaluating-retrieval-in-rag-framework/)

[Prover-Verifier Games](https://openai.com/index/prover-verifier-games-improve-legibility/)

[guide to the Transformer architecture, with Keras code examples](https://x.com/fchollet/status/1813362217020219587)

[SpreadsheetLLM: Encoding Spreadsheets for Large Language Models](https://news.ycombinator.com/item?id=40985017)

[Converting Codebases with LLMs](https://news.ycombinator.com/item?id=41014052)

[Solving the out-of-context chunk problem for RAG](https://news.ycombinator.com/item?id=41034297)

[How do you automate your life using LLMs?](https://www.reddit.com/r/ClaudeAI/comments/1eflgf5/how_do_you_automate_your_life_using_llms/)

[llama workflows (like Rx?)](https://x.com/llama_index/status/1819048068798616058). 

[open ai structured outputs](https://simonwillison.net/2024/Aug/6/openai-structured-outputs/). [official post](https://openai.com/index/introducing-structured-outputs-in-the-api/). [tweet](https://x.com/simonw/status/1820926836135678409). [jsonformer](https://x.com/Yampeleg/status/1820890368457806065). [ast](https://x.com/headinthebox/status/1820968680135774554). [hn](https://news.ycombinator.com/item?id=41173223). [three solutions](https://x.com/burkov/status/1821759647994236943).

[pockets](https://x.com/GergelyOrosz/status/1821453959598313946)

[RLHF is just barely RL](https://news.ycombinator.com/item?id=41188647). [tweet](https://x.com/karpathy/status/1821277264996352246).

[how I program in 2024](https://news.ycombinator.com/item?id=41157494)

[Generative AI may be more useful to understand code rather than generate it](https://martinfowler.com/articles/exploring-gen-ai.html#memo-09)

[Language Models as Models of Language](https://arxiv.org/abs/2408.07144). [tweet](https://x.com/raphaelmilliere/status/1824116401893773700).

[good an unminifying](https://news.ycombinator.com/item?id=41389185)

[inherently unreliable ](https://x.com/simonw/status/1828074949330030893)

[joker or not](https://x.com/housecor/status/1827787642081329420). [cursor](https://x.com/chrisalbon/status/1827890375903809661). [more](https://x.com/Afinetheorem/status/1827406013739495724). [k](https://x.com/karpathy/status/1827192004117458973). [more](https://x.com/burkov/status/1827027880490016959). [more](https://x.com/fchollet/status/1826743094194438420). [more](https://x.com/ShengwuLi/status/1826392080517922962). [shared understanding](https://x.com/mipsytipsy/status/1826298635514208409). [tired of fixing](https://news.ycombinator.com/item?id=41315138).

[fast edit mode](https://x.com/simonw/status/1826022466319430098)

[Prompt Caching (beta)](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching). [hn](https://news.ycombinator.com/item?id=41284639).

> Prompt Caching is a powerful feature that optimizes your API usage by allowing resuming from specific prefixes in your prompts. This approach significantly reduces processing time and costs for repetitive tasks or prompts with consistent elements.

[debugging machine learning workflows](https://x.com/vboykis/status/1826045614452519261)

[base models](https://x.com/thesephist/status/1825404436828635494)

[ Anthropic interactive prompting tutorial ](https://x.com/simonw/status/1829352666142757365). [hn](https://news.ycombinator.com/item?id=41395921). [more](https://fedi.simonwillison.net/@simon/113049088115251541)

[Based on this documentation...](https://fedi.simonwillison.net/@simon/113049462303201018)

[Llama adoption](https://news.ycombinator.com/item?id=41391267)

[also for the questions](https://x.com/freganmitts/status/1828796730634330593)

[RHLF](https://x.com/yugu_nlp/status/1832138441657872436)

["a signal of seriousness"](https://x.com/fchollet/status/1831029432653599226)

[I already have approval from my ethics board](https://x.com/simonw/status/1830272530646708224)

[Building LLMs from the Ground Up: A 3-Hour Coding Workshop](https://news.ycombinator.com/item?id=41412256)

[How to Read Deep Learning Paper as a Software Engineer](https://news.ycombinator.com/item?id=41457206)

["I just throw my notes into chat"](https://x.com/tylerangert/status/1833168728327950481). [grug?](https://x.com/_deepfates/status/1832958028418855306)

[autoregressive](https://x.com/karpathy/status/1835024197506187617)

[Learning to Reason with LLMs](https://openai.com/index/learning-to-reason-with-llms/). [Notes on OpenAI’s new o1 chain-of-thought models](https://simonwillison.net/2024/Sep/12/openai-o1/). [hn](https://news.ycombinator.com/item?id=41527143). [lobsters](https://lobste.rs/s/sktjxk/openai_o1_model). [bitter-er lesson](https://x.com/dioscuri/status/1834291979355598980). [AI Search: The Bitter-er Lesson](https://yellow-apartment-148.notion.site/AI-Search-The-Bitter-er-Lesson-44c11acd27294f4495c3de778cd09c8d). [thoughts](https://x.com/Miles_Brundage/status/1834291595648377091). [scaling](https://x.com/lateinteraction/status/1834553612921446485).

[Is telling a model to "not hallucinate" absurd?](https://news.ycombinator.com/item?id=41497619). [tweet](https://x.com/yoavgo/status/1833240454617567630)

[Any RL approach is only as good as its environment/reward model.](https://x.com/pfau/status/1834362105811915184)

[LLM Evaluation Metrics: The Ultimate LLM Evaluation Guide ](https://www.confident-ai.com/blog/llm-evaluation-metrics-everything-you-need-for-llm-evaluation)

[instead of taking screenshots](https://x.com/RealGeneKim/status/1833298959890321503)

[how to prompt](https://x.com/alexalbert__/status/1831767526377963546)

[cat script.R | llm "what does this code do?"](https://x.com/MarcJBrooker/status/1831731866527039615)

[history | tail -n 2000 | llm -s "Write aliases for my zshrc based on my terminal history. Only do this for most common features. Don't use any specific files or directories"](https://x.com/__anjor/status/1830972847759729124)

[How to Read Deep Learning Paper as a Software Engineer ](https://news.ycombinator.com/item?id=41457206)

[In Defense of RAG in the Era of Long-Context Language Models](https://arxiv.org/abs/2409.01666)

[claude's prefilling](https://eugeneyan.com/writing/prompting/#prefill-claudes-responses)

[structuralism](https://x.com/jonothingEB/status/1830652235774394461)

[how to use LLMs](https://x.com/albrgr/status/1836100835719499799)

[generating tests](https://stackoverflow.blog/2024/09/10/gen-ai-llm-create-test-developers-coding-software-code-quality/)

[Awesome LLM Strawberry (OpenAI o1)](https://github.com/hijkzzz/Awesome-LLM-Strawberry)

[Contextual Retrieval (Anthropic)](https://news.ycombinator.com/item?id=41598119)

[podcasts from code with @GoogleAI NotebookLM](https://x.com/rseroter/status/1836519803802259732). [more](https://x.com/rakyll/status/1836955176911200719)

[hot takes about embedding-based RAG](https://x.com/sh_reya/status/1836427763605258384)

[Legacy Modernization meets GenAI](https://martinfowler.com/articles/legacy-modernization-gen-ai.html)

[Chain of Thought Empowers Transformers to Solve Inherently Serial Problems](https://news.ycombinator.com/item?id=41564611)

[You can tell the RL is done properly when the models cease to speak English ](https://x.com/karpathy/status/1835561952258723930)

[I hate language now](https://x.com/QiaochuYuan/status/1835811003453612345). [a machine called language](https://x.com/QiaochuYuan/status/1836157189070950554).

[g1: Using Llama-3.1 70B on Groq to create o1-like reasoning chains](https://news.ycombinator.com/item?id=41550364)

[experiences with a base model](https://x.com/GabriellaG439/status/1837736939791044895)

[OpenAI has released a new o1 prompting guide.](https://x.com/dr_cintas/status/1837192765555245384)

[poking around with the OpenAI, Anthropic and Google Gemini streaming APIs](https://x.com/simonw/status/1837604162453876873)

[how Cursor prompts were created](https://x.com/tom_doerr/status/1838001895207510380)

[issues with declarative composition](https://x.com/sh_reya/status/1838641761419432365)

[regularization](https://x.com/maksym_andr/status/1838530434793099617)

[generating lecture slides from a book](https://x.com/_alice_evans/status/1839199838367326378)

[how much miscellany is worth](https://x.com/peligrietzer/status/1840158458890383559)

[I'm tired of AI](https://www.ontestautomation.com/i-am-tired-of-ai/). [hn](https://news.ycombinator.com/item?id=41667652)

[experience with Cursor](https://x.com/SebAaltonen/status/1840347984094994658)

[creepy](https://hachyderm.io/@simon@simonwillison.net/113223718312619516). [recursion](https://fedi.simonwillison.net/@simon/113224231076888065). [fried rice](https://hachyderm.io/@simon@simonwillison.net/113228023656225911)

[Rhetoric as Codec: Machine Learning and the Facilitation of Reading and Writing](https://hannesbajohr.de/en/2024/10/03/rhetoric-as-codec-machine-learning-and-the-facilitation-of-reading-and-writing-with-an-aside-about-surfing-and-riding/)

[meta movie gen](https://x.com/Andrew__Brown__/status/1842262328617672725)

[partner to converse](https://x.com/_xjdr/status/1842329162402648338)

[They're a *set-processing* architecture](https://x.com/fchollet/status/1846263128801378616)

> Transformers are 100% order-agnostic (which was the big innovation compared to RNNs, back in late 2016 -- you compute the full matrix of pairwise token interactions instead of processing one token at a time)

> The way you add order awareness in a Transformer is at the *feature* level. You literally add to your token embeddings a position embedding / encoding that corresponds to its place in a sequence. The architecture itself just treats the input tokens as a set.

[scrapping gmail to json](https://x.com/simonw/status/1846300324392571107)

[giving notes to the hosts](https://x.com/raiza_abubakar/status/1846944566689353838)

[RAG with SpringAI](https://x.com/sergialmar/status/1847232223121957099)

[temperature, top_p and top_k](https://x.com/simonw/status/1847513454825132337)

[plateauing or not?](https://x.com/emollick/status/1848410341778035030)

[mini-apps with Claude Artifacts](https://x.com/simonw/status/1848372319548240371)

[Initial explorations of Anthropic’s new Computer Use capability](https://simonwillison.net/2024/Oct/22/computer-use/)

[Stanford CS229 I Machine Learning I Building Large Language Models (LLMs)](https://www.youtube.com/watch?v=9vM4p9NN0Ts)

> A concise overview of building a ChatGPT-like model, covering both pretraining (language modeling) and post-training (SFT/RLHF).

[Embeddings are underrated](https://technicalwriting.dev/data/embeddings.html)

[generative games](https://x.com/natanielruizg/status/1849807021131874583)

[XML vs JSON mixup](https://x.com/headinthebox/status/1851053618579063022)

[Unlock GitHub Copilot’s Full Potential](https://www.youtube.com/watch?v=SLMfhuptCo8). 

[copilot edits](https://x.com/code/status/1851336106588950817).

> Quickly iterate on large changes across multiple files, bringing the
> conversational flow of Copilot Chat and fast feedback from Inline Chat
> together in one experience.

[Copilot's new multi-file edits with @AnthropicAI 's Claude 3.5 Sonnet ](https://x.com/ashtom/status/1851316495336554663)

[github spark](https://x.com/ashtom/status/1851333075374051725)

[Embeddings are underrated ](https://news.ycombinator.com/item?id=42013762)

[Oasis: A Universe in a Transformer ](https://news.ycombinator.com/item?id=42014650). [tweet](https://x.com/mtrc/status/1852322790679965890).

[   What I've learned building with AI ](https://news.ycombinator.com/item?id=42008005)

[   ChatGPT Search](https://news.ycombinator.com/item?id=42008569). [but why](https://x.com/biblioracle/status/1852369013914870060).

[overfitting on small data sets](https://x.com/milos_ai/status/1852404429720330741)

[ how to create prompts that create prompts](https://x.com/emollick/status/1852842990655455522)

["do not hallucinate" doesn't work](https://x.com/GaryMarcus/status/1852500409572794816)

[the advantage of having evaluations](https://x.com/simonw/status/1853526689734852693)

[prompt patterns](https://x.com/headinthebox/status/1854267151894630630)

[NuExtract 1.5](https://simonwillison.net/2024/Nov/16/nuextract-15/)

> Structured extraction - where an LLM helps turn unstructured text (or image content) into structured data - remains one of the most directly useful applications of LLMs.

[Model Context Protocol (MCP)](https://x.com/simonw/status/1861082804228108717)

[structured data extraction running on an LLM that executes entirely in the browser](https://simonwillison.net/2024/Nov/29/structured-generation-smollm2-webgpu/). [tweet](https://x.com/simonw/status/1862605223791141362).

[second thoughts](https://simonwillison.net/2024/Nov/29/llm-flowbreaking/)

[Things we learned about LLMs in 2024](https://news.ycombinator.com/item?id=42560558)

> Drop your files in the context window; ask very precise questions explaining the background. They work great to explore what is at the borders of your knowledge.

[How I run LLMs locally](https://lobste.rs/s/kcjd1w/how_i_run_llms_locally)

[Example of searching for info and finding slop](https://www.youtube.com/watch?v=-opBifFfsMY)

["How I program with LLMs"](https://news.ycombinator.com/item?id=42617645)

[for spreadsheets](https://www.reddit.com/r/ClaudeAI/s/menuwo11bG)

[chat with codebase in Cursor](https://docs.cursor.com/chat/codebase)

[Github copilot overview](https://code.visualstudio.com/docs/copilot/overview)

[AI founders will learn The Bitter Lesson](https://lukaspetersson.com/blog/2025/bitter-vertical/)

Example of Copilot prompt that worked well in the `Copilot Edits` pane:

> In the file PagilaRel8, there are some data type and schema datatypes for interfacing with database tables. I want to fill the file PagilaEsqueleto with analogous definitions. But the ones in PagilaEsqueleto are different, they are in the form of a Template Haskell quasiquoter with a particular syntax. Nevertheless, the definitions in PagilaRel8 are relevant, because the list record field names and the database table and column names that we want to use (these in the schema definitions).

> There are a few definitions that have already been added to the PagilaEsqueleto file: author, address, city. You can guide yourself by these in order to translate the rest. Good luck!

Another one:

> In the PagilaEsqueleto file, I have a bunch of Esqueleto entity definitions
> in a quasiquotes. Entities like author, address, city. 

> I also have query definitions for some of these entities. Like
> "selectSomeActors" for actor, "selectSomeAddresses", "selectSomeCategories"
> and "selectSomeCities" for other entities.

> But there are still a lot of entities without a sample query. Please generate the queries for the missing entities. They all follow the same structure, so it should be easy.

[The prompt report](https://arxiv.org/abs/2406.06608). [blog](https://www.aihero.dev/the-prompt-report).

[The 2025 AI Engineer Reading List](https://www.latent.space/p/2025-papers)

[comparison](https://x.com/theo/status/1879121809850929583)

[I don't remember what my code does](https://www.youtube.com/shorts/4Q5ceNbNdew)

[code was expensive](https://simonwillison.net/2025/Jan/15/geoffrey-litt/#atom-everything)

[How I program with LLMs](https://crawshaw.io/blog/programming-with-llms)

> Avoid creating a situation with so much complexity and ambiguity that the LLM gets confused and produces bad results. This is why I have had little success with chat inside my IDE. My workspace is often messy, the repository I am working on is by default too large, it is filled with distractions. One thing humans appear to be much better than LLMs at (as of January 2025) is not getting distracted. That is why I still use an LLM via a web browser, because I want a blank slate on which to craft a well-contained request.

> Ask for work that is easy to verify.

> As LLMs do better with exam-style questions, more and smaller packages make it easier to give a complete and yet isolated context for a piece of work. This is true for humans too, which is why we use packages at all, but we trade off package size against the extra typing/plumbing/filing to make more readable code. With an LLM both doing and benefiting from a big chunk of that extra work, the tradeoff shifts. (As a bonus, we humans get more readable code!)

[better prompts = better code](https://www.youtube.com/shorts/NoWqPZIZnG4)

[Best practices for using GitHub Copilot](https://docs.github.com/en/enterprise-cloud@latest/copilot/using-github-copilot/best-practices-for-using-github-copilot)

[on the DeepSeek models](https://x.com/kmett/status/1882859216802902207). [for coding](https://bsky.app/profile/simonwillison.net/post/3lgqlbme7nk22).

[chain-of-thought](https://mastodon.gal/@Rataunderground@paquita.masto.host/113899626998205458)

[Emerging Patterns in Building GenAI Products](https://martinfowler.com/articles/gen-ai-patterns/)

[You could have invented transformers](https://hachyderm.io/@dpiponi@mathstodon.xyz/113909280494993298)

[paradox](https://bsky.app/profile/peligrietzer.bsky.social/post/3lh53odbbuk2k)

[a farewell to manual prompting](https://news.ycombinator.com/item?id=42861815)

[demystifying deepseq](https://www.thoughtworks.com/insights/blog/generative-ai/demystifying-deepseek)

[(WIP) A Little Bit of Reinforcement Learning from Human Feedback](https://rlhfbook.com/). [hn](https://news.ycombinator.com/item?id=42902936).

[compositional tasks](https://news.ycombinator.com/item?id=42905453).

[Chiang interview](https://news.ycombinator.com/item?id=42907268)

[LLMs: harmful to technical innovation?](https://evanhahn.com/llms-and-technical-innovation/)

[Chat is a bad UI pattern for development tools](https://news.ycombinator.com/item?id=42934190)

[Why LLMs still have problems with OCR](https://news.ycombinator.com/item?id=42966958)

[The LLM Curve of Impact on Software Engineers](https://news.ycombinator.com/item?id=42969100)

[Classic Data science pipelines built with LLMs](https://news.ycombinator.com/item?id=42990036)

[o'reilly](https://www.reddit.com/r/programming/comments/1ijlqpd/tim_oreilly_has_good_news_and_bad_news_about_your/)

[Rant about Language Mixing in <think> ... </think>](https://www.reddit.com/r/LocalLLaMA/comments/1iioooo/rant_about_language_mixing_in_think_think/)

[Emerging Patterns in Building GenAI Products](https://martinfowler.com/articles/gen-ai-patterns/)

[The DeepSeek Series: A Technical Overview](https://martinfowler.com/articles/deepseek-papers.html)

[GitHub Copilot: The agent awakens](https://github.blog/news-insights/product-news/github-copilot-the-agent-awakens/). [agent mode](https://youtu.be/KSxUr0BU9ig).

[LIMO: Less Is More for Reasoning](https://news.ycombinator.com/item?id=42991676)

[A Gentle Introduction to Positional Encoding in Transformer Models, Part 1](https://machinelearningmastery.com/a-gentle-introduction-to-positional-encoding-in-transformer-models-part-1/)

[Making Copilot Chat an expert in your workspace](https://code.visualstudio.com/docs/copilot/workspace-context)

[Introducing GitHub Copilot Next Edit Suggestions](https://www.youtube.com/watch?v=mbUnwaSllTY)

[Making Tea While AI Codes: A Practical Guide to AI-assisted programming (with Cursor Composer Agent in YOLO mode)](https://www.makingdatamistakes.com/making-tea-while-ai-codes-a-practical-guide-to-2024s-development-revolution/)

[stifling tech adoption?](https://www.reddit.com/r/programming/comments/1ioclg8/ai_is_stifling_tech_adoption/)

[is mathematics obsolete?](https://www.andrew.cmu.edu/user/avigad/Papers/obsolete.pdf)

[llm patterns: reranker](https://martinfowler.com/articles/gen-ai-patterns/#reranker)

[My LLM codegen workflow](https://news.ycombinator.com/item?id=43094006)

[vibe coding](https://mastodon.gal/@GossiTheDog@cyberplace.social/114088093941507129)

[ai patterns: fine-tuning](https://martinfowler.com/articles/gen-ai-patterns/#fine-tuning)

[MIT 6.S184: Introduction to Flow Matching and Diffusion Models](https://news.ycombinator.com/item?id=43238893)

[Getting the most out of GitHub Copilot's free tier](https://www.youtube.com/watch?v=z7JVTxiVcNk)

[Cursor experience](https://hachyderm.io/@testobsessed@ruby.social/114111592141545153)

[a ton of time-consuming chaos](https://hachyderm.io/@tao@mathstodon.xyz/114145014868441058)

[Here’s how I use LLMs to help me write code](https://simonwillison.net/2025/Mar/11/using-llms-for-code/)

[whishper](https://bsky.app/profile/ed3d.net/post/3lkguhkeae22x)

[from screenshot to code](https://youtube.com/shorts/QjvGFMTrHeQ?si=i2yx7SiLR6GkiHoL)

[AI Blindspots](https://ezyang.github.io/ai-blindspots/). [hn](https://news.ycombinator.com/item?id=43414393).

> agentic LLMs like Sonnet will proactively load files into its context, read them, and do planning based on what it sees

[Prompting Isn't Enough: What I Learned When Switching from ChatGPT to Claude's MCP](https://www.reddit.com/r/ClaudeAI/comments/1jgmrvi/prompting_isnt_enough_what_i_learned_when/)

[Latest Memo: The role of developer skills in agentic coding](https://martinfowler.com/articles/exploring-gen-ai.html#memo-13)

[AI agents: Less capability, more reliability, please](https://news.ycombinator.com/item?id=43535653)

[mcp servers explained](https://www.youtube.com/watch?v=Wp0p7iKH6ho).

[why I stopped](https://www.reddit.com/r/programming/s/c5elM8asNf)

[Reasoning models don't always say what they think](https://news.ycombinator.com/item?id=43572374)

[d on natural language programmign](https://news.ycombinator.com/item?id=43564386)

[fixing llm code](https://www.reddit.com/r/ExperiencedDevs/comments/1jqp3s3/i_now_spend_most_of_my_time_debugging_and_fixing/)

[Why you should maintain a personal LLM coding benchmark](https://bsky.app/profile/jalonso.bsky.social/post/3llyfwpbnwk2o)

[Latest Memo: The role of developer skills in agentic coding](https://martinfowler.com/articles/exploring-gen-ai.html#memo-13)

[talking with your logs](https://bsky.app/profile/gergely.pragmaticengineer.com/post/3lmezt5wjoc23)

[Obituary for Cyc | Lobsters](https://lobste.rs/s/ab6qap/obituary_for_cyc). [hn](https://news.ycombinator.com/item?id=43625474).

[VS Code Agent Mode](https://www.youtube.com/watch?v=dutyOc_cAEU). [Incorporación de instrucciones personalizadas del repositorio para GitHub Copilot](https://docs.github.com/es/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot). [references (how they differ from context?)](). [@workspace](https://code.visualstudio.com/docs/copilot/reference/workspace-context).

> Custom instructions are not visible in the Chat view or inline chat, but you can verify that they are being used by Copilot by looking at the References list of a response in the Chat view. 

[Ask questions about your project](https://docs.github.com/en/copilot/using-github-copilot/copilot-chat/getting-started-with-prompts-for-copilot-chat#ask-questions-about-your-project)

> To give Copilot the correct context, try some of these strategies:
>
> Highlight relevant lines of code.
> Use chat variables like #selection, #file, #editor, #codebase, or #git.
> Use the @workspace chat participant.

[How People Are Really Using Gen AI in 2025](https://hbr.org/2025/04/how-people-are-really-using-gen-ai-in-2025?ab=HP-hero-latest-2)

[we already copy-pasted a lot](https://bsky.app/profile/moultano.bsky.social/post/3lml55eprt22a)

[the bitter prediction](https://news.ycombinator.com/item?id=43662686)

[The Only 3 Videos You Need to Get Started with MCP!](https://www.youtube.com/watch?v=YRfOiB0Im64)

[Guiding an LLM for Robust Java ByteBuffer Code](https://martinfowler.com/articles/exploring-gen-ai/14-guiding-llm-java-bytebuffer.html)

[mcp 3 of 3](https://youtube.com/shorts/kcE14wp1qZQ?si=PTEqlI4f4kKJGqVc)

[VS Code Live: Coding with Gemini in GitHub Copilot](https://www.youtube.com/watch?v=anVJ3tktOh4)

[Watching o3 guess a photo’s location is surreal, dystopian and wildly entertaining](https://simonwillison.net/2025/Apr/26/o3-photo-locations/)   

[Avoiding skill atrophy in the age of AI](https://news.ycombinator.com/item?id=43791474)

[overbuilding evals](https://softwaredoug.com/blog/2025/04/26/stop-overbuilding-evals)

[Chain-of-Vibes](https://blog.thepete.net/blog/2025/04/14/chain-of-vibes/)

[Sycophancy in GPT-4o](https://news.ycombinator.com/item?id=43840842). [more](https://news.ycombinator.com/item?id=43870819)

[DeepSeek-Prover-V2](https://news.ycombinator.com/item?id=43847432)

[Ask, Edit, & Agent - In-depth Overview of GitHub Copilot Chat Modes](https://www.youtube.com/watch?v=s7Qzq0ejhjg)

[claude integrations](https://news.ycombinator.com/item?id=43859536)

[Cursor vs VSCode Copilot (May 2025 edition)](https://www.reddit.com/r/vscode/comments/1kd58ct/cursor_vs_vscode_copilot_may_2025_edition/)

[What are tools in agent mode?](https://www.youtube.com/shorts/Nsc1hI2wp7M)

[Transformer Circuits Thread](https://transformer-circuits.pub/). [post](https://bsky.app/profile/theophite.bsky.social/post/3lolzxgd3ks25).

[would it still be worth it?](https://bsky.app/profile/opinionhaver.bsky.social/post/3lorqadet422m)

[The Unreasonable Effectiveness of an LLM Agent Loop with Tool Use](https://sketch.dev/blog/agent-loop). [hn](https://news.ycombinator.com/item?id=43998472). [fomo](https://x.com/thorstenball/status/1922950526234226917). [moar fomo]().

[ai evals](https://x.com/sh_reya/status/1917274841440477335). [evaluation guidebook](https://github.com/huggingface/evaluation-guidebook).

[Embeddings are underrated (2024)](https://news.ycombinator.com/item?id=43963868)

[Writing an LLM from scratch, part 13 – attention heads are dumb](https://news.ycombinator.com/item?id=43931366)

[Build a Weather App with Agent Mode](https://youtu.be/uG5Vcjr5vxQ)

[VS Code, Live — Straight from Microsoft Build!](https://www.youtube.com/live/DH-5LuvRFqA). [2](https://www.youtube.com/watch?v=7DxfZFjHCCE). 

[Stop Building AI Tools Backwards](https://hazelweakly.me/blog/stop-building-ai-tools-backwards/)

[Claude Code SDK](https://docs.anthropic.com/en/docs/claude-code/sdk) [HN](https://news.ycombinator.com/item?id=44032777)

[LLM function calls don't scale; code orchestration is simpler, more effective](https://news.ycombinator.com/item?id=44053744)

A pattern: resort to RAG when a document is too big for the supported context.

[The Backstory of Backpropagation](https://yuxi-liu-wired.github.io/essays/posts/backstory-of-backpropagation/)

[ow much the big Other is synonymous with language itself](https://bsky.app/profile/jjoque.bsky.social/post/3lpxjqdc33k22)

[Using Veo 3 to create fictional product reviews](https://bsky.app/profile/emollick.bsky.social/post/3lpxx7g6hwk2y)

[Claude 4 System Cards Highlights](https://news.ycombinator.com/item?id=44085920). [Highlights from the Claude 4 system prompt](https://simonwillison.net/2025/May/25/claude-4-system-prompt/).

[My LLM codegen workflow atm](https://harper.blog/2025/02/16/my-llm-codegen-workflow-atm/). [resemble warehouse work](https://news.ycombinator.com/item?id=44087150). [claude code does our releases now](https://news.ycombinator.com/item?id=44093675).

[Infinite Tool Use](https://news.ycombinator.com/item?id=44086094)

[the genie has terrible timing for design](https://www.linkedin.com/posts/kentbeck_a-problem-im-having-augmented-coding-is-activity-7328422517025452032-Fwxi)

[What even is a small language model now?](https://news.ycombinator.com/item?id=44048751)

[Why Your AI Coding Assistant Keeps Doing It Wrong, and How To Fix It](https://blog.thepete.net/blog/2025/05/22/why-your-ai-coding-assistant-keeps-doing-it-wrong-and-how-to-fix-it/)

[A Survey on Mixture of Experts in Large Language Models](https://arxiv.org/abs/2407.06204).

[custom instrunctions in vscode](https://bsky.app/profile/vscode.dev/post/3lqfzyz3r7n2c)

[interacting with raw models](https://bsky.app/profile/theophite.bsky.social/post/3lqjadgijsk2w). [in your own voice](https://bsky.app/profile/theophite.bsky.social/post/3lqky37vfbk2w).

[reasoningGym](https://news.ycombinator.com/item?id=44157077)

[vibe coding example](https://blog.ezyang.com/2025/06/vibe-coding-case-study-scubaduck/)

[Claude Code Is My Computer](https://news.ycombinator.com/item?id=44170967).

[all nutz](https://news.ycombinator.com/item?id=44163063).

[ai & humanities](https://news.ycombinator.com/item?id=44166102)

[Video scraping: extracting JSON from a 35s screen capture for 1/10th of a cent](https://news.ycombinator.com/item?id=41869128)

[commit_delay for better performance: a PostgreSQL benchmark](https://www.cybertec-postgresql.com/en/commit_delay-performance-postgresql-benchmark/).

[agents example with Codex](https://martinfowler.com/articles/exploring-gen-ai/autonomous-agents-codex-example.html)

[the illusion of thinking](https://garymarcus.substack.com/p/a-knockout-blow-for-llms). [reddit](https://www.reddit.com/r/MachineLearning/comments/1l5hzhs/r_apple_research_the_illusion_of_thinking/). [more](https://x.com/BlackHC/status/1932193272484819345).

[mcp-server (Haskell)](https://www.reddit.com/r/haskell/comments/1l7eipe/ann_mcpserver_an_awesome_framework_for_building/). [langchain-hs](https://hackage.haskell.org/package/langchain-hs).

[Extending agent mode in VScode](https://www.youtube.com/watch?v=T44T55wvDD0)

[Tracking Copilot vs. Codex vs. Cursor vs. Devin PR Performance](https://news.ycombinator.com/item?id=44188839)

[content creation apocalypse](https://bsky.app/profile/zachweinersmith.bsky.social/post/3lrfv4ftw2k2g)

[debezium for RAG](https://debezium.io/blog/2025/05/19/debezium-as-part-of-your-ai-solution/)

[TDD agents and coding with Beck](https://newsletter.pragmaticengineer.com/p/tdd-ai-agents-and-coding-with-kent)

[weird o3](https://bsky.app/profile/theophite.bsky.social/post/3lrjb7clqrc2b)

[Q-learning is not yet scalable](https://seohong.me/blog/q-learning-is-not-yet-scalable/). [hn](https://news.ycombinator.com/item?id=44279850).

[Writing documentation for AI: best practices](https://docs.kapa.ai/improving/writing-best-practices). [about comments](https://bsky.app/profile/tonofcrates.bsky.social/post/3lrt6jgu5ic2m)

[MCP library and server for Haskell (by Claude)](https://www.reddit.com/r/haskell/comments/1lerjf4/mcp_library_and_server_for_haskell_by_claude/)

[ai curmudgeon](https://lobste.rs/s/imjzlb/why_i_won_t_use_ai)

[Programming Language Design in the Era of LLMs: A Return to Mediocrity?](https://kirancodes.me/posts/log-lang-design-llms.html)

[LLMs and PMs](https://bsky.app/profile/carnage4life.bsky.social/post/3lry3gl35q22j)

[well, hopefully](https://bsky.app/profile/hikikomorphism.bsky.social/post/3lryhqugsfc2o)

[Remote MCP Support in Claude Code](https://news.ycombinator.com/item?id=44312363)

[opinion](https://bsky.app/profile/eva.town/post/3ls7pnr2ug22m). [opinion](https://bsky.app/profile/theophite.bsky.social/post/3lsaxi4jgjk2a).

My success cases:
    - adding the skeleton of a tasty testsuite to a Haskell program.

[the bitter lesson is coming for tokenization](https://news.ycombinator.com/item?id=44366494)

[mcp is eating the world](https://news.ycombinator.com/item?id=44338793)

[Basic facts about GPUs](https://damek.github.io/random/basic-facts-about-gpus/). [hn](https://news.ycombinator.com/item?id=44365320).

[LLMs bring new nature of abstraction](https://martinfowler.com/articles/2025-nature-abstraction.html)

[Gemini CLI](https://news.ycombinator.com/item?id=44376919). [SW thoughts](https://hachyderm.io/@simon@simonwillison.net/114745287942496470). [the prompt](https://hachyderm.io/@simon@simonwillison.net/114745293831690891).

[anthropomorphize](https://bsky.app/profile/steveklabnik.com/post/3lsjnncpaes23)

[normalizing flows](https://news.ycombinator.com/item?id=44400105)

[life of an inference request](https://news.ycombinator.com/item?id=44407058)

[good or bad analogy?](https://bsky.app/profile/simonwillison.net/post/3lt2xbayttk2h)

[baba is eval](https://news.ycombinator.com/item?id=44455124)

[A non-anthropomorphized view of LLMs](https://news.ycombinator.com/item?id=44484682)

[Buenas prácticas para dominar GitHub Copilot Chat](https://www.youtube.com/watch?v=KRh1_ZU2g8E)

[example of debugging with Claude](https://bsky.app/profile/utopia-defer.red/post/3ltgbvflyvc25)

[how I build software quickly](https://lobste.rs/s/zlm4fp/how_i_build_software_quickly)

[role-playing in llms](https://bsky.app/profile/aelkus.bsky.social/post/3ltkdf26zy22m). [Role play with large language models](https://www.nature.com/articles/s41586-023-06647-8).

[ETH Zurich and EPFL to release a LLM developed on public infrastructure](https://ethz.ch/en/news-and-events/eth-news/news/2025/07/a-language-model-built-for-the-public-good.html). [hn](https://news.ycombinator.com/item?id=44535637).

[Leading your engineers towards an AI-assisted future](https://blog.thepete.net/blog/2025/06/26/leading-your-engineers-towards-an-ai-assisted-future/)

[Best way to share project structure with the LLMs?](https://www.reddit.com/r/softwarearchitecture/s/Npu9ZbSoCf)

[Understanding Tool/Function Calling in LLMs (Step-by-Step Examples in REST and Spring AI)](https://muthuishere.medium.com/understanding-tool-function-calling-in-llms-step-by-step-examples-in-rest-and-spring-ai-2149ecd6b18b)

[claude code for debugging](https://www.reddit.com/r/ClaudeAI/s/GfuPtz4A7k)

[LLM Inference Handbook](https://news.ycombinator.com/item?id=44527947)

[[r/ClaudeAI] Claude Code Tip Straight from Anthropic: Go Slow to Go Smart](https://www.reddit.com/r/ClaudeAI/s/mqMxRoSSG7)

[VScode custom chat mode](https://youtube.com/shorts/AbtzkXIkwCE)

[Is the doc bot docs, or not?](https://lobste.rs/s/iq4abk/is_doc_bot_docs_not)

[Adding a feature because ChatGPT incorrectly thinks it exists](https://news.ycombinator.com/item?id=44491071)

[there's no file](https://www.reddit.com/r/OpenAI/comments/1lyx6gj/how_to_download_a_487_mb_file_that_chatgpt_helped/)

[Veo 3 community theather](https://bsky.app/profile/emollick.bsky.social/post/3lubybw6q2c2z). [o3](https://bsky.app/profile/theophite.bsky.social/post/3lubrfntq5c25).

[explain jokes](https://bsky.app/profile/whstancil.bsky.social/post/3ludewldzy22w)

[using ai right now—a guide](https://bsky.app/profile/emollick.bsky.social/post/3luftax6aw22a). [ai agents](https://news.ycombinator.com/item?id=44623207).

[Coding with LLMs in the summer of 2025 – an update](https://antirez.com/news/154). [hn](https://news.ycombinator.com/item?id=44623953).

> Frontier LLMs such as Gemini 2.5 PRO, with their vast understanding of many topics and their ability to grasp thousands of lines of code in a few seconds, are able to extend and amplify the programmer capabilities. If you are able to describe problems in a clear way and, if you are able to accept the back and forth needed in order to work with LLMs, you can reach incredible results

[A real-world AI coding case sample](https://blog.korny.info/2025/07/18/a-real-world-ai-coding-case-sample)

[debugging example](https://bsky.app/profile/mitsuhiko.at/post/3luhznwdrx22k)

[Subliminal Learning: Language Models Transmit Behavioral Traits via Hidden Signals in Data](https://alignment.anthropic.com/2025/subliminal-learning/). [post](https://bsky.app/profile/peligrietzer.bsky.social/post/3lukyktlrkk2y). [post](https://bsky.app/profile/bill-of-lefts.bsky.social/post/3lul7vdgjc22i).

[LLMs are bad at returning code in JSON](https://aider.chat/2024/08/14/code-in-json.html)

[experiment management/hygiene](https://x.com/ezyang/status/1949660080057507944)

[Tao on "blue team" vs. "red team" LLMs](https://news.ycombinator.com/item?id=44711306)

[ChatGPT study mode](https://news.ycombinator.com/item?id=44725764)

[Gemini Deep Think](https://news.ycombinator.com/item?id=44755279)

[It's rude to show AI output to people](https://distantprovince.by/posts/its-rude-to-show-ai-output-to-people/). [lobsters](https://lobste.rs/s/mlnvoy/it_s_rude_show_ai_output_people).

[LLMs for search](https://bsky.app/profile/opinionhaver.bsky.social/post/3lvlriixal22r)

[partner with the AI](https://martinfowler.com/articles/exploring-gen-ai/partner-with-ai-and-throw-away-the-code.html)

[the new normal](https://bsky.app/profile/segyges.bsky.social/post/3lvmu2rwi6k2u). [super IC](https://bsky.app/profile/carnage4life.bsky.social/post/3lvmml2q4ks25).

[How far can we push AI autonomy in code generation?](https://martinfowler.com/articles/pushing-ai-autonomy.html)

[almost every commit includes a link to either a ChatGPT or Claude share URL or a GitHub Gist with a transcript copied from one of those](https://lobste.rs/s/ztiaan/when_vibe_coding_isn_t_source_code_prompt#c_juthu3)

[Copilot @workspace vs #codebase](https://github.com/orgs/community/discussions/114471). [explanation](https://github.com/orgs/community/discussions/114471#discussioncomment-13053118). [Copilot Chat does not use relevant open files as context](https://github.com/orgs/community/discussions/84161). [Guide Copilot towards helpful outputs](https://docs.github.com/en/copilot/get-started/best-practices#guide-copilot-towards-helpful-outputs). [use keywords in your prompt](https://docs.github.com/en/copilot/how-tos/use-chat/use-chat-in-ide#using-keywords-in-your-prompt).

> If you are using Copilot in your IDE, open relevant files and close irrelevant files.

> If you are using Copilot Chat in your IDE, use keywords to focus Copilot on a specific task or piece of context.

> @workspace how are notifications scheduled

> #file:gameReducer.js #file:gameInit.js how are these files related

> Highlight relevant lines of code.

> Use chat variables like #selection, #file, #editor, #codebase, or #git.

> Use the @workspace chat participant

> In this example, you can think of #codebase as asking @workspace the question first, and then adding that response to the question you're asking @terminal.

[Copilot Chat participants](https://docs.github.com/es/copilot/how-tos/use-chat/use-chat-in-ide#chat-participants)

> Chat participants are like domain experts who have a specialty that they can help you with.

> Copilot Chat can infer relevant chat participants based on your natural language prompt, improving discovery of advanced capabilities without you having to explicitly specify the participant you want to use in your prompt.

[Copilot Slash commands](https://docs.github.com/es/copilot/how-tos/use-chat/use-chat-in-ide#slash-commands). [cheat sheet](https://docs.github.com/en/enterprise-cloud@latest/copilot/reference/cheat-sheet?tool=vscode).

> /fixTestFailure

[Using GitHub skills for Copilot](https://docs.github.com/es/copilot/how-tos/use-chat/use-chat-in-ide#using-github-skills-for-copilot)

> To specifically invoke a web search you can include the #web variable in your question. For example, @github #web What is the latest LTS of Node.js?

> You can generate a list of currently available skills by asking Copilot: @github What skills are available?

[Ask, Edit, & Agent - In-depth Overview of GitHub Copilot Chat Modes](https://youtu.be/s7Qzq0ejhjg?si=-th2FlbuQe1eoZGX). [GitHub Copilot: Chat Participants & Extensions](https://youtube.com/shorts/wP5JeYTl13s?si=eIIS9-ZEhvuNhQjo).

[asynchronous coding agent](https://simonwillison.net/2025/Aug/6/asynchronous-coding-agents/). [post](https://bsky.app/profile/simonwillison.net/post/3lvr22w26mk22).

[LLMs and Git, instead of SO questions](https://bsky.app/profile/shriram.bsky.social/post/3lvsrfy3q7c2h)

[GPT-5: Key characteristics, pricing and model card](https://news.ycombinator.com/item?id=44827794). [GPT-5 is here | Lobsters](https://lobste.rs/s/vn29xx/gpt_5_is_here). [GPT-5 for Developers](https://news.ycombinator.com/item?id=44827101). [GPT-5 leaked system prompt](https://news.ycombinator.com/item?id=44832990). [vscode](https://youtu.be/wqc85X2rpEY?si=BR5LErvs4_NQpBUm). [hn](https://news.ycombinator.com/item?id=44826997).

[An LLM does not need to understand MCP](https://hackteam.io/blog/your-llm-does-not-care-about-mcp/)

[GPTs and feeling left behind](https://whynothugo.nl/journal/2025/08/06/gpts-and-feeling-left-behind/). [hn](https://news.ycombinator.com/item?id=44851214). [lobsters](https://lobste.rs/s/tvdgb4/gpts_feeling_left_behind).

> , I’ve found that people just can’t write specs very well. They’ll ask the machine for something that can be interpreted in 50 different ways, or include long irrelevant parts of their thought process with relatively little detail about the desired solution. 

> I found it incredibly helpful at saving time implementing all the bullshit involved in starting a new code base - setting up a build system, looking up libraries and APIs, implementing a framework for configuration and I/O, etc.

> As the project got more complicated, I found it super useful to write tests for behaviors I wanted, and just tell it “make this test pass”. It really does a decent job of understanding the codebase and adding onto it like a junior developer would.

> Using an IDE that gives it access to your whole codebase (including build system and tests) is key. Using ChatGPT standalone and pasting stuff in is not where the value is.

[How I code with AI on a budget/free](https://news.ycombinator.com/item?id=44850913)

[what if writing is itself thinking](https://bsky.app/profile/rosactrl.bsky.social/post/3lw4raxnhnc2a)

[claude code experiment](https://news.ycombinator.com/item?id=44864185). [claude code agents](https://www.anthropic.com/solutions/agents). [video](https://www.youtube.com/watch?v=Pif98jOScYc).

[llms n Haskell](https://www.reddit.com/r/haskell/comments/1mo197o/whats_your_ai_coding_approach/)

[serfdom of the self](https://bsky.app/profile/eliothiggins.bsky.social/post/3lw5jzikgzk2r)

[Evaluating LLMs Playing Text Adventures](https://entropicthoughts.com/evaluating-llms-playing-text-adventures)

[Claude memoria conversaciones](https://hipertextual.com/tecnologia/claude-anthropic-memoria-conversaciones/). [reddit](https://www.reddit.com/r/ClaudeAI/s/aY0CpG0bKT).

[LLMs as Parts of Systems](https://brooker.co.za/blog/2025/08/12/llms-as-components.html)

[GLM-4.5: Agentic, Reasoning, and Coding (ARC) Foundation Models](https://news.ycombinator.com/item?id=44871337)

[Use entire codebase as Claude's context](https://www.reddit.com/r/ClaudeAI/s/828Q4Blaro)

It seems that using git worktree with Claude Code is A Thing.

[vibe coding and abstraction](https://bsky.app/profile/fullmoon.id/post/3lwhgr4zwcc2g). [building software](https://www.reddit.com/r/programming/s/vi3Wrn6KI5).

[rlhf](https://news.ycombinator.com/item?id=44929424)

[One of the quickest ways to start playing with a good local LLM on macOS](https://bsky.app/profile/simonwillison.net/post/3lwrokngwtk2x).

[My tips for using LLM agents to create software](https://news.ycombinator.com/item?id=44991884)

[ChatGPT release notes: Project-only memory](https://simonwillison.net/2025/Aug/22/project-memory/)

[“empathize” with the machine](https://bsky.app/profile/irhottakes.bsky.social/post/3lx5rpekn522l)

[attention](https://hachyderm.io/@dpiponi@mathstodon.xyz/114577100000878486). [paper](https://arxiv.org/abs/2408.09624).

[LLM Evaluators Recognize and Favor Their Own Generations](https://arxiv.org/abs/2404.13076)

[The personhood trap](https://arstechnica.com/information-technology/2025/08/the-personhood-trap-how-ai-fakes-human-personality/). [AI Consciousness: A Centrist Manifesto](https://philpapers.org/rec/BIRACA-4).

[I really don’t like ChatGPT’s new memory dossier](https://simonwillison.net/2025/May/21/chatgpt-new-memory/)

[The maths you need to start understanding LLMs](https://news.ycombinator.com/item?id=45110311). [ Build a Large Language Model (from Scratch)](https://www.manning.com/books/build-a-large-language-model-from-scratch). [k video](https://www.youtube.com/watch?v=7xTGNNLPyMI) 

[origin of hallucinations](https://bsky.app/profile/timkellogg.me/post/3ly6lnlkyik2r)

[ai agents and code review](https://news.ycombinator.com/item?id=45310529)

[hot to write with Claude Code](https://x.com/GergelyOrosz/status/1969082762523979796)

[Claude Can (Sometimes) Prove It](https://news.ycombinator.com/item?id=45275058)

[claude code debugging a desktop issue](https://bsky.app/profile/gergely.pragmaticengineer.com/post/3lzttqgkr5s2h)

[when to use agents](https://bsky.app/profile/darryl-ruggles.cloud/post/3lzw37dnpn222)

[AI is writing 90% of the code](https://lobste.rs/s/ayncvk/ai_is_writing_90_code)

[Are Sixteen Heads Really Better than One?](https://arxiv.org/abs/1905.10650). [blog](https://blog.ml.cmu.edu/2020/03/20/are-sixteen-heads-really-better-than-one/).

[Claude Sonnet 4.5](https://news.ycombinator.com/item?id=45415962). [Claude Code 2.0](https://news.ycombinator.com/item?id=45416228).

[Sora 2](https://news.ycombinator.com/item?id=45427982)

[Claude and the paradox of fiction](https://bsky.app/profile/diazcarrete.bsky.social/post/3m25jirufgs24)

[ollama-haskell-0.2.1.0 released](https://discourse.haskell.org/t/ann-ollama-haskell-0-2-1-0-released/13024)

[Unix philosophy and filesystem access makes Claude Code amazing](https://news.ycombinator.com/item?id=45437893)

> My mind was blown when claude randomly called adb/logcat on my device connected via usb & running my android app, ingesting the real time log streams to debug the application in real time. Mind boggling moment for me. All because it can call "simple" tools/cli application and use their outputs. This has motivated me to adjust some of my own cli applications & tools to have better input, outputs and documentation

[designing agentic loops](https://news.ycombinator.com/item?id=45426680)

[ChatGPT pulse](https://news.ycombinator.com/item?id=45375477)

[personal anecdote](https://bsky.app/profile/gergely.pragmaticengineer.com/post/3m25aduonp22y). [claude Sonnet 4.5 love](https://bsky.app/profile/jay.bsky.team/post/3m242kk2j7k2t). [more](https://simonwillison.net/2025/Sep/29/claude-sonnet-4-5/). [experience with frontend](https://bsky.app/profile/matuzo.at/post/3m24f33pae222). [more](https://bsky.app/profile/peark.es/post/3m27r564xsc2z).

[The Impossibility of Inverse Permutation Learning in Transformer Models](https://arxiv.org/abs/2509.24125). [post](https://bsky.app/profile/tedunderwood.me/post/3m22kaotxak2c). [Let's Think Dot by Dot: Hidden Computation in Transformer Language Models](https://arxiv.org/abs/2404.15758).

> The fact that intermediate tokens can act as filler tokens raises concerns about large language models engaging in unauditable, hidden computations that are increasingly detached from the observed chain-of-thought tokens

[retrospective on aiayn](https://www.reddit.com/r/LocalLLaMA/s/kIBLCvYX5a)

[Mastering Claude's Token Limits: A Beginner's Guide](https://www.arsturn.com/blog/mastering-claudes-token-limits-a-beginners-guide)

> Every single time you hit send, the model re-reads the whole chat.

> The Golden Rule: One Task, One Chat [...] Never reuse a long chat for a new, unrelated task. 

[Gemini 2.5 Computer Use model](https://news.ycombinator.com/item?id=45507936)

[Sonet 4.5 is aware of its own context window](https://www.reddit.com/r/ClaudeAI/s/tUkzVDXu02)

[Effective context engineering for AI agents](https://news.ycombinator.com/item?id=45418251). [Embracing the parallel coding agent lifestyle](https://news.ycombinator.com/item?id=45481585).

[grouped-query attention vs multi-head attention](https://bsky.app/profile/sebastianraschka.com/post/3m2wd454k7c25)

[Reasoning LLMs are wandering solution explorers](https://news.ycombinator.com/item?id=45535425)

> LLMs are a fixed amount of compute. Complexity theory says that for harder problems we need more correlated compute. Only way for an LLM to compute "more" is to produce more and more tokens. Note that due to previous computations coming as input, it is correlated compute, just what we need.

[Vibe engineering](https://news.ycombinator.com/item?id=45503867). [Embracing the parallel coding agent lifestyle](https://news.ycombinator.com/item?id=45481585).

> I was pretty skeptical about this at first. AI-generated code needs to be reviewed, which means the natural bottleneck on all of this is how fast I can review the results. It’s tough keeping up with just a single LLM given how fast they can churn things out, where’s the benefit from running more than one at a time if it just leaves me further behind?

> If you need a reminder about how a portion of your existing system works, modern “reasoning” LLMs can provide a detailed, actionable answer in just a minute or two.

> It doesn’t matter how large your codebase is: coding agents are extremely effective with tools like grep and can follow codepaths through dozens of different files if they need to.

[LLMs are mortally terrified of exceptions](https://news.ycombinator.com/item?id=45530486)

[Two things LLM coding agents are still bad at](https://news.ycombinator.com/item?id=45523537)

[Mastering Claude's Token Limits](https://www.arsturn.com/blog/mastering-claudes-token-limits-a-beginners-guide)

[Don't parse, call](https://timkellogg.me/blog/2025/10/03/functions)

> Why Use Functions?
> Because models are trained for them. A lot. A ridiculously huge amount.

[How does gradient descent work?](https://news.ycombinator.com/item?id=45467708)

[Gemini 2.5 Computer Use model](https://news.ycombinator.com/item?id=45507936)

[How A Good Data Scientist Looks At Matrix Multiplication](https://towardsdatascience.com/how-a-good-data-scientist-looks-at-matrix-multiplication-33a3128cd1bb/). [Game Math: Alternate Views on Matrix Multiplication](https://allenchou.net/2014/02/game-math-alternate-views-on-matrix-multiplication/). [Are the columns in $AB$ linear combinations of the columns in $A$?](https://math.stackexchange.com/questions/4271937/are-the-columns-in-ab-linear-combinations-of-the-columns-in-a). [Matrix multiplication: interpreting and understanding the process - Mathematics Stack Exchange](https://math.stackexchange.com/questions/24456/matrix-multiplication-interpreting-and-understanding-the-process#24469) <- good one! [Definition of matrix-vector multiplication](https://math.stackexchange.com/questions/1623071/definition-of-matrix-vector-multiplication). [Row space and Column space and product of matrices question](https://math.stackexchange.com/questions/1163651/row-space-and-column-space-and-product-of-matrices-question). [Superpowers: How I'm using coding agents in October 2025](https://news.ycombinator.com/item?id=45547344). [neat intro](https://www.youtube.com/watch?v=1_2WXH4ar5Q).

> One simple pragmatic difference between these two equations is that the second one is a lot wider when it is fully written out.

> It seems to me the first equation "fits" more neatly on the page because we have already committed to making an equation that is four rows tall (because of the 4×4 matrix, this is unavoidable), so there is no "cost" in also making the vectors four rows tall; 

> It's also possible that the convention is influenced by the interpretation of the matrix as a transformation to be applied to the vector, along with a preference for writing the names of transformations on the left of the thing they transform 

> Standard matrix multiplication. Matrix multiplication is defined the way it is because it corresponds to composition of linear transformations. 

> And because product of matrices corresponds to composition of linear transformations, all the nice properties that composition of linear functions has will automatically also be true for product of matrices, because products of matrices is nothing more than a book-keeping device for keeping track of the composition of linear transformations.

[A new breed of analyzers](https://lobste.rs/s/bo0chl/new_breed_analyzers).

[the programmer identity crisis](https://hojberg.xyz/the-programmer-identity-crisis/)

[A History of Large Language Models](https://news.ycombinator.com/item?id=45488892)

[An illustrated introduction to linear algebra](https://news.ycombinator.com/item?id=45490713)

[the importance of question framing](https://bsky.app/profile/tedunderwood.com/post/3m2rlbps4ec2v)

[Context windows - Claude Docs](https://docs.claude.com/en/docs/build-with-claude/context-windows). [Understanding LLM Context Windows: Tokens, Attention, and Challenges](https://medium.com/@tahirbalarabe2/understanding-llm-context-windows-tokens-attention-and-challenges-c98e140f174d).

[a key skill in working effectively with coding agents](https://bsky.app/profile/simonwillison.net/post/3m2w6vqjdqs2x)

> developing an intuition for when you don't need to closely review every line of code they produce. This feels deeply uncomfortable!

[AB Matrix Multiplication as Linear Combination of Rows of B](https://www.youtube.com/watch?v=UV-RQTSe2Vw). [AB Matrix Multiplication as a Linear Combination of Columns of A](https://www.youtube.com/watch?v=IwW79VactDU). [Matrix multiplication as composition](https://www.youtube.com/watch?v=XkY2DOUCWMU).

[chatfishers](https://bsky.app/profile/youngvulgarian.marieleconte.com/post/3m2ydsiiw4s2r)

[an explanation for lay people](https://bsky.app/profile/theophite.bsky.social/post/3m33uaajwmk2t). [what attention layers do](https://bsky.app/profile/eleanor.lockhart.contact/post/3m33tz7fvd22q)

> all attention does is to calculate the relation between points in your discrete calculation and then concatenate it back onto the vector which is holding the computation which is in process.

> we then pass that vector through some layers which look very much like every other neural network. these layers are harder to explain than the attention mechanism, because we didn't really design what goes on in them. 

> we repeat this process over and over until we get close to the output layer of the model. you can think of the output layer as being a keyboard where every key is a token. (every "token" is more or less a word.) we assign a probability to every key between 0 and 1. then we roll a die and press one.

> so. as you add dimensions, spaces do not just change quantitatively; they change qualitatively. one of the ways in which they change is in how difficult it is for two lines to be perpendicular to each other. in one dimension, there is only one line. "perpendicular" is a category error.

[next token predictors](https://bsky.app/profile/gracekind.net/post/3m3br3nrfss23). [inefficient?](https://bsky.app/profile/jgrahn.bsky.social/post/3m3c5erf55s2l)

[llm course—Deep dive into Text Generation Inference with LLMs](https://huggingface.co/learn/llm-course/chapter1/8)

> When processing token N, attention doesn’t just receive information from tokens (1…N), it also receives information from intermediate representations of (1…N) at prior layers. With autoregression, this allows a model to “set up” useful representations for future generations

[Artisanal shims for the bitter lesson age](https://blog.nilenso.com/blog/2025/10/14/bitter-lesson-applied-ai/).

> The engineer that has digested the bitter lesson will instead set up an environment that can provide feedback loops to the agent. This setup is simpler and better accommodates frontier reasoning models that are scaled with reinforcement learning by getting out of their way.

[separation of concerns?](https://codemanship.wordpress.com/2025/10/17/the-ai-ready-software-developer-1-separation-of-concerns/)

[Building an Agent That Leverages Throwaway Code](https://lucumr.pocoo.org/2025/10/17/code/).

[clarifying with examples](https://bsky.app/profile/jasongorman.bsky.social/post/3m3hfa6wi3c2a)

[We’re summoning ghosts, not building animals](https://www.youtube.com/watch?v=lXUZvyajciY)

[basics of tokens (video)](https://www.youtube.com/watch?v=nKSk_TiR8YA)

[understand how context windows work](https://www.youtube.com/watch?v=-uW5-TaVXu4)

[how to draw higher-dimensional tensors](https://x.com/ezyang/status/1982132802674974964)

[i'm definitely not giving up my claude now](https://bsky.app/profile/danabra.mov/post/3m3tasjyl2s2h)

[Build individually testable chunks](https://bsky.app/profile/sigmana.bsky.social/post/3m4j62t2o6s2d)

[Setting up my YouTube knowledge base in NotebookLM](https://www.xda-developers.com/build-personal-knowledge-base-with-youtube-and-notebooklm/)

[example in math](https://bsky.app/profile/wtgowers.bsky.social/post/3m4j7do2u7k2d)

[Case Study: Debugging a Haskell space leak](https://www.well-typed.com/blog/2025/10/case-study-debugging-space-leak/)

[the lethal trifecta](https://bsky.app/profile/timkellogg.me/post/3m4pzmcjlcc2q). [New prompt injection papers: Agents Rule of Two and The Attacker Moves Second](https://simonwillison.net/2025/Nov/2/new-prompt-injection-papers/).

[tao — Mathematical exploration and discovery at scale](https://news.ycombinator.com/item?id=45833162)

> AlphaEvolve does not evolve the score function inputs directly, but uses an LLM to evolve computer code (often written in a standard language such as Python) which will in turn be run to generate the inputs that one tests the score function on. This reflects the belief that in many cases, the extremizing inputs will not simply be an arbitrary-looking string of numbers, but will often have some structure that can be efficiently described, or at least approximated, by a relatively short piece of code.

[Claude Code 2.0 Cheatsheet](https://www.reddit.com/r/ClaudeAI/comments/1osgpit/claude_code_20_cheatsheet_pdf_png/)

[belief](https://bsky.app/profile/tedunderwood.com/post/3m5cnts6lfk25)

[Structured outputs on the Claude Developer Platform](https://www.claude.com/blog/structured-outputs-on-the-claude-developer-platform). [hn](https://news.ycombinator.com/item?id=45930598).

[Skills explained: How Skills compares to prompts, Projects, MCP, and subagents](https://www.claude.com/blog/skills-explained)

[Code execution with MCP: Building more efficient agents](https://www.anthropic.com/engineering/code-execution-with-mcp)

[emoji game](https://bsky.app/profile/ed3d.net/post/3m5k73q4f722b)

[Understanding neural networks through sparse circuits](https://openai.com/index/understanding-neural-networks-through-sparse-circuits/)

[spec-driven development](https://news.ycombinator.com/item?id=45935763)

[Building out your agents really feels like staffing a software team](https://www.reddit.com/r/ClaudeAI/comments/1oux9ab/agents_are_life/)

[not a success](https://www.reddit.com/r/ClaudeAI/s/nbeEGqTQfZ). [a success](https://bsky.app/profile/coldfusion.bsky.social/post/3m4ysbwxr3s2l)

[write an agent](https://news.ycombinator.com/item?id=45840088)

[encouraging best practices?](https://bsky.app/profile/gordon.bsky.social/post/3m4x4j7ri7c2s)

> "wow, I really underestimated how many things are trivially fact-checkable but hard to surface"

[LLMs and new programming languages](https://bsky.app/profile/simonwillison.net/post/3m52hvq5ej22m)

[generative UI](https://research.google/blog/generative-ui-a-rich-custom-visual-interactive-user-experience-for-any-prompt/)

[modern LLMs](https://bsky.app/profile/simonwillison.net/post/3m6n5mdnlvc2w)

[pre-theoretic phase](https://bsky.app/profile/tedunderwood.com/post/3m6zzkrwbk22u)

[good with animals](https://bsky.app/profile/tznkai.bsky.social/post/3m7ko7c6qsk26) and [words](https://bsky.app/profile/golikehellmachine.com/post/3m7hemrhl4k2d).

[Traditional ML is dead and I’m pissed about it](https://www.reddit.com/r/learnmachinelearning/comments/1pilr8z/rant_traditional_ml_is_dead_and_im_pissed_about_it/)

[I cannot, for the life of me, understand the value of MCPs](https://www.reddit.com/r/ClaudeAI/comments/1pjpbji/i_cannot_for_the_life_of_me_understand_the_value/)

["that looks like a fever dream"](https://bsky.app/profile/moonjam.com/post/3m7i7onxvrc2w)

[nihilism follows](https://bsky.app/profile/peligrietzer.bsky.social/post/3m7nw7j3nhk2u)

[OpenAI are quietly adopting skills](https://news.ycombinator.com/item?id=46250332)

[useful patterns for building HTML tools](https://simonwillison.net/2025/Dec/10/html-tools/). [hn](https://news.ycombinator.com/item?id=46223882).

[Weird Generalization and Inductive Backdoors](https://arxiv.org/abs/2512.09742).

[from GIMP to Gemini](https://bsky.app/profile/moultano.bsky.social/post/3ma5zmybnak24)

[code that is proven to work](https://news.ycombinator.com/item?id=46313297)

[Agent Skills is now an open standard](https://news.ycombinator.com/item?id=46315414)

[claude code](https://youtu.be/kZ-zzHVUrO4). [2](https://youtu.be/altX5elI-1k). [3](https://youtu.be/QlWyrYuEC84).

[claude - Understanding Usage and Length Limits](https://support.claude.com/en/articles/11647753-understanding-usage-and-length-limits)

> Utilize projects effectively: Projects use retrieval-augmented generation (RAG), which allows Claude to work with larger amounts of information more efficiently by only loading relevant content into the context window.

[claude code docs](https://code.claude.com/docs/en/overview)

[Use Claude Code in VS Code](https://code.claude.com/docs/en/vs-code)

[why claude desktop?](https://www.reddit.com/r/ClaudeAI/comments/1lbajzq/what_is_the_purpose_of_claude_desktop/?show=original)

[Anthropic's SQLite MCP Server: A Deep Dive for AI Engineers](https://skywork.ai/skypage/en/anthropic-sqlite-mcp-server-ai-engineers/1977590535559376896). [video](https://www.youtube.com/watch?v=wxCCzo9dGj0).

[Claude ultrathink](https://simonwillison.net/2025/Apr/19/claude-code-best-practices/). [Best practices for agentic coding](https://www.anthropic.com/engineering/claude-code-best-practices). [hn](https://news.ycombinator.com/item?id=43739997). 

> Your CLAUDE.md files become part of Claude’s prompts, so they should be refined like any frequently used prompt. A common mistake is adding extensive content without iterating on its effectiveness.

[claude slash commands](https://code.claude.com/docs/en/slash-commands)

> https://code.claude.com/docs/en/slash-commands#custom-slash-commands

[skills come to Codex](https://news.ycombinator.com/item?id=46334424)

> Easy to author (at its most basic, just a markdown file), context efficient by default (only preloads yaml front-matter, can lazy load more markdown files as needed), can piggyback on top of existing tooling (for instance, instead of the GitHub MCP, you just make a skill describing how to use the `gh` cli).

[Writing a good CLAUDE.md](https://www.humanlayer.dev/blog/writing-a-good-claude-md)

[claude custom subagents](https://blog.sshh.io/p/how-i-use-every-claude-code-feature)

> On paper, custom subagents are Claude Code’s most powerful feature for context management. The pitch is simple: a complex task requires X tokens of input context (e.g., how to run tests), accumulates Y tokens of working context, and produces a Z token answer. Running N tasks means (X + Y + Z) * N tokens in your main window.

> The subagent solution is to farm out the (X + Y) * N work to specialized agents, which only return the final Z token answers, keeping your main context clean.

> My preferred alternative is to use Claude’s built-in Task(...) feature to spawn clones of the general agent.

> I put all my key context in the CLAUDE.md. Then, I let the main agent decide when and how to delegate work to copies of itself. This gives me all the context-saving benefits of subagents without the drawbacks. The agent manages its own orchestration dynamically.

> In my “Building Multi-Agent Systems (Part 2)” post, I called this the “Master-Clone” architecture, and I strongly prefer it over the “Lead-Specialist” model that custom subagents encourage.

[Use Claude Code in VS Code](https://code.claude.com/docs/en/vs-code#run-cli-in-vs-code)

- Interesting that, after connecting with /ide, a selection in the IDE shows a message like "11 lines selected" on the terminal. 

Claude Code: "I can see the pattern".

Claude Code: Hit Enter to queue up additional messages while Claude is working.

[A guide to local coding models](https://news.ycombinator.com/item?id=46348329). ["Something tells me your modules might be too big and need refactoring."](https://hachyderm.io/@DiazCarrete/115767659645415593). [h](https://hachyderm.io/@DiazCarrete/115767659645415593).

[Scaling LLMs to larger codebases](https://blog.kierangill.xyz/oversight-and-guidance). [hn](https://news.ycombinator.com/item?id=46354970).

[Effective harnesses for long-running agents \ Anthropic](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents).

[Building an AI agent inside a 7-year old Rails application](https://catalinionescu.dev/ai-agent/building-ai-agent-part-1/)

[bad argument](https://bsky.app/profile/segyges.bsky.social/post/3mauciz6fes2n). [more](https://bsky.app/profile/atticusgf.bsky.social/post/3mauihcqafs2k).

[AI Haskell generation](https://discourse.haskell.org/t/ai-haskell-generation/10378/37). [2](https://bsky.app/profile/ocramz.bsky.social/post/3mbduddmd5s2k).

> In Haskell we have many fine tools for keeping the LLM honest, and basically deploying them all became much cheaper now too: “enable -Wall -Werror and fix all resulting breakage“, “write property tests for this invariant“, and so on.

[2025 year in LLMs](https://news.ycombinator.com/item?id=46449643)

[AI is forcing us to write good code](https://news.ycombinator.com/item?id=46424200)

[memory is poison](https://bsky.app/profile/theophite.bsky.social/post/3mbcumcgctc2m). [more on memory](https://bsky.app/profile/timkellogg.me/post/3mfzbheyc4k2p).

[Adjacent Possible](https://bsky.app/profile/gracekind.net/post/3mbmelyjink2q)

[bespoke software is the future](https://lobste.rs/s/0r8fgx/bespoke_software_is_future)

[Claude Code Sub-Agents: The Unsung Heroes of Context Management](https://www.linkedin.com/pulse/claude-code-sub-agents-unsung-heroes-context-sam-gaddis-ylcac)

[Mastering Git Worktrees with Claude Code for Parallel Development Workflow](https://dogukantuna.me/blog/mastering-git-worktrees-with-claude-code)

[Neural Networks: Zero to Hero](https://news.ycombinator.com/item?id=46485090)

[subagents](https://code.claude.com/docs/en/sub-agents)

> Subagents are pre-configured AI personalities that Claude Code can delegate tasks to. 

> When Claude Code encounters a task that matches a subagent’s expertise, it can delegate that task to the specialized subagent, which works independently and returns results.

[Ship working code while you sleep](https://www.youtube.com/watch?v=_IK18goX4X8)

[Getting started with Claude for software development](https://steveklabnik.com/writing/getting-started-with-claude-for-software-development/). [post](https://bsky.app/profile/steveklabnik.com/post/3mbu3gbqrwk2y). ["grief"](https://blog.pragmaticengineer.com/the-grief-when-ai-writes-most-of-the-code/). [post](https://bsky.app/profile/gergely.pragmaticengineer.com/post/3mbu5i273zs2s). [gravity well](https://bsky.app/profile/daniloc.xyz/post/3mbtsh4wyzc2l). 

[Prompting 101: Show, don’t tell](https://www.haskellforall.com/2026/01/prompting-101-show-dont-tell.html). [lobsters](https://lobste.rs/s/zdwvdw/prompting_101_show_don_t_tell).

[progression](https://bsky.app/profile/gracekind.net/post/3mbz4pxtklc2c)

[Claude Agent SDK [Full Workshop]](https://www.youtube.com/watch?v=TqC1qOfiVcQ)

[having programmed](https://bsky.app/profile/ed3d.net/post/3mc3ptgsmxk2x)

[anti-anti-ai](https://lobste.rs/s/cmsfbu/don_t_fall_into_anti_ai_hype)

[The /llms.txt file](https://llmstxt.org/)

> Tool use
>   ide - getDiagnostics(uri: "/.../Api/Server.hs") (MCP)
>   Get language diagnostics from VS Code

[Opus now on Pro](https://www.reddit.com/r/ClaudeAI/comments/1pdf3zx/claude_opus_45_is_now_available_in_claude_code/)

[Using Haskell embedded DSLs to provide LLMs with tool use surfaces](https://bsky.app/profile/hikikomorphism.bsky.social/post/3mc6cmy3hz22m)

[frontend harder for AI?](https://www.youtube.com/watch?v=pSritFeoYFo)

[reasonless intermediate tokens](https://bsky.app/profile/vcarchidi.bsky.social/post/3mcdfrm2xtk2c). [paper](https://arxiv.org/abs/2505.13775).

[claude hole](https://www.reddit.com/r/sre/comments/1qbd255/new_term_claude_hole/)

[programming evolved](https://news.ycombinator.com/item?id=46632039)

[not yet there](https://news.ycombinator.com/item?id=46618042)

[gas town](https://steveklabnik.com/writing/how-to-think-about-gas-town/)

[Most usage is for debugging and helping understand existing code](https://martinfowler.com/fragments/2026-01-08.html)

[Structured LLM outputs](https://nanonets.com/cookbooks/structured-llm-outputs). [hn](https://news.ycombinator.com/item?id=46635309).

[RIP to ultrathink](https://www.reddit.com/r/ClaudeAI/s/uSd8TgIR02)

[Reading across books with Claude Code](https://news.ycombinator.com/item?id=46650347)

[Cutting LLM token Usage by ~80% using REPL driven document analysis](https://lobste.rs/s/xankns/cutting_llm_token_usage_by_80_using_repl)

[agent hype](https://bsky.app/profile/daniloc.xyz/post/3mcn3666gys26)

[the limiting factor for general-purpose agents is the legibility of their environments, and the strength of their interfaces](https://news.ycombinator.com/item?id=46588972)

[The unreasonable effectiveness of pattern matching](https://arxiv.org/abs/2601.11432). [post](https://bsky.app/profile/glupyan.bsky.social/post/3mcqp3z26gs2f).

[good error messages for LLMs](https://bsky.app/profile/shriram.bsky.social/post/3mcxmazstak25)

[the days of humans reading code are done](https://bsky.app/profile/atticusgf.bsky.social/post/3mcxa6yhzuc2x)

[Claude's soul](https://bsky.app/profile/hotrollhottakes.bsky.social/post/3mcxm4kyo4s2p). [more](https://bsky.app/profile/tedunderwood.com/post/3mcxluqp3ic2m). [shoggoth Claude](https://bsky.app/profile/norvid-studies.bsky.social/post/3mcxlha4gnc2m). [reprogrammed](https://bsky.app/profile/norvid-studies.bsky.social/post/3mcx2cvbslk2h).

[source code will be like assembly](https://bsky.app/profile/davidcrespo.bsky.social/post/3mcxdimjul22v).

[many Claude instances](https://bsky.app/profile/vgel.me/post/3mcyfisvuus26)

[visualizing pipelines](https://www.linkedin.com/posts/gunnar-morling_flink-activity-7420456002501746688-i2Lu)

[A few random notes from Claude coding quite a bit last few weeks](https://news.ycombinator.com/item?id=46771564).

[Agentic development basics](https://bsky.app/profile/steveklabnik.com/post/3mcznckciyk2e). [the most important thing](https://bsky.app/profile/steveklabnik.com/post/3mdg6nftkm22k).

[lecture notes to slides](https://bsky.app/profile/eugenevinitsky.bsky.social/post/3mdlmi3d5qk22)

[making the product legible](https://bsky.app/profile/ed3d.net/post/3mdlmva3zps2n)

[project Genie](https://news.ycombinator.com/item?id=46812933)

[moltbook](https://news.ycombinator.com/item?id=46820360)

[AGENTS.md outperforms skills in our agent evals](https://news.ycombinator.com/item?id=46809708).

[impact in learning](https://news.ycombinator.com/item?id=46820924)

[prompt requests](https://bsky.app/profile/gergely.pragmaticengineer.com/post/3mdrqd5v3i22p)

[10 Claude Code tips](https://www.reddit.com/r/ClaudeAI/s/FY7nDCnGbR).

[What I learned building an opinionated and minimal coding agent](https://mariozechner.at/posts/2025-11-30-pi-coding-agent/). [hn](https://news.ycombinator.com/item?id=46844822).

[How I Stopped Babysitting Claude Code (And Started Walking Away)](https://xr0am.substack.com/p/how-i-stopped-babysitting-claude)

[epistemological fault lines](https://bsky.app/profile/vcarchidi.bsky.social/post/3me2m6ca5ss2s)

[the KV cache](https://bsky.app/profile/timfduffy.com/post/3lxl6pyfxpc2v)

[I miss thinking hard](https://news.ycombinator.com/item?id=46881264)

[Expensively Quadratic: the LLM Agent Cost Curve](https://lobste.rs/s/0stawc/expensively_quadratic_llm_agent_cost)

[AI is killing B2B SaaS](https://news.ycombinator.com/item?id=46888441)

[regain control](https://bsky.app/profile/kelseyhightower.com/post/3me55kymqkc2h). [home-cooked software](https://maggieappleton.com/home-cooked-software).

[my AI adoption journey](https://news.ycombinator.com/item?id=46903558)

[Prompt Augmentation Scales up GRPO Training on Mathematical Reasoning](https://arxiv.org/abs/2602.03190). [Mitigating Conversational Inertia in Multi-Turn Agents](https://arxiv.org/abs/2602.03664).

[Introducing Claude Opus 4.6 and agent teams](https://www.anthropic.com/news/claude-opus-4-6). [HN](https://news.ycombinator.com/item?id=46902223).

> the idea that anytime you find an agent makes a mistake, you take the time to engineer a solution such that the agent never makes that mistake again.

> If an agent isn't running, I ask myself "is there something an agent could be doing for me right now?"

[Orchestrate teams of Claude Code sessions](https://code.claude.com/docs/en/agent-teams).

[Is the Claude-Code-Guide agent a new thing?](https://www.reddit.com/r/ClaudeAI/comments/1p9p2cb/is_the_claudecodeguide_agent_a_new_thing/)

[Exploring new worlds with Genie 3](https://www.fofr.ai/genie-3)

[cc - [FEATURE]: Better controls/UX for queued messages.](https://github.com/anomalyco/opencode/issues/8685).

[Coding agents have replaced every framework I used](https://blog.alaindichiappari.dev/p/software-engineering-is-back). [How to effectively write quality code with AI](https://news.ycombinator.com/item?id=46916586). [LLMs could be, but shouldn't be compilers](https://alperenkeles.com/posts/llms-could-be-but-shouldnt-be-compilers/).

[software factory](https://bsky.app/profile/simonwillison.net/post/3mebr2ljx5c2m)

[llms in security](https://addisoncrump.info/research/a-horrible-conclusion/)

[the maintainer is doing agentic coding through a shitty UX](https://bsky.app/profile/fullmoon.id/post/3meadfaulhk2s)

[Reinforcement Learning from Human Feedback book](https://rlhfbook.com/). [hn](https://news.ycombinator.com/item?id=46923463).

[Waymo world model](https://news.ycombinator.com/item?id=46914785)

[the new Fabio is Claude](https://www.nytimes.com/2026/02/08/business/the-new-fabio-is-claude.html)

[paradoxes](https://bsky.app/profile/jomichell.bsky.social/post/3medtnjgjdk2a)

[kv-caching](https://huggingface.co/blog/not-lain/kv-caching). [video](https://www.youtube.com/watch?v=gpp57x_z_Jg). [Attention in transformers, step-by-step](https://www.youtube.com/watch?v=eMlx5fFNoYc&t=16s).

[llms and stories](https://bsky.app/profile/hotrollhottakes.bsky.social/post/3mehnwtv5w224)

[harness engineering](https://bsky.app/profile/steveklabnik.com/post/3meqvs4xxtc25)

[more FOMO](https://bsky.app/profile/carnage4life.bsky.social/post/3metebrbdek2o). [rodney](https://bsky.app/profile/johnwards.bsky.social/post/3metevanvuc2j).

[Coding agents as the new compilers](https://www.anildash.com/2026/02/11/coding-agents-as-the-new-compilers/)

[factorio analogy](https://bsky.app/profile/thebadcode.com/post/3metmlyae6c2z)

[quamina + claude](https://hachyderm.io/@icing@chaos.social/116074067716903149)

[Two different tricks for fast LLM inference](https://www.seangoedecke.com/fast-llm-inference/)

[cc success story](https://bsky.app/profile/jdcmedlock.bsky.social/post/3mewjsi4mm22s)

[claude hiding stuff](https://news.ycombinator.com/item?id=47033622)

[should I walk or drive?](https://news.ycombinator.com/item?id=47031580)

[claude anecdotes](https://bsky.app/profile/jomichell.bsky.social/post/3mf3irfgaec2i)

[AI has fixed my productivity](https://blog.dmcc.io/journal/ai-has-fixed-my-productivity/)

[bounding boxes](https://bsky.app/profile/phasebinary.bsky.social/post/3mfa4lxk5ms2a)

[AI made coding more enjoyable](https://news.ycombinator.com/item?id=47075400)

[lower performance in multi-turn conversations](https://bsky.app/profile/peark.es/post/3mf5r5h5pas2e)

[generalist intro to CC](https://bsky.app/profile/benansell.bsky.social/post/3mf7gzf5jrc2l)

[microgpt](http://karpathy.github.io/2026/02/12/microgpt/). [hn](https://news.ycombinator.com/item?id=47202708)

[It's an Exoskeleton.](https://www.kasava.dev/blog/ai-as-exoskeleton)

[Level of Detail](https://phinze.com/writing/level-of-detail)

[AI makes you boring](https://www.marginalia.nu/log/a_132_ai_bores/). [hn](https://news.ycombinator.com/item?id=47076966).

[Separation of planning and execution](https://news.ycombinator.com/item?id=47106686)

[hypotethical example of vibecoding slack](https://news.ycombinator.com/item?id=47110188)

[Writing about Agentic Engineering Patterns](https://simonwillison.net/2026/Feb/23/agentic-engineering-patterns/)

[commands vs. skills in Claude](https://bsky.app/profile/ed3d.net/post/3mfn7sy2tjs2n)

[cli and tmux](https://bsky.app/profile/v21.bsky.social/post/3mfondnxclc2s). [tweet](https://bsky.app/profile/grimalkina.bsky.social/post/3mfon2azxvs2w).

[Reducing Friction in AI-Assisted Development](https://martinfowler.com/articles/reduce-friction-ai/). [Knowledge Priming](https://www.martinfowler.com/articles/reduce-friction-ai/knowledge-priming.html). [LLM=True](https://blog.codemine.be/posts/2026/20260222-be-quiet/). [hn](https://news.ycombinator.com/item?id=47149151). [Making MCP cheaper via CLI](https://news.ycombinator.com/item?id=47157398). [Your codebase is NOT ready for AI](https://www.youtube.com/watch?v=uC44zFz7JSM). [Stop Burning Your Context Window](https://news.ycombinator.com/item?id=47193064). [method actor](https://bsky.app/profile/tznkai.bsky.social/post/3mgafostxic2c). [Intelligence is a commodity. Context is the real AI Moat](https://news.ycombinator.com/item?id=47205009). [Zero-Waste Agentic RAG](https://towardsdatascience.com/zero-waste-agentic-rag-designing-caching-architectures-to-minimize-latency-and-llm-costs-at-scale/)

> Then a brick hits you in the face when it dawns on you that all of our tools are dumping crazy amounts of non-relevant context into stdout thereby polluting your context windows.

[Nano Banana 2](https://news.ycombinator.com/item?id=47167858)

[costs](https://bsky.app/profile/regimecpa.bsky.social/post/3mfx7swr5uc2v)

[Evaluating AGENTS.md: are they helpful for coding agents?](https://arxiv.org/abs/2602.11988). [hn](https://news.ycombinator.com/item?id=47034087).

[I'm using claude --worktree for everything now](https://www.youtube.com/watch?v=yv8VZpov8bk). [worktree tips](https://www.reddit.com/r/ClaudeAI/comments/1rae05r/5_claude_code_worktree_tips_from_creator_of/)

> [6:40] subagents now can use worktrees on their own now?

> Migrate ... to ... . Batch up the changes and launch 10 parallel agents with worktree isolation. Make sure each agent tests its changes end to end, then have it put a PR.

[Anthropic academy](https://www.reddit.com/r/ClaudeAI/comments/1rh92yp/anthropic_has_opened_up_its_entire_educational/)

[How to actually force Claude Code to use the right CLI (without CLAUDE.md)](https://www.youtube.com/watch?v=3CSi8QAoN-s).

> negative instructions are bad [?]

> the solution involves the PreToolUse hook.

[Mitchell Hashimoto’s new way of writing code](https://www.youtube.com/watch?v=WjckELpzLOU)

[for learning](https://bsky.app/profile/steveklabnik.com/post/3mfz4l6ej5s2m)

[wake up and check the agents](https://bsky.app/profile/bruces.bsky.social/post/3mg563ldgcc26)

[Agentic Engineering Patterns](https://news.ycombinator.com/item?id=47243272).

[mocking something up quickly](https://bsky.app/profile/spavel.bsky.social/post/3mgfq2molsc23)

[gh command vs. GitHub MCP](https://www.reddit.com/r/ClaudeCode/comments/1r53lqr/is_github_mcp_useful_or_is_it_better_to_just_use/)

[steering it intentionally, accidental complexity](https://bsky.app/profile/danabra.mov/post/3mggtjecjec2d). [acceptance criteria](https://news.ycombinator.com/item?id=47283337). [How to Create Production-Ready Code with Claude Code](https://towardsdatascience.com/how-to-create-production-ready-code-with-claude-code/)

[LLM Writing Tropes.md](https://news.ycombinator.com/item?id=47291513)

[Claude n Haskell](https://www.reddit.com/r/haskell/comments/1rq5elw/teaching_claude_to_be_lazy/). [#2](https://discourse.haskell.org/t/yet-another-opinion-on-llms-hasufells-blog/13775/8?u=danidiaz). [#3](https://discourse.haskell.org/t/yet-another-opinion-on-llms-hasufells-blog/13775/11?u=danidiaz).

> Claude Code works really well with tightly scoped issues, lots of tests and
> examples, and good safety guardrails. I asked it to make cabal faster, and
> taught it how to run cabal with debug logs, timings, and then to build a
> profiled version of it. Then it looped for a bit

[making Claude write the tests](https://news.ycombinator.com/item?id=47327559)

[AI should help us produce better code](https://simonwillison.net/guides/agentic-engineering-patterns/better-code/). [lobsters](https://lobste.rs/s/tiktds/ai_should_help_us_produce_better_code). [red-green tdd](https://simonwillison.net/guides/agentic-engineering-patterns/red-green-tdd/).

[will MCP be dead soon?](https://www.reddit.com/r/ClaudeCode/s/WfwHSdfbsZ). [Browser DevTools MCP vs Playwright MCP](https://www.reddit.com/r/mcp/s/u0y0bTGGwv). [don't simplity mimic your API](https://bsky.app/profile/jeremymorrell.dev/post/3mh33ct7g6c24).

[divide-and-conquer](https://bsky.app/profile/hikikomorphism.bsky.social/post/3mgvmkdnywk25). [more](https://bsky.app/profile/danabra.mov/post/3mgufcfmz522j).

[ai and the command-line](https://bsky.app/profile/theregister.com/post/3mgtv2f5xdn2u). [TUIs winning again, for now](https://www.reddit.com/r/ExperiencedDevs/s/7YIXnMk7Fc). [Using tmux with Claude Code](https://hboon.com/using-tmux-with-claude-code/).

[AI should help us produce better code](https://lobste.rs/s/tiktds/ai_should_help_us_produce_better_code)

[Evaluating Agent Capabilities in Maintaining Codebases via CI](https://news.ycombinator.com/item?id=47295537) 

[LLMs work best when the user defines their acceptance criteria first](https://news.ycombinator.com/item?id=47283337)

[agents that run while I sleep](https://news.ycombinator.com/item?id=47327559)

[We Might All Be AI Engineers Now](https://news.ycombinator.com/item?id=47272734)

[adversarial verification and code review](https://bsky.app/profile/hikikomorphism.bsky.social/post/3mg7ej2q2ns23)

[Orchestrate teams of Claude Code sessions](https://code.claude.com/docs/en/agent-teams)

[microGPT](https://bsky.app/profile/artjomshl.bsky.social/post/3mftwuosox226). [microGPT visualized](https://bsky.app/profile/jtauber.com/post/3mfxw3j6io22s)

[securing mcp](https://blog.ogwilliam.com/post/secure-model-context-protocol-mcp-guide.html). [more](https://towardsdatascience.com/the-mcp-security-survival-guide-best-practices-pitfalls-and-real-world-lessons/). [on security](https://bsky.app/profile/den.dev/post/3mh25idubis27). [mcp](https://news.ycombinator.com/item?id=47400261)

[1M context](https://news.ycombinator.com/item?id=47367129)

[agentic engineering video](https://simonwillison.net/2026/Mar/14/pragmatic-summit/)

[Software Bonkers](https://craigmod.com/essays/software_bonkers/)

[A sufficiently detailed spec is code](https://haskellforall.com/2026/03/a-sufficiently-detailed-spec-is-code). [post](https://bsky.app/profile/fullmoon.id/post/3mhb5v3scgk2g). [hn](https://news.ycombinator.com/item?id=47434047)

[The fastest way to feed ghc type errors to LLM](https://discourse.haskell.org/t/the-fastest-way-to-feed-ghc-type-errors-to-llm/13827)

[how coding agents work under the hood](https://bsky.app/profile/simonwillison.net/post/3mh6myiuavc2e)

[cc - plugins refrence](https://code.claude.com/docs/en/plugins-reference). [cc - Create and distribute a plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces). [code intelligence](https://code.claude.com/docs/en/discover-plugins#code-intelligence)

[bundled skills](https://code.claude.com/docs/en/skills#bundled-skills)

> Bundled skills ship with Claude Code and are available in every session. Unlike built-in commands, which execute fixed logic directly, bundled skills are prompt-based: they give Claude a detailed playbook and let it orchestrate the work using its tools. This means bundled skills can spawn parallel agents, read files, and adapt to your codebase.

[cc built-in commands](https://code.claude.com/docs/en/commands). [vim mode](https://code.claude.com/docs/en/interactive-mode#vim-editor-mode). [background mode](https://code.claude.com/docs/en/interactive-mode#how-backgrounding-works). [Code Review](https://code.claude.com/docs/en/code-review).

> /vim
> /branch /fork
> /rewind
> /copy
> /hooks
> /voice
> 

[yet another 'how I use cc'](https://news.ycombinator.com/item?id=47494890). [cc cheat sheet](https://news.ycombinator.com/item?id=47495527).

[Bootstrapping XML schema definitions with Claude Opus 4.6](https://discourse.haskell.org/t/bootstrapping-xml-schema-definitions-with-claude-opus-4-6-a-case-study-the-good-the-bad-and-the-ugly/13853). [LLMs lie to you](https://www.youtube.com/watch?v=9VNG0h4pLh0).

[cc remote control](https://code.claude.com/docs/en/remote-control). [dispatch](https://code.claude.com/docs/en/desktop?utm_source=it&utm_medium=email&utm_campaign=2026_Q1_Dispatch_Computer_Use_Launch_on_CC&utm_term=claude_code&campaignId=17409921&utm_content=inline_link#sessions-from-dispatch). [/loop](https://code.claude.com/docs/en/scheduled-tasks?utm_source=it&utm_medium=email&utm_campaign=2026_Q1_Dispatch_Computer_Use_Launch_on_CC&utm_term=claude_code&campaignId=17409921&utm_content=inline_link#sessions-from-dispatch). [agent containment](https://news.ycombinator.com/item?id=47550282)

[ the answers are implicit in the questions](https://bsky.app/profile/gracekind.net/post/3micestq6mk2e)

[Simple self-distillation improves code generation](https://news.ycombinator.com/item?id=47637757)

[the commons](https://bsky.app/profile/cataranea.bsky.social/post/3m2uveqjxfs2j)

[why open protocols](https://bsky.app/profile/werd.io/post/3mjjwnblwac23)

[before the brain turns to mush](https://backofmind.substack.com/p/the-most-important-number)

[the technological turn](https://bsky.app/profile/fennert.bsky.social/post/3mjowhkhsxc2g)

[Claude design](https://news.ycombinator.com/item?id=47806725)

[generated codebases](https://www.reddit.com/r/ExperiencedDevs/comments/1sosciu/saving_challenging_projects_was_my_niche_but_ai/)

> Human-written clusterfucks and spaghetti codebases still have SOME signs of a human thought process. No matter how wrong it is, there IS a path. Until recently, I was always positive that the rabbit hole had an end. There was an immense amount of satisfaction that came from progressively discovering someone's thought process as they went down the wrong path.

> AI-written codebases, though, are just completely incomprehensible to me and make no sense most of the time. They are completely unpredictable and act like a triple pendulum. It’s really hard to describe the experience of diving deep into one of these.

> The best way I can put it is: AI-generated code is like a thousand people were assigned to a task, and for every single line, the current writer just passed the task to the next person. There is no plan, architecture or underlying logic at all. The code doesn't feel built with purpose; it feels like just a big collection of fragments that happen to be in the same place. It’s... just there, sometimes completely unused.

[when](https://bsky.app/profile/carnage4life.bsky.social/post/3mjsccevh4c2p)

[is RAG dead?](https://bsky.app/profile/sungkim.bsky.social/post/3mk7dm5kuds2i)

[the cost of slow convos](https://news.ycombinator.com/item?id=47880089)

> Normally, when you have a conversation with Claude Code, if your convo has N messages, then (N-1) messages hit prompt cache -- everything but the latest message.

> The challenge is: when you let a session idle for >1 hour, when you come back to it and send a prompt, it will be a full cache miss, all N messages. We noticed that this corner case led to outsized token costs for users. In an extreme case, if you had 900k tokens in your context window, then idled for an hour, then sent a message, that would be >900k tokens written to cache all at once, which would eat up a significant % of your rate limits, especially for Pro users.

[do not write code](https://bsky.app/profile/daniloc.xyz/post/3mcn43rvcxk26)

[careful](https://bsky.app/profile/phasebinary.bsky.social/post/3mkxqjdoksc2o)

[lack of structure in AI-generated text](https://bsky.app/profile/kaffeehaus.bsky.social/post/3mkvfqtmc422b). [more](https://bsky.app/profile/kaffeehaus.bsky.social/post/3mkx3jasnos2n).

[vibecoding stuff](https://bsky.app/profile/jomichell.bsky.social/post/3mkzp7u3yoc2g)

[LLM etiquette](https://discourse.haskell.org/t/anti-llm-sentiment-considered-harmful/14008/93). [more](https://news.ycombinator.com/item?id=48072059).

> On complex problems with lengthy proofs, the first step that I would have done is to ask 5.5 pro in a new, unrelated, session, to be very critical, to try to find flaws in the arguments.

> And certainly not to send it to a fellow colleague to ask its opinion first.

[A recent experience with ChatGPT 5.5 Pro](https://news.ycombinator.com/item?id=48071262)

[workflows](https://bsky.app/profile/beijingpalmer.bsky.social/post/3mlewfs2wak25). [photo editing](https://bsky.app/profile/tjmzj.bsky.social/post/3mlf5nuqfes2m)

[Using Claude Code: The unreasonable effectiveness of HTML](https://news.ycombinator.com/item?id=48071940). [page](https://thariqs.github.io/html-effectiveness/). [more](https://simonwillison.net/2026/May/8/unreasonable-effectiveness-of-html/). [html tools](https://simonwillison.net/2025/Dec/10/html-tools/).

[LLMs Corrupt Your Documents When You Delegate](https://news.ycombinator.com/item?id=48073246)

[get gud](https://bsky.app/profile/fakegreekgrill.bsky.social/post/3mllvoi7rn22m)

[drama](https://news.ycombinator.com/item?id=48095550)

[back to doing it by hand](https://blog.k10s.dev/im-going-back-to-writing-code-by-hand/)

> If your AI doesn't generate this pattern by default, the directive makes it the only legal option.

[Hybrid Search and Re-Ranking in Production RAG](https://towardsdatascience.com/hybrid-search-and-re-ranking-in-production-rag/)

[the need for taste](https://www.reddit.com/r/webdev/comments/1tddd5b/comment/olzppua/)

[securing vibecoded apps](https://www.reddit.com/r/devops/comments/1td7mxp/how_are_you_securing_aigenerated_vibecoded/)

[How Claude Code works in large codebases](https://news.ycombinator.com/item?id=48144494)

> That being said, your remark is right and for well organised smaller repo’s there’s better tooing it can and should use. But I think it does, at least Codex does is my case so I guess Claude does it to. For example Codex use ‘go doc’ first before doing greps.

> But real software quality problems often arise from many small, individually reasonable decisions that collectively produce bad outcomes. No single one is obviously "the fault." In that scenario, a tool that generates low-quality building blocks piecemeal may never converge on good code, because each piece seems fine in isolation.

[terminal use](https://news.ycombinator.com/item?id=48117956)

[I'm going back to writing code by hand](https://news.ycombinator.com/item?id=48090029)

[Natural Language Autoencoders: Turning Claude's Thoughts into Text](https://news.ycombinator.com/item?id=48052537)

[reviewing text](https://bsky.app/profile/lizthegrey.com/post/3mlcnytoxa222). [finding sources](https://bsky.app/profile/omrimarian.bsky.social/post/3mly4ujnduc2p).

[maximalist approach](https://bsky.app/profile/ianbicking.org/post/3mm5nqzkko222). [how to make it work](https://bsky.app/profile/vortexegg.com/post/3mm6owyih3c2h).

[The last six months in LLMs in five minutes](https://news.ycombinator.com/item?id=48188183)

[Remarks on the disproof of the unit distance conjecture](https://bsky.app/profile/mathco-bot.bsky.social/post/3mmdt5p4ytf2z)

[slower programmer?](https://social.vivaldi.net/@RosaCtrl/116607065056817305)

[the social contract of writing](https://bsky.app/profile/jola.dev/post/3mmoh4gc5fk2c)

[over-coaching](https://bsky.app/profile/tedunderwood.com/post/3mmtfhf654c2f)

[classifier](https://bsky.app/profile/timkellogg.me/post/3mmuchxfgas2g)

[human attention is the bottleneck](https://bsky.app/profile/fullmoon.id/post/3mmtxconfjs25)

[SQLite is all you need for durable workflows](https://news.ycombinator.com/item?id=48326802)

[frozen monuments of accumulated cultural knowledge](https://bsky.app/profile/himself.bsky.social/post/3mn3onf6a3k2k)

[Domain expertise has always been the real moat](https://news.ycombinator.com/item?id=48340411)

[backpressure is all you need](https://news.ycombinator.com/item?id=48345090)

>  build enough orchestration tooling to be able to automate everything: development container bringup, building it, running the unit tests, doing integration testing, and using the software as eventually an end user. then to iterate set performance goals on an already solid basis so the automated agent ("gym") can go and iterate autonomously, and let you know when it's "done". 

> "The goal to make longer unattended sessions safe enough to be useful without fully removing the human from the loop. It should also reduce the number of low-quality PRs your teammates have to review for details the agent should have caught itself."

[The Speed of Prototyping in the Age of AI](https://news.ycombinator.com/item?id=48347153)

[CS336: Language Modeling from Scratch](https://news.ycombinator.com/item?id=48357075)

[QKV variants](https://news.ycombinator.com/item?id=48405931)

[How LLMs work](https://news.ycombinator.com/item?id=48389360). [comment](https://news.ycombinator.com/item?id=48422094).

> "Attention is all you need" is actually a bad paper if you want to learn about autoregressive LLMs specifically, because it describes a more complicated encoder-decoder architecture while modern LLMs are decoder only. So it's an unnecessarily hard way to get into the subject. "Language Models are Unsupervised Multitask Learners" is probably what you are looking for (aka the GPT-2 paper). This was the first time LLMs really showed what is possible, i.e. they can learn to generalize very well from unstructured data. So no more human labelling necessary, which until then was the primary bottleneck in ML.

[Fable](https://news.ycombinator.com/item?id=48463808). [Mythos organizations](https://bsky.app/profile/timkellogg.me/post/3miblz6dvps27)

[more fun than ever](https://martinfowler.com/fragments/2026-06-16.html)

> more fun than ever. His post lists reasons why: removing drudgery, speeding up feedback loops, reviving long abandoned projects, and exploring new technologies.

[more discipline, not less](https://charitydotwtf.substack.com/p/ai-demands-more-engineering-discipline)

[review with LLM first](https://bsky.app/profile/filippo.abyssdomain.expert/post/3moq6sdq6xk2l). [easy to stack them](https://bsky.app/profile/wryb.org/post/3moqai2o5fc2v).

[Human Judgment as a Specification](https://blog.brownplt.org/2026/06/09/pick.html)

[fuzzing themselves to an implementation](https://bsky.app/profile/patigallardo.bsky.social/post/3mopyg4t3vc2w)

[unit test for taste](https://news.ycombinator.com/item?id=48657049). [Rethinking the Value of Agent-Generated Tests for LLM-Based Software Engineering Agents](https://arxiv.org/abs/2602.07900)

[possible future](https://bsky.app/profile/quantian.bsky.social/post/3mp64pashqc2s)

[DSpark: Speculative decoding accelerates LLM inference](https://news.ycombinator.com/item?id=48696585)

[loops](https://www.reddit.com/r/ExperiencedDevs/comments/1ukttup/armin_ronacher_is_very_uneasy_about_the_agent/)

[Artificial adventures](https://www.scattered-thoughts.net/writing/artificial-adventures/)

[What Claude Code Can Do That You Haven't Tried](https://www.youtube.com/watch?v=zaDbZt40kRg)

[Coding Agent Evaluation Is Not a Benchmark Slide](https://www.the-main-thread.com/p/coding-agent-evaluation-not-benchmark-slide)

[Maintainability sensors for coding agents](https://bsky.app/profile/birgitta410.bsky.social/post/3mqjf2wjyfs2l)

[liberating](https://bsky.app/profile/jenson.org/post/3mqxzhnds422h)

[Terence Tao's ChatGPT conversation about the Jacobian Conjecture counterexample](https://news.ycombinator.com/item?id=49010345)

[Dinitz-Garg-Goemans](https://bsky.app/profile/timkellogg.me/post/3mrbmuldsns2r). [conversation](https://chatgpt.com/share/6a60b2eb-0b64-83ee-9c76-7931ca1de063).

[a computer, or a container?](https://bsky.app/profile/jeremymorrell.dev/post/3ms7fs4vn7225)

[different experience](https://bsky.app/profile/lorak.bsky.social/post/3mse7a6fxxc2m)

[Don't be a meat proxy](https://news.ycombinator.com/item?id=49151933). [more](https://www.reddit.com/r/sysadmin/comments/1vik84c/aiobsessed_coworkers_are_becoming_a_massive/). [done](https://brettcodes.com/im-done-using-ai/).

[do SE fundamentals matter anymore?](https://news.ycombinator.com/item?id=49314902). [How should coding agents reason about architecture?
](https://www.reddit.com/r/softwarearchitecture/comments/1vpo6j0/how_should_coding_agents_reason_about_architecture/).

> With generated code, the directory structure, interface design and general state management is usually a haphazard mess. 

[more working memory](https://news.ycombinator.com/item?id=49312845)

[more like that management](https://news.ycombinator.com/item?id=49309451)

[ai by hand](https://news.ycombinator.com/item?id=49300568)

[Understanding is the new bottleneck](https://news.ycombinator.com/item?id=49300568)

[DeepSeek Harness developer preview](https://news.ycombinator.com/item?id=49285244)

[Reviewing code is a skill](https://typesanitizer.com/blog/code-review.html)

[Patterns and problems in emerging multiagent systems](https://www.anthropic.com/research/multiagent-systems)

[Retire the Abstractions?](https://news.ycombinator.com/item?id=49191130)

[How Claude marks AI-generated content](https://news.ycombinator.com/item?id=49250109)

[Compression is prediction](https://news.ycombinator.com/item?id=49263497). [The Human Is the Loop](https://news.ycombinator.com/item?id=49267108).

[the model and the domain](https://bsky.app/profile/nick-tune.me/post/3mtk5zqgj222v)

[SQL context](https://bsky.app/profile/taylorbar.net/post/3mtofizzog22e)

[I'm becoming AI-blind](https://news.ycombinator.com/item?id=49386699)

[implementation is solved](https://bsky.app/profile/jefferyharrell.bsky.social/post/3muhx2b5nrk2n). [architecture, not so much](https://bsky.app/profile/mikell.bsky.social/post/3muhzbl4uws26).

[review first](https://bsky.app/profile/tef.bsky.social/post/3mutzowx7e22s)

[the value of judgement](https://bsky.app/profile/carnage4life.bsky.social/post/3muur772hf22l)

[funk](https://hachyderm.io/@chris__martin@functional.cafe/117231207264151314)

[simple or not?](https://bsky.app/profile/jefferyharrell.bsky.social/post/3muzkoqyc4s2m)

[an agentic (or adversarial) loop](https://www.youtube.com/watch?v=yMJsdBKlBM0)

[more like a control problem](https://hachyderm.io/@cford@toot.thoughtworks.com/117262887381412604)

[what to salvage](https://bsky.app/profile/danabra.mov/post/3mtujwgnnzs2f)

[RLHF](https://en.wikipedia.org/wiki/Reinforcement_learning_from_human_feedback)

[How to keep enjoying programming in a world of LLMs](https://discourse.haskell.org/t/how-to-keep-enjoying-programming-in-a-world-of-llms/14705). [How to Write with an LLM](https://news.ycombinator.com/item?id=49747070).

[LLMs in 2026 so far](https://bsky.app/profile/simonwillison.net/post/3mwluv7t57k2q)

[Stanford CME295 Transformers & LLMs | Autumn 2026 | Lecture 1 - Transformers](https://bsky.app/profile/diazcarrete.bsky.social/post/3mxmgmb36qc2m)

[/wayfinder](https://www.youtube.com/watch?v=F3lL98Pj90o)

[My old job feels distant now](https://news.ycombinator.com/item?id=50118048)

[single use(r) software](https://mastodon.gal/@luca@social.luca.run/117455226224265264)

[You could have invented transformers from memory](https://news.ycombinator.com/item?id=50122878)

[to help prototype](https://hachyderm.io/@stephaniewalter@front-end.social/117473362823917718)

[Why is AI generated language so hard to understand?](https://news.ycombinator.com/item?id=50223647)

[code mold](https://bsky.app/profile/ed3d.net/post/3myybzpvdvc2a)

[slop and taste](https://bsky.app/profile/rekmarks.com/post/3mz4j4bfudh2t). [more](https://bsky.app/profile/liasae.bsky.social/post/3mz73zircfk2y). [which ones](https://bsky.app/profile/davidcrespo.bsky.social/post/3mz72jsadfs2y).

[ouch](https://bsky.app/profile/dervine7.bsky.social/post/3mzdiridxvs2m). [2](https://bsky.app/profile/professormusgrave.bsky.social/post/3mzaiutsytk2d).

[fragile or not](https://news.ycombinator.com/item?id=50438318)

[delete most of your docs](https://www.youtube.com/shorts/Fj8DKMbdIzU). [kill your MEMORY.md](https://www.youtube.com/shorts/A0scuiiGBC4). [
How To De-Slop A Codebase Ruined By AI (with one skill)](https://www.youtube.com/watch?v=3MP8D-mdheA). [more](https://www.youtube.com/watch?v=6AgndHSkHFI). [do you need human review?](https://www.youtube.com/shorts/Yn8h5Ip-L9c).

[communication rules](https://bsky.app/profile/daniloc.xyz/post/3n3kquydrt22l)

[streaming](https://www.youtube.com/shorts/C9qjWgh7aEE)

[One-shot fifteen minute game creation as an AI benchmark](https://news.ycombinator.com/item?id=50864361)

[Claude Code bloated configuration](https://www.youtube.com/shorts/oLx4yCbeklQ)

[well-defined folders](https://bsky.app/profile/besttrousers.bsky.social/post/3n5tdwf3f722d)

[Doing more with less in the age of AI](https://lobste.rs/s/uhjlwk/doing_more_with_less_age_ai)


