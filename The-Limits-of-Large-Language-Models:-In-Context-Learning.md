

Title: The Limits of Large Language Models, Part II: In-Context Learning

TL;DR*: This article is part II of an exploration of  the challenges of Large Language Models (LLM) in terms of hallucination and model synchronicity. It introduces in-context learning as a solution and presents a project using the ChatGPT API and some Python programming to analyze and summarize biomedical literature from PubMed. The project successfully addresses hallucination and synchronicity issues, improving the reliability of LLM-generated outputs.

Introduction:

In order to unlock the promised productivity gains of Large Language Models (LLM) and in order for them to act as trusted ‘thought partners’, the phenomenon of LLM hallucination will have to be addressed. Here I'll present the results of a project I wrote in Python that demonstrates how an approach known as in-context learning addresses hallucination and one other LLM limitation which I’ll term model synchronicity or just synchronicity.

Motivation: 

In my [prior article](https://www.linkedin.com/pulse/limits-large-language-models-greg-voronin) I showed that my attempts to conduct exploratory literature searches with ChatGPT led to hallucination. This was demonstrated by the LLM responding with factually incorrect information about a mouse model of Duchenne Muscular Dystrophy and the creation of completely erroneous literature citations for dystrophic epidermolysis bullosa related queries. 

While taking the course, [ChatGPT Prompt Engineering for Developers](https://www.deeplearning.ai/short-courses/chatgpt-prompt-engineering-for-developers/), Isa and Andrew demonstrated the power of ChatGPT to conduct a sentiment analysis on a set of product reviews and customer emails with just a few lines of code using the ChatGPT API. The LLM could not have been trained on this information beforehand, but when provided the information it was able to provide an accurate summary and sentiment analysis. So by analogy, I thought if I could get the results of a PubMed literature search to ChatGPT as the product reviews and e-mails were, I would capture the power of ChatGPT to analyze and summarize information while addressing the issue of hallucination.

As a review, what is hallucination? Let’s let ChatGPT answer for itself:

‘Hallucination is a phenomenon that occurs in large language models (LLMs) and refers to their tendency to generate outputs that may appear plausible but are not factually accurate or grounded in reality. It is a significant limitation that researchers and scientists in the field are actively working to address.’

Synchronicity:

I’d like to mention another limitation of LLM. Prior to deployment, the training and fine tuning on LLM requires a significant amount of time and computer power. This means that the corpus on which LLM are trained will not be current with events, information, data and text, etc. after a certain date. Using in-context learning to ground our LLM with the most currently available data overcomes this synchronicity issue allowing the LLM to work with information generated past its training and deployment dates. 

Addressing Hallucination:

Various approaches to addressing and correcting hallucination in LLM have been proposed. Researchers are exploring methods to enhance model training with better data curation, fine-tuning strategies, and the incorporation of external knowledge sources to improve factual accuracy. All these approaches aim to mitigate hallucination and enhance the trustworthiness and reliability of LLM-generated responses, making them reliable and trustworthy in the real-world. Data curation and fine tuning are both time consuming and require significant compute time so these approaches are less accessible to average users and developers.

However, In-context learning is a technique that brings ground truth, external knowledge directly to the LLM without the need changing the base LLM. In its simplest form, data is fetched, preprocessed and fed into the LLM to use with its prompts. Further prompt engineering can be used to improve the quality of the response. More sophisticated approaches to in-context learning require the use of text embeddings and vector databases, which I won’t cover in this article. 

Project Description:

Overview & Goal: In the initial stages of an in-vivo preclinical development program, it is typical to conduct an exploratory literature search. Acting as a ‘thought partner’, LLM may be able to assist in these searches by rapidly analyzing, summarizing and refining our searches. Saving time on this routine activity is an example of how LLM may be used to increase our productivity. The ultimate  goal of this project is to present a demonstration of simple in-context learning to address the phenomenon of LLM hallucination in the case of a Biomedical database citation search.

My goal is to create a prompt that will direct ChatGPT to act as a thought partner conducting an exploratory analysis of the Biomedical literature. Given the results of a PubMed keyword search in the form of PMIDs, titles and abstracts, I would like ChatGPT to read through the abstracts and summarize them in a single paragraph. After this, I would like ChatGPT to select the 2-3 most representative abstracts so that I can pull those from PubMed to read. In order to assess my understanding, I’d like ChatGPT to come up with 3 questions for me. Finally, to help me with subsequent searches, it should suggest some refined keyword search terms.

Does this sound a bit like science fiction? Read  on . . .

The Prompt: Prompts are natural language statements provided to LLM to direct or ‘program’ them to provide a desired response. In the broadest sense a project should begin with a concept that is evaluated to ensure that an LLM approach is the best one for the use case. Once this is decided, I believe the next step is not the Python coding but the design and iterative refinement of the prompt or prompts for the project. In this case, I asked myself, “What do I do after I have the results of a keyword search in PubMed?” 

For an initial, exploratory search I usually will scan through the titles and abstracts, select a few promising ones and then skim through the articles themselves to get some insights and ideas. I’d like to be able to understand the issues discussed, so I might think through what the authors are claiming and ask myself some questions about the implications of their work. Also, as I learn more, I generally will conduct follow-up searches with improved, focused or refined search terms and then repeat the process. So this is what my prompt should direct or ‘program’ the LLM to do. This is where prompt engineering comes into play.

You can see the whole prompt on my [GitHub repo](https://github.com/lachendeKatze/LLM-Hallucination-Demo), but here is a screenshot of the prompt to help you see how we use our natural language and no special coding required:



It’s really quite amazing to ‘talk’ to a computer in your own language and have it respond in kind! You’ll see the response to a specific use of this prompt in a screenshot  below.


The Code*: For this project, I coded it entirely in Python using the Anaconda Data Science Development in a Jupyter notebook. The complete Jupyter notebook can been accessed on my GitHub repo here: 

https://github.com/lachendeKatze/LLM-Hallucination-Demo/tree/main

The code is very straightforward and I won’t go into the details here. I’ve tried to put extensive comments in the notebook cells documenting it. If you have any questions after reading through it, post a comment here or message me.

The flow of the project is:

Submit a keyword query to PubMed using specific BioPython APIs.
Retrieve the results of this query by most relevant and most recent citations.
Make a single, non redundant list of these citations.
Create a string composed of the PMID, Title and Abstract of each citation.
Provide a prompt with the citation string to ChatGPT with the ChatGPT APIs
Display the result in accordance with the summary, citation and refinement goals of the prompt.
	
If you would like to try this in your own Jupyter notebook, you will need your ChatGPT API    key and you must heed token limits. Send me a message if you want some hints on how to get started with this.

Results: Let’s see how this approach performed in an example. If you want to see the complete response please visit my [GitHub repo](https://github.com/lachendeKatze/LLM-Hallucination-Demo). In response to my keyword search, “dystrophic epidermolysis bullosa gene therapy clinical trials”, the response to my prompt 



This is a pretty good response and I would be excited to hear feedback from anyone directly involved in this field as to what they thought about. Additionally, from the 6 citations given to ChatGPT, it provided me with 3 to review and as expected with our in-context learning, all three are accurate. It’s a clean sweep, 3 for 3, unlike our previous experience where the references generated were purely hallucinations. Additionally 2 of the citations were published ‘after’ ChatGPTs 2021 training and deployments dates. 
 




Future Directions: While this approach demonstrates the ability to use in-context learning to address hallucination and synchronicity in LLM, it is limited by the amount of information that can be sent to the LLM. Part of this limit is due to the cost of using the ChatGPT API being determined by token count, both in the prompt and the response tokens. Part of this limit is due to the model having a token ingestion limit. Future iterations of this project should use text embeddings and vector databases, so that large amounts of data can be created outside of the LLM and then be pre-processed before using for in-context learning.

The approach here is a bit brittle as it locks the user into a certain approach and output format of a search. I’d like a little more flexibility to search and explore with my AI  thought partner. 

This project, while useful, should be placed behind a user-friendly interface. We should expect individuals in biomedical research to have to install the anaconda platform and the entire toolchain required to implement ideas like this. More to come . . .
 
Summary & Conclusions:

In-context learning is not guaranteed to prevent hallucination and all responses will have to be checked. To paraphrase Professor Jules White from his course, [Prompt Engineering for ChatGPT](https://www.coursera.org/learn/prompt-engineering), “. . .your expertise matters and you own the content.” However, given a factual grounding with in-context learning, we can vastly improve the results of ChatGPT’s response. We begin to see the potential of productivity gains LLM can provide and perhaps even begin to achieve some trust in the outputs of LLM.  Full adoption of LLM in biomedical use cases will require the same level of accuracy and trust in output results as any other mission critical area. 

Further Reading:

[Emerging Architectures for LLM Applications by Matt Bornstein and Rajko Radovanovic](https://a16z.com/2023/06/20/emerging-architectures-for-llm-applications/)    
[What’s next in large language model (LLM) research? Here’s what’s coming down the ML pike](https://venturebeat.com/ai/whats-next-in-large-language-model-llm-research-heres-whats-coming-down-the-ml-pike/)
[How to Reduce the Hallucinations from Large Language Models](https://thenewstack.io/how-to-reduce-the-hallucinations-from-large-language-models/)

* Without apology, I was assisted in drafting and revising this review using ChatGPT. The TL;DR was written entirely by ChatGPT after reading my final copy. I did not use ChatGPT to write any of the code, although this seems to be one of the most promising use cases for LLM to date!


TL;DR 1: This article explores the challenges of Large Language Models (LLMs) in terms of hallucination and model synchronicity. It introduces in-context learning as a solution and presents a project using the ChatGPT API and some Python programming to analyze and summarize biomedical literature from PubMed. The project successfully addresses hallucination and synchronicity issues, improving the reliability of LLM-generated outputs.
TL;DR 2: By leveraging in-context learning, this project demonstrates how ChatGPT can effectively analyze and summarize biomedical literature search results. The approach overcomes hallucination and synchronicity limitations of Large Language Models, providing accurate summaries and refined search terms based on user prompts.
TL;DR 3: Using in-context learning, this project showcases the potential of ChatGPT to assist in biomedical literature searches. It addresses the problems of hallucination and model synchronicity in Large Language Models, resulting in improved accuracy and reliability of the generated responses. The project highlights the importance of prompt engineering and emphasizes the need for user-friendly interfaces in real-world applications.



