# Human in the Loop? Put AI in the Loop Instead

**Fabrizio Costa**  | December 2026

*The difference is who owns the work, and who gets called in to help.*

In the familiar **human-in-the-loop** setup, AI does the work and a person is brought in to check it. **AI in the loop** turns that arrangement around. People design and run the process. They bring AI in at particular steps, especially when a judgment depends on information they don’t have time to gather. The person who makes the decision is already there, doing the work.

A teacher sits down on Sunday evening to plan a lesson on fractions. On Friday’s exit ticket, six students got the same question wrong. A chatbot can write Monday’s handout in seconds. But the more useful thing it might do is show the teacher that those six wrong answers tell two different stories.

Three students added the denominators. The others found a common denominator but forgot to change the numerators. The teacher can look at the original work and decide whether those are really two patterns, whether one student just rushed, and whether Monday calls for a class demonstration or five minutes with a small group. The AI hasn’t planned the lesson. It has made the work of planning it more informed.

A traditional human-in-the-loop tool might hand the teacher a complete lesson plan and ask her to approve it. By then, the tool has already decided what the class needs. The second tool arrives earlier, while the teacher is deciding. It shows her the work behind the pattern and leaves her free to make a different call.

That difference is easy to miss because both tools have a human and an AI. Look at who sets the goal, who chooses the steps, and what the human sees *before* a decision is made. A review button at the end can be useful. It can’t give the reviewer back the forks in the road that the finished answer leaves out.

Start with a process practitioners can explain and change. Find the steps where they routinely stop to make a judgment. Then ask: What would they want to know at that moment, if they had time to look?

In a bioinformatics workflow, a researcher might align a group of proteins, build a search model, and scan a genome for related sequences. An assistant could point out that one proposed alignment puts a gap through a region the literature describes as catalytic. Later, it could show why a high-scoring match looks less convincing when you inspect the surrounding genomic region. In both cases, the researcher should be able to open the paper, inspect the alignment or the region, and decide whether the clue holds up. The useful output is often a reason to take a second look.

In a security operations center, a login from another country might trigger an alert. The AI can bring two facts to the analyst: the location matches a company VPN exit, but the device hasn’t been seen before. One fact makes the alert less alarming; the other makes it worth investigating. A single risk score can hide that tension. Showing the relevant log entries lets the analyst weigh it.

And when a new algorithm appears twice as fast as the old one, AI can point out that only the new version started with data already in the cache. The engineer can rerun both versions under the same conditions, then decide whether a warm cache is even the scenario that matters. What looks like a performance breakthrough might turn out to be an uneven test.

Here’s how to tell which kind of loop you’ve built. Can I see what the AI noticed, check the evidence, and disagree without breaking the workflow? Can I tell which decision is mine? If a tool offers a suggestion, I should be able to try it without silently changing the original. If its evidence is weak, it should show the gap rather than fill it with a confident explanation. And sometimes it should stay out of the way entirely.

The test of a good teaching assistant is what happens when the teacher walks into the room. Does she have a handout she could have printed without looking at Friday’s work? Or does she know why half the students who got the same question wrong need a different example? If she knows, and can decide for herself what to do about it, the AI was in her loop.

---
[[back]](README.md)
