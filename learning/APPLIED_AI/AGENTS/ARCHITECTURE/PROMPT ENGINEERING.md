
what is prompt  ???

the text that could change the LLM  / autoregressive transformer  transformers output probablity for the unified task or  guide that  without other techniques (finetuning)  its allows  how the model behaves (how the tokens predicted)  so the simplest way to change the models output predictions is to prompt them .

prompt : The string that passed into the autoregressive transformer 
prompt_template : The way the prompt is formatted it holds the way of the prompt ins formatted (how it holds the information that we needed)
![[Pasted image 20251227205110.png]]

there were two types of prompting 

1. chat prompt :: The fine tuned auto regressors that specifically used for chat or Q&A use cases these type of prompts will manage the conversational structure bcz the regressor trained on that kind of multiple example scenarios that tuned for that actually !!
2. Completion :: Legacy type of use case  at the starting point of auto regressive transformers used this to compete the tokens not in a structured manner 

How to formulate the prompt template ::

using the f string 
we can format the prompt with the custom input variable using the f strings 
example f "hello,  {name}"  

using the mustache 
"hello {{name}}"


chat prompt templates from  messages , templates are done 

TODO : Few shot & Chain of thoughts need to seee !!




