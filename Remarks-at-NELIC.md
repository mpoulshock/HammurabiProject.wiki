_Here are my remarks from the Legal Automation panel at the New and Emerging Legal Infrastructures Conference (NELIC), held at Berkeley Law on April 15, 2011:_


Good afternoon.  Thanks for inviting me to be here today.  My name is Michael Poulshock.  I used to be a human rights lawyer, working as a cooperating attorney with the Center for Constitutional Rights.  Now I’m a technology consultant specializing in legal knowledge engineering.  In the simplest terms, my job is to convert the law into source code.  What does that mean?

It means that I build IT systems that model some body of law and then use it to help make decisions about particular factual situations.  My typical client is a government agency that needs to administer statutes, regulations, and agency policy.  They have to make repetitive determinations about who is eligible for a particular government benefit, about who is liable for a particular tax, about how much taxes are due, etc.

These determinations have to be made in light of the applicable law and they have to be traceable to and justified by that law.  Agencies find that by automating these determinations, they can provide more correct, more consistent, and more cost-effective decisions - faster.  They can also adapt more quickly to legislative change.  And they can be more transparent.

These systems, which we can call legal knowledge systems, often have a web-based interview that collects information in a dynamic way.  As output, they sometimes fill out forms or provide the user with pertient information.  Sometimes they’re used by call center staff as scripts for interviews.  Sometimes they don’t communicate directly with the public at all but instead interact with databases and crunch numbers behind the scenes.  

From a technological point of view, none of this is particularly revolutionary.  I suspect that people have been encoding legal rules into IT systems since the 1960s.  If anything dramatic is afoot, I’d point to two trends.

First, I think that there’s a growing public acceptance of these types of systems.  I’d even venture to say that the public is starting to expect to use such systems.  Seventy percent of American taxpayers use tax preparation software.  People now expect the same level of IT service from their government that they get from their financial institutions.  And there are companies popping up that help you fill out legal forms.  People want these services.

The second trend is that there are new ideas emerging about the best practices for building such systems.  Specifically, I think there’s an increasing awareness that the source code should resemble the law being encoded - so that someone reading it can easily trace it back to the legal requirements.  Business rule engines are a popular way of doing this, although personally I prefer mainstream languages.  But I’m not dogmatic about the tool.

So, that’s the context of my standard engineering work.  Let me tell you a bit about the more experimental stuff I’m working on. 

My big project at the moment is called [[The Hammurabi Project|http://www.hammurabiproject.com]].  It’s an open source project whose goal is to convert portions of U.S. law into source code, and to make it freely available for anyone to use.  The idea is that you should be able to take a provision of the U.S. Code, for example, and then go and find the source code version of it.  So you’d have legal source material on one hand, and then you’d have this parallel corpus of the law on the other, in the C# programming language.

And that version is machine executable.  Computers can run it.  It can take fact patterns as inputs and return legal conclusions as output.  Mashups can be built on top of it.  It can be used to run simulations.  It can be embedded into a host of other systems and called over the web.  It can be used to help organizations automatically comply with the law.  It can be updated in a centralized way.  It can streamline a host of law-related processes across a variety of institutions.  In short, it can become part of society’s computing infrastructure.

Now, I know this sounds grandiose.  But it's also possible, especially if done through open source.  And the challenge is to figure out how it can be done in a scalable, useful, and ethical way.

So, if there’s a unifying theme to what I’m working on, it’s treating the law as inherently computational.  Or assuming that it is and then seeing what happens.  To a significant degree, you can think of the law as a set of algorithms that prescribe how various computations are to be carried out. What is my standard (tax) deduction? Am I eligible for family and medical leave? On what day did I become liable for unemployment taxes? Determinations such as these are like mathematical functions: given various inputs, they produce corresponding outputs. 

Looking at things this way, you can see how legal knowledge systems can offload some of the process of logical inference from human to machine.  That’s what we want to do: we want to tame the logical complexity of the law.  Logical complexity is a big part of the reason why the law is so inaccessible to the public.  It’s obviously not the only reason, but it’s a major factor.

I just want to make one final comment and emphasize that I’m talking about standard-issue IT systems.  I’m not talking about “artificial intelligence” or robot lawyers or computer judges.  Those notions set unrealistic expectations and make things more controversial than they need to be.  I'm talking about ordinary IT systems with legal rules baked into them.

Ok - so that’s what I do.  Thank you.
