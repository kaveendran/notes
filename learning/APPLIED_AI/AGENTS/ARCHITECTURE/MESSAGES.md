1. AIMessage

Represent the model output from the model  invocation they can include the multimodal data ,tool calls ,provided specific metadata

what is tool call 

* the  current models support to get the definition of the tools when we invoke (via bind_tools) when they return the output they will select the tool and the relevant parameters to that tools actually(args)

usage_metadata
* Its contains the token count and other usage metadata when we using the model 

When streaming they will give the chunks of ai message this is AIMessageChunk
