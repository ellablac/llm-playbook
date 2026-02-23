# Reference to other work about prompt generation

## General Development

### The Last Prompt You Need When Building Software with AI by Chris Lema 
https://chrislema.com/the-last-prompt-you-need-when-building-software-with-ai/

The actual prompt
Here's the prompt itself:

Now I want you to create and use as many sub-agents as makes sense to dig into three areas. You may get away with one sub-agent for each of the first two areas, but you'll need several (one per layer) for the last area.

1. Security — I want you to go deep and do a full and complete security analysis — like a jr developer wrote the code rather than a senior engineer did — and now your best security expert is reviewing and looking for any issues. Categorize them into critical, high, medium and low.

2. Optimization — I want you to go deep and do a full and complete analysis of the code — looking for code that's never called, functions that are replicated in a lot of different places, places where the code could be optimized because it's either too long or too short, performance tweaks and more.

3. Traceability — This is where you'll likely want one sub-agent per layer. I want every link or button in the UI that calls our code, to be reviewed to make sure it actually calls our code. And it calls it with the right signature, passing the right arguments, and that those arguments are the right name / right type. From that layer, to the next, and so on, until you're hitting the database, I want to make sure that we can go from every call to every other call, from one layer to another and then all the way back, without any issues. Functions are called correctly, passed data correctly, and deliver what's expected.

Once you have all of this detail, pull it all together into a report that I will understand, but also that will make it easy for you to create a task markdown artifact that sub-agents can read and pick items to work on from there.