---
title: "Please Stop, You’re Burning My Tokens: How ARTEX Knows When Its Agents Are Done"
date: "2026-11-04T20:00:00+08:00"
description: "A plain-language code trace of how ARTEX decides its agents are done, how it waits without burning tokens, and the stop conditions that end a run."
summary: "A plain-language code trace of how ARTEX decides its agents are done, how it waits without burning tokens, and the stop conditions that end a run."
tags: ["ARTEX", "AI Agents", "LLM", "Code Review", "Token Cost"]
categories: ["AI Agents"]
ShowToc: true
draft: false
---

<div class="artex-post" lang="en">
<div class="artex-hero">
    <p class="kicker">A code-reading field report on ARTEX v0.3.15</p>
    <p class="hero-title">AI, Please Stop, You’re Burning My Tokens</p>
    <p class="dek">How ARTEX decides its agents are done. Idle waiting is cheap. An active run has no token cap.</p>
    <div class="meter" id="meter" role="img" aria-label="Illustration: a token meter fills up until a brake line stops it.">
      <div class="meter-track" id="track"><span class="brake-line" aria-hidden="true"></span></div>
      <div class="meter-label" aria-hidden="true">
    
        <span class="meter-state" id="state">agent thinking…</span>
      </div>
    </div>
  </div>
</div>

<p>AI agents have one bad habit: they love to keep going. Give one a goal and a set of tools, and it will happily call tool after tool, think out loud, retry, and think out loud again. Every one of those steps is an LLM call, and every LLM call costs tokens. Tokens cost money.</p>

<p>So the most important question you can ask about any agent system isn’t “how smart is it?” It’s <strong>“how does it know when to stop?”</strong></p>

<p>Spent some time looking for the version of ARTEX before it became famous and setting up my friend Grok to read through the source code of <strong>ARTEX</strong>. This post walks through what was found: who is allowed to say “done”, how the system waits without burning money, and which brakes actually end a run.</p>


<section class="tldr"><h2 id="the-short-answer">The short answer</h2><p>
Workers never write the task’s final status. A task reaches a final status when the planner round reports the goals met, when no goal is open and no ticket is open or running, or when a deadline you set runs out. Delete and archive remove the task and leave no verdict.</p>
<p>In a bit more detail:</p>
<ul>
<li><strong>Workers can’t declare victory.</strong> Only the planner can mark a goal as met, and it has to point at a piece of evidence to do it.</li>
<li><strong>Waiting is cheap.</strong> When there’s nothing to do, idle workers check the database instead of the model. While a goal is still open, the planner heartbeat waits at least <strong>10 minutes</strong>. A stored interval above 10 minutes waits longer. Another wake can arrive sooner.</li>
<li><strong>A run reaches a final status three ways:</strong> the goals get proved, no goal is open and the tickets have drained, or the clock runs out. Delete and archive remove the row with no verdict.</li>
<li><strong>The clock is off by default.</strong> Out of the box, a task has <strong>no deadline</strong>.</li>
<li><strong>Some of the strictest-sounding rules are just words in a prompt,</strong> not checks in code.</li>
</ul></section>
<h2 id="meet-the-cast">Meet the cast</h2>
<p>Before we talk about stopping, here’s who’s involved. I’ll use an office analogy because it maps surprisingly well.</p>
<div class="table-wrap"><table>
<thead>
<tr>
<th>In ARTEX</th>
<th>In the office</th>
<th>What it does</th>
</tr>
</thead>
<tbody>
<tr>
<td>Planner</td>
<td>The project manager</td>
<td>Reads the board, decides the next tickets, and is the role that can mark a goal met</td>
</tr>
<tr>
<td>Workers (3 by default)</td>
<td>The interns</td>
<td>Pick up a ticket, do the work, write down what they found</td>
</tr>
<tr>
<td>Intent</td>
<td>A ticket</td>
<td>One unit of work, like “scan this login page”</td>
</tr>
<tr>
<td>Frontier</td>
<td>The “To do” column</td>
<td>All tickets still waiting to be picked up</td>
</tr>
<tr>
<td>Goal</td>
<td>Acceptance criteria</td>
<td>What “done” actually means for this task</td>
</tr>
<tr>
<td>Fact / Finding</td>
<td>Receipts</td>
<td>Notes the workers leave behind: things they observed, or vulnerabilities they found</td>
</tr>
</tbody>
</table></div>
<p>All of this lives on two shared whiteboards (ARTEX calls them graphs). The <strong>asset graph</strong> is a shared map of the target: hosts, sites, endpoints. The <strong>exploration graph</strong> is one task’s private notebook: its goals, tickets, facts and findings.<sup id="fnref:graphs"><a class="footnote-ref" href="#fn:graphs">1</a></sup></p>
<h2 id="there-are-three-different-kinds-of-done">There are three different kinds of “done”</h2>
<p>This was the first thing that surprised me. In ARTEX, “done” means three different things, and they’re stored in three different places:</p>
<ol>
<li><strong>A ticket is done.</strong> An intern finished one piece of work. This <em>wakes up the manager</em>, but nothing else happens.</li>
<li><strong>A goal is met.</strong> The manager looked at the evidence and ticked off one acceptance criterion.</li>
<li><strong>The task is done.</strong> The whole project is closed. Nobody picks up new tickets.</li>
</ol>
<p>Finishing a ticket does <strong>not</strong> finish the task. While a goal is still open, the project stays open after every intern reports in. Once no goal is open, the engine closes the task when no ticket is open or running, and that close does not call the planner.<sup id="fnref:three"><a class="footnote-ref" href="#fn:three">2</a></sup></p>
<p>Keep these three apart in your head. Almost every confusing behaviour in this post comes from mixing them up.</p>
<h2 id="brake-1-only-the-manager-holds-the-stamp">Brake #1: Only the manager holds the stamp</h2>
<p>The tool that signs off a goal is called <code>prove_goal</code>. Here’s the important design choice: <strong>the workers don’t have it.</strong> It’s simply not in their toolbox.<sup id="fnref:workertools"><a class="footnote-ref" href="#fn:workertools">3</a></sup></p>
<p>So an intern can’t say “trust me, it’s finished” and end the run. The flow looks like this:</p>
<ol>
<li>An intern does the work and leaves a receipt: a fact (“the admin panel is reachable without login”) or a finding (“SQL injection on <code>/search</code>”).</li>
<li>The ticket closes, and the manager gets woken up.</li>
<li>The manager reads the board and, if convinced, calls <code>prove_goal</code> with <strong>two things</strong>: which goal, and which receipt proves it.</li>
<li>ARTEX draws a “proves” line from the receipt to the goal and marks the goal as met.</li>
<li>If every goal row this check loaded is met, the round reports the goals met. The check loads at most 1000 goals, and a goal left abandoned blocks it. When that call returns no error, the task is marked done and in-flight work is cancelled. That done write can replace an existing timeout or failed status. When the call errors while the task is still live, this round skips both the done write and the cancel.<sup id="fnref:latch"><a class="footnote-ref" href="#fn:latch">4</a></sup></li>
</ol>
<p>I like this a lot. “The LLM said it was done” is one of the most common ways agent systems go wrong, and ARTEX doesn’t let the people doing the work grade their own homework.</p>
<figure><img src="https://media.giphy.com/media/UyPi7p4FULnuVFzNOf/giphy.gif" alt="GIF: a cartoon character saying &quot;I promise, trust me&quot;" loading="lazy" width="480"><figcaption>Every worker agent ever. ARTEX: “Cool. Attach a receipt.”</figcaption></figure>
<h3 id="but-whats-actually-on-the-receipt">…but what’s actually on the receipt?</h3>
<p>Here’s the catch. <code>prove_goal</code> checks that the receipt <strong>exists</strong> and that it’s the right <strong>kind</strong> of thing (a fact or a finding). It does not check what the receipt <strong>says</strong>.</p>
<ul>
<li>A fact only needs a short summary. The “evidence” field is optional.</li>
<li>A finding needs a type, a severity and a summary. Evidence text and captured network traffic are optional.</li>
<li>Confidence is optional too.</li>
</ul>
<p>So a goal can be proven with a receipt that has an empty evidence field.<sup id="fnref:emptyevidence"><a class="footnote-ref" href="#fn:emptyevidence">5</a></sup> The manager <em>should</em> read it carefully first, and the prompt tells it to, but that’s down to the model’s judgement, not a rule in the code.</p>
<p>There’s also a second sign-off tool called <code>goal_met</code> that skips even the receipt and just takes a free-text reason. The good news: it’s <strong>switched off by default</strong>. Someone would have to deliberately turn it on.<sup id="fnref:goalmet"><a class="footnote-ref" href="#fn:goalmet">6</a></sup></p>
<h2 id="brake-2-waiting-costs-almost-nothing">Brake #2: Idling is cheap (mostly)</h2>
<p>This is where ARTEX really earns its “doesn’t burn tokens” reputation. The biggest waste in an agent system isn’t the work. It’s the <strong>idling</strong>: asking the model “anything to do?” over and over when the answer is no.</p>
<p>ARTEX avoids that in a few clever ways.</p>
<p><strong>The interns check the board, not the model.</strong> When the “To do” column is empty, a worker just sleeps for 0.8 seconds and checks again. That’s a database lookup, not an LLM call. It costs basically nothing.<sup id="fnref:poll"><a class="footnote-ref" href="#fn:poll">7</a></sup></p>
<p><strong>The manager does not wake for every note.</strong> A finished ticket wakes it. A reported finding wakes it. The heartbeat wakes it. A worker writing a fact, or a worker inserting an asset, does not.<sup id="fnref:wake"><a class="footnote-ref" href="#fn:wake">8</a></sup></p>
<p>Adding, editing, or deleting a goal, adding a hint, resuming the task, killing a ticket, and attaching or detaching an asset through the task API wake it too. Those still go through the same debounce below.</p>
<p><strong>Wake-ups get bundled.</strong> When the planner is poked, it waits 0.8 seconds first, and any extra pokes in that window get merged into one. Think of an elevator that holds the door for a moment so it can take everyone up in a single trip. Ten tickets finishing at once means <strong>one</strong> planner call, not ten.<sup id="fnref:debounce"><a class="footnote-ref" href="#fn:debounce">9</a></sup></p>
<p><strong>Some rounds return before the model is called.</strong> If the task is paused, being deleted, or already finished, the round ends right there. An ordinary wake while a timeout is settling does too. The settlement’s own final round is a real planner call.<sup id="fnref:guards"><a class="footnote-ref" href="#fn:guards">10</a></sup></p>
<p><strong>The heartbeat is slow.</strong> If nothing else wakes the planner, the heartbeat does, but no more often than every <strong>10 minutes</strong>.<sup id="fnref:heartbeat"><a class="footnote-ref" href="#fn:heartbeat">11</a></sup> While a goal is still open and nothing else wakes it, that’s about six planner rounds an hour. Each one is a full planner run, though, not a quick ping, and its turn limit is unlimited by default. If no goal is open, that same timer returns before the model.</p>
<figure><img src="https://media.giphy.com/media/qlFKZgXHP986vwuNH1/giphy.gif" alt="GIF: &quot;a few minutes later&quot; title card" loading="lazy" width="480"><figcaption>The planner, when the To do column is empty but a goal is still open.</figcaption></figure>
<p><strong>After the task ends, everyone stays home.</strong> The loops don’t shut down immediately, but the planner returns straight away and the workers just sleep. No new model calls.<sup id="fnref:afterdone"><a class="footnote-ref" href="#fn:afterdone">12</a></sup></p>
<p>Put together, this is the part of ARTEX I’d copy into my own projects without hesitation.</p>
<h2 id="brake-3-every-intern-has-a-budget">Brake #3: Every intern has a budget</h2>
<p>Waiting cheaply is one thing. What about an intern who starts working and just… doesn’t stop? ARTEX has a few limits on each individual piece of work.</p>
<div class="table-wrap"><table>
<thead>
<tr>
<th>Limit</th>
<th>Default</th>
<th>What happens when it’s hit</th>
</tr>
</thead>
<tbody>
<tr>
<td>Max turns per ticket</td>
<td><strong>Unlimited</strong> (0)</td>
<td>Ticket is marked <em>exhausted</em></td>
</tr>
<tr>
<td>Max time per ticket</td>
<td><strong>20 minutes</strong></td>
<td>Ticket is marked <em>exhausted</em></td>
</tr>
<tr>
<td>Wrap-up turns</td>
<td>10</td>
<td>The agent gets a few turns to finish up gracefully</td>
</tr>
<tr>
<td>Model error retries</td>
<td>2 extra tries, 3 s apart</td>
<td>Ticket is marked <em>blocked</em></td>
</tr>
<tr>
<td>“Empty” turns (thinking, but no action)</td>
<td>2 nudges</td>
<td>After the nudges, a clean finish marks the ticket <em>done</em></td>
</tr>
</tbody>
</table></div>
<p>Notice what these do: they stop <strong>a ticket</strong>, not <strong>the task</strong>.<sup id="fnref:budgets"><a class="footnote-ref" href="#fn:budgets">13</a></sup> An exhausted ticket just wakes the manager, who can hand out more work. That’s the right call, because one stuck intern shouldn’t kill the project. But it also means these limits cap the cost of <em>each piece of work</em>, not the cost of the whole run.</p>
<p>One more thing I noticed: in all the stop paths I traced, the brakes count <strong>turns, seconds and retries</strong>. None of them count <strong>tokens</strong>. (A provider-side quota error does mark a ticket as blocked, but that’s the provider stopping you, not ARTEX.)</p>
<h2 id="brake-4-the-wall-clock-if-you-remember-to-set-one">Brake #4: The wall clock (if you remember to set one)</h2>
<p>The only brake that caps the <strong>whole run</strong> is the task timeout. And by default, it’s set to <strong>0</strong>, which means no deadline at all.<sup id="fnref:timeout"><a class="footnote-ref" href="#fn:timeout">14</a></sup></p>
<figure><img src="https://media.giphy.com/media/d5XDUauNQlODvXSMO7/giphy.gif" alt="GIF: someone reacting to a price tag with &quot;too expensive&quot;" loading="lazy" width="480"><figcaption>Finding out the default task timeout is “never”.</figcaption></figure>
<p>If you <em>do</em> set one, ARTEX handles it nicely. When time is up, it doesn’t just pull the plug. It “settles”:</p>
<ol>
<li><strong>Stop starting new work.</strong> No new tickets get picked up, and regular planner wake-ups stop.</li>
<li><strong>Give the interns a grace period.</strong> In-flight work gets up to <strong>90 seconds</strong> to finish.</li>
<li><strong>Then pull the plug</strong> on anything still running.</li>
<li><strong>One last planner round.</strong> The manager gets a final chance to look at the receipts and prove the goals, with instructions not to start anything new.</li>
<li><strong>Verdict.</strong> If the goals get proven in that last round, the task ends as <em>done</em>. Otherwise, it ends as <em>timeout</em>.<sup id="fnref:settle"><a class="footnote-ref" href="#fn:settle">15</a></sup></li>
</ol>
<p>I really like step 4. It means a run that found the answer at minute 59 doesn’t get thrown away just because nobody had signed it off yet.</p>
<p>Small detail: the clock starts on the first real piece of work, not when the task is created, and it <strong>keeps running while the task is paused</strong>.</p>
<h2 id="the-three-and-a-half-ways-a-run-actually-ends">The three (and a half) ways a run actually ends</h2>
<p>Let’s put it all together. After reading every place where ARTEX writes a final status, I found only these endings:<sup id="fnref:writers"><a class="footnote-ref" href="#fn:writers">16</a></sup></p>
<div class="table-wrap"><table>
<thead>
<tr>
<th>Ending</th>
<th>What triggers it</th>
<th>Result</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Success</strong></td>
<td>Every loaded goal is met, and the planner call returns no error</td>
<td><em>done</em>, and in-flight work is stopped. This write can replace an existing <em>timeout</em> or <em>failed</em></td>
</tr>
<tr>
<td><strong>Nothing left to do</strong></td>
<td>No open goals <strong>and</strong> no open or running tickets</td>
<td><em>done</em></td>
</tr>
<tr>
<td><strong>Out of time</strong></td>
<td>Task timeout hits and the final round doesn’t prove the goals</td>
<td><em>timeout</em></td>
</tr>
<tr>
<td><strong>Deleted / archived</strong></td>
<td>A human removes the task</td>
<td>The task is gone, with no verdict</td>
</tr>
</tbody>
</table></div>
<p>There’s also a <em>failed</em> status that the system officially recognizes as a final state. I couldn’t find anything in the engine that ever sets it.<sup id="fnref:failed"><a class="footnote-ref" href="#fn:failed">17</a></sup></p>
<h2 id="things-that-look-like-stopping-but-arent">Things that look like stopping, but aren’t</h2>
<p>This is the list I wish I’d had before I started, because these all <em>feel</em> like the end of a run.</p>
<div class="table-wrap"><table>
<thead>
<tr>
<th>What you see</th>
<th>What’s actually happening</th>
</tr>
</thead>
<tbody>
<tr>
<td>The “To do” column is empty, but a goal is still open</td>
<td>The run keeps going. The next heartbeat is at least 10 minutes away, unless something else wakes the planner sooner. A stored interval above 10 minutes waits longer.</td>
</tr>
<tr>
<td>A ticket is <em>exhausted</em> (out of turns or time)</td>
<td>Only that ticket stopped. The planner is woken to decide what’s next.</td>
</tr>
<tr>
<td>A ticket keeps hitting model errors</td>
<td>After 2 retries it’s <em>blocked</em>. The task continues.</td>
</tr>
<tr>
<td>You paused the task</td>
<td>Nothing is lost. Work goes back on the board and resumes later.</td>
</tr>
<tr>
<td>The dashboard says “stalled”</td>
<td>The task is live, a ticket is saved as running, no model call is in flight, and the last activity is more than 120 seconds ago. An empty board is idle. The label stops nothing.</td>
</tr>
</tbody>
</table></div>
<p>The first row is the interesting one. When the board is empty and a goal is still open, the heartbeat prompt tells the planner it <strong>must</strong> create at least one new ticket. But that’s an instruction to the model. If the model ignores it, nothing in the code retries or forces the issue. The task just waits for the next heartbeat.<sup id="fnref:floor"><a class="footnote-ref" href="#fn:floor">18</a></sup></p>
<p>So when the planner stops adding tickets, ARTEX doesn’t spin in a fast loop. It <strong>waits for the next heartbeat</strong> instead. That’s a better failure mode, but each heartbeat is still a full planner run. That wait does not end the task. The task ends if the goals get proved, if a timeout you set runs out, or if the task is deleted or archived.</p>
<h2 id="what-if-none-of-the-goals-are-met">What happens when none of the three goals are met?</h2>
<p>Let’s make this concrete. Say a task starts with three goals: find an authentication bypass, test 80% of the endpoints, and get admin access. The interns work hard, but none of the three goals ever gets proven. What does ARTEX do?</p>
<p>The short version: <strong>it keeps the task open, and how much that costs depends on what the planner does next.</strong> Here’s how it plays out.</p>
<div class="table-wrap"><table>
<thead>
<tr>
<th>What’s happening</th>
<th>What ARTEX does</th>
<th>Spending tokens?</th>
</tr>
</thead>
<tbody>
<tr>
<td>There are still tickets on the board</td>
<td>The interns keep picking them up. Every ticket that finishes normally wakes the manager.</td>
<td>Yes. This is the real work.</td>
</tr>
<tr>
<td>The manager proves one or two of the goals</td>
<td>Those goals are marked as met, but the task stays open. On the default path the task is signed off when every loaded goal is met.<sup id="fnref:allmet"><a class="footnote-ref" href="#fn:allmet">19</a></sup></td>
<td>That proof is inside the planner round. Tickets still running keep spending.</td>
</tr>
<tr>
<td>The board is empty, but goals are still open</td>
<td>The “nothing left to do” ending is skipped, because it only fires when no goal is open.<sup id="fnref:goalless"><a class="footnote-ref" href="#fn:goalless">20</a></sup> The interns just check the board every 0.8 seconds.</td>
<td>No. Checking the board is a database lookup.</td>
</tr>
<tr>
<td>The planner wakes up with an empty board</td>
<td>The prompt tells it this round <strong>must</strong> add at least one new ticket. If it does, the interns pick it up and we’re back to the first row. If it adds nothing, the code doesn’t retry. The planner waits for the next heartbeat, at least 10 minutes away.</td>
<td>Yes. Each round is a full planner run, and its turn limit is unlimited by default.<sup id="fnref:plancap"><a class="footnote-ref" href="#fn:plancap">21</a></sup></td>
</tr>
<tr>
<td>A deadline was set, and time runs out</td>
<td>The settle process starts. It waits up to 90 seconds for in-flight work (no wait if nothing is running), then runs one final planner round. If that round leaves all three goals met, the task ends as <em>done</em>. Otherwise it ends as <em>timeout</em>.</td>
<td>One final planner run, then nothing.</td>
</tr>
<tr>
<td>No deadline was set (the default)</td>
<td>With no deadline, the task stays open. Pause suspends it. Delete or archive removes it.</td>
<td>No ceiling. At least one planner run every 10 minutes while idle, and more while the planner keeps adding tickets.</td>
</tr>
</tbody>
</table></div>
<p>Two things here are worth knowing.</p>
<p><strong>There’s no “give up” path.</strong> A goal has an <em>abandoned</em> state, but nothing in the code ever sets it.<sup id="fnref:abandoned"><a class="footnote-ref" href="#fn:abandoned">22</a></sup> And it wouldn’t rescue this task anyway. An abandoned goal stops counting as open, but it doesn’t count as met. Abandoning one of the three would leave the other two open, so the task would stay open, and the abandoned goal would also block the “every goal is met” sign-off. Since the <em>failed</em> status is never written either, this task can only end as <em>done</em>, as <em>timeout</em>, or by a human removing it.</p>
<p><strong>The task status does not show partial progress.</strong> While the task is running, the status looks the same whether zero or two of the goals are met. The met goals do stay marked in the task’s notebook, so you can see how far it got. At the deadline, the two cases split. If two goals are already met, the final round only has to prove the third to end as <em>done</em>. If none are met, that one final round has to prove all three, or the task ends as <em>timeout</em>.</p>
<p>So for this scenario, ARTEX doesn’t stop on its own, and it doesn’t necessarily get cheap either. If the planner follows its prompt and keeps adding tickets, the run keeps doing real, paid work. If it stops adding tickets, the run waits between heartbeats, but every heartbeat is still a full planner run with no turn limit. <strong>The only thing that puts a ceiling on this is a task deadline.</strong> If your goals might be impossible, set one.</p>
<h2 id="so-does-artex-stop-before-it-burns-out-the-tokens">So, does ARTEX stop before it burns out the tokens?</h2>
<p>Idle waiting is cheap. An active run is not on a token budget.</p>
<p>ARTEX’s real strength on cost is <strong>waiting</strong>. Workers poll the database instead of the model, the planner sleeps until something worth reacting to happens, and wake-ups get bundled together. Even when a run is stuck, it waits between heartbeats instead of spinning in a fast loop. Each heartbeat is still a full planner run.</p>
<p>When it comes to actually <em>ending</em> a run, the agents doing the work can’t mark a goal met. <code>prove_goal</code> has to name a fact or a finding, and it checks the kind of that node, not the text. A task can also close with no new proof when no goal is open and the tickets have drained, as <em>timeout</em> when a deadline runs out, or by being deleted or archived. What it doesn’t yet do is check that evidence very closely, or put a hard ceiling on the run unless you ask for one.</p>
<p>If you’re building your own agent system, here are my takeaways:</p>
<ul>
<li><strong>Make idling cheap.</strong> Poll your database, not your model. Bundle wake-ups. Sleep a long time when there’s nothing to do.</li>
<li><strong>If a rule matters, write it in code.</strong> A rule that only lives in the prompt is a suggestion.</li>
<li><strong>Always set a deadline.</strong> “Never” is a very expensive default.</li>
</ul>
<p>Thanks for reading! If you’ve built stop conditions for your own agents, I’d love to hear what worked (and what burned your budget).</p>
<hr />
<div class="footnote">
<h2 id="notes">For the nerds: where this is in the code</h2>
<ol>
<li id="fn:graphs">
<p>The asset graph is global. The exploration graph is per task and holds <code>goal</code>, <code>intent</code>, <code>fact</code>, <code>finding</code>, <code>hint</code>, <code>digest</code> and legacy <code>begin</code> nodes (<code>db/constants.go:4-12</code>, <code>db/schema.sql:184</code>). Findings are also stored in a separate findings table, traffic lives in an evidence store, and the step log is the activity table. None of those are a third graph.&#160;<a class="footnote-backref" href="#fnref:graphs" title="Jump back to footnote 1 in the text">↩</a></p>
</li>
<li id="fn:three">
<p>Task terminal states are <code>done</code>, <code>failed</code> and <code>timeout</code> (<code>db/tasks.go:74-76</code>). Intent states are stamped complete in <code>db/exploration.go:351-357</code>. Goal states are <code>open</code>, <code>met</code>, <code>abandoned</code> (<code>db/schema.sql:188</code>). An intent finishing calls <code>NotifyDone</code>, which wakes the planner but does not write task status (<code>server/engine.go:1155</code>).&#160;<a class="footnote-backref" href="#fnref:three" title="Jump back to footnote 2 in the text">↩</a></p>
</li>
<li id="fn:workertools">
<p><code>prove_goal</code> is defined at <code>agent/tools.go:1157-1202</code> and is included in <code>PlannerTools</code> (<code>agent/tools.go:2032-2038</code>). It isn’t in <code>WorkerTools</code> (<code>agent/tools_insert.go:644-660</code>). A worker <code>Execute</code> returns a terminal reason, write counts, and an error (<code>server/engine.go:1021-1024</code>). It does not return a goal-met flag.&#160;<a class="footnote-backref" href="#fnref:workertools" title="Jump back to footnote 3 in the text">↩</a></p>
</li>
<li id="fn:latch">
<p><code>prove_goal</code> calls <code>Link</code> and <code>SetNodeState(goal, "met")</code> and discards both errors (<code>agent/tools.go:1183-1184</code>). <code>ListByKind(KindGoal, 1000)</code> must all be state <code>met</code> before <code>GoalMet</code> is set (<code>agent/tools.go:1187-1198</code>). An abandoned row blocks that. If <code>Plan</code> returns an error while the task context is still live, <code>plannerLoop</code> skips the done write and the cancel (<code>server/engine.go:882-884</code>). The success arm uses unguarded <code>SetTaskStatus</code>, which can replace <code>timeout</code> or <code>failed</code> (<code>server/engine.go:885-894</code>, <code>db/tasks.go:480-486</code>). Cancelled in-flight intents go to <code>stopped</code> (<code>server/engine.go:1110-1118</code>).&#160;<a class="footnote-backref" href="#fnref:latch" title="Jump back to footnote 4 in the text">↩</a></p>
</li>
<li id="fn:emptyevidence">
<p><code>record_fact</code> only requires <code>summary</code>; <code>evidence</code> and <code>confidence</code> are stored only when non-blank (<code>agent/tools.go:1317-1329</code>). <code>report_finding</code> requires <code>vulnclass</code>, <code>severity</code>, <code>summary</code> (<code>agent/tools.go:1219-1222</code>). <code>prove_goal</code> checks the node kind, not its contents (<code>agent/tools.go:1172-1184</code>).&#160;<a class="footnote-backref" href="#fnref:emptyevidence" title="Jump back to footnote 5 in the text">↩</a></p>
</li>
<li id="fn:goalmet">
<p><code>goal_met</code> handler: <code>agent/tools.go:1205-1213</code>. Unbound by default via <code>defaultUnbound</code> (<code>agent/toolcatalog.go:52-59</code>), and a leftover planner binding is stripped at startup (<code>server/orchestration.go:549-563</code>).&#160;<a class="footnote-backref" href="#fnref:goalmet" title="Jump back to footnote 6 in the text">↩</a></p>
</li>
<li id="fn:poll">
<p><code>workerLoop</code> doesn’t wait on notifications. An empty frontier sleeps 800 ms and retries (<code>server/engine.go:956-958</code>). Claiming is a compare-and-swap from <code>open</code> to <code>running</code> (<code>db/exploration.go:1172-1180</code>).&#160;<a class="footnote-backref" href="#fnref:poll" title="Jump back to footnote 7 in the text">↩</a></p>
</li>
<li id="fn:wake">
<p><code>record_fact</code>, <code>insert_assets</code>, and <code>add_intent</code> do not call notify. A normal ticket finish calls <code>NotifyDone</code> (<code>server/engine.go:1155</code>). <code>report_finding</code> calls <code>NotifyFinding</code> (<code>agent/tools.go:1268-1273</code>, wired at <code>server/engine.go:1022-1024</code>). The heartbeat is the timer at <code>server/engine.go:907-909</code>. Other wakes include goal add, edit, and delete (<code>server/goals_api.go:71</code>, <code>127</code>, <code>170</code>), hints (<code>server/manager.go:1801-1808</code>), <code>Resume</code> (<code>server/engine.go:319</code>), kill (<code>server/engine.go:1127</code>), and task-asset attach or detach (<code>server/task_assets.go:57</code>, <code>66</code>, <code>91</code>).&#160;<a class="footnote-backref" href="#fnref:wake" title="Jump back to footnote 8 in the text">↩</a></p>
</li>
<li id="fn:debounce">
<p>The notify channel is buffered at 1, and <code>runRound</code> waits an 800 ms debounce hardcoded in <code>NewEngine</code> (<code>server/engine.go:390</code>, wait at <code>810-819</code>).&#160;<a class="footnote-backref" href="#fnref:debounce" title="Jump back to footnote 9 in the text">↩</a></p>
</li>
<li id="fn:guards">
<p>No planner yet, paused, deleting, already terminal, an ordinary wake while settling, or the goalless branch all end that round without a model call (<code>server/engine.go:820-857</code>). The timeout settlement’s own final round is separate: <code>runFinalPlannerRound</code> calls <code>Plan</code> once (<code>server/engine_timeout.go:259-260</code>).&#160;<a class="footnote-backref" href="#fnref:guards" title="Jump back to footnote 10 in the text">↩</a></p>
</li>
<li id="fn:heartbeat">
<p><code>MinPlanHeartbeatSeconds</code> is 600 (<code>db/tasks.go:81-83</code>). A stored value below that is raised at runtime (<code>server/engine.go:779-786</code>).&#160;<a class="footnote-backref" href="#fnref:heartbeat" title="Jump back to footnote 11 in the text">↩</a></p>
</li>
<li id="fn:afterdone">
<p>The planner returns immediately on a terminal status (<code>server/engine.go:833-834</code>), and workers sleep instead of claiming (<code>server/engine.go:945-949</code>).&#160;<a class="footnote-backref" href="#fnref:afterdone" title="Jump back to footnote 12 in the text">↩</a></p>
</li>
<li id="fn:budgets">
<p>Worker <code>max_turns</code> default 0 = unlimited (<code>db/schema.sql:776</code>). <code>run_seconds</code> column default 1200 (<code>db/schema.sql:777-798</code>). Wrap-up turns 10 (<code>agent/wrapup.go:34-42</code>). Model-error retries 2, 3 s apart (<code>server/engine.go:71-73</code>). Empty-turn nudges 2 (<code>server/engine.go:544-552</code>). The intent outcome switch is at <code>server/engine.go:1133-1155</code>.&#160;<a class="footnote-backref" href="#fnref:budgets" title="Jump back to footnote 13 in the text">↩</a></p>
</li>
<li id="fn:timeout">
<p>Task timeout default 0 (<code>db/schema.sql:524</code>). The deadline is stamped on the first real run, not at insert (<code>db/tasks.go:79-80</code>).&#160;<a class="footnote-backref" href="#fnref:timeout" title="Jump back to footnote 14 in the text">↩</a></p>
</li>
<li id="fn:settle">
<p><code>deadlineCoordinator</code> → <code>settleTask</code> (<code>server/engine_timeout.go:149-226</code>). Drain grace is 90 s (<code>settleDrainGrace</code>, line 21). Hard-cancelled intents become <code>exhausted</code> (<code>server/engine.go:1100-1108</code>). The final round writes <code>done</code> or <code>timeout</code> with a guarded write (<code>server/engine_timeout.go:212-218</code>).&#160;<a class="footnote-backref" href="#fnref:settle" title="Jump back to footnote 15 in the text">↩</a></p>
</li>
<li id="fn:writers">
<p>A repo search for <code>SetTaskStatus</code> / <code>SetTaskStatusGuarded</code> finds three production call sites: the <code>GoalMet</code> path (<code>server/engine.go:885-888</code>), the goalless drain (<code>server/engine.go:845-855</code>), and <code>settleTask</code> (<code>server/engine_timeout.go:212-218</code>).&#160;<a class="footnote-backref" href="#fnref:writers" title="Jump back to footnote 16 in the text">↩</a></p>
</li>
<li id="fn:failed">
<p><code>failed</code> is in <code>IsTerminal</code> (<code>db/tasks.go:75</code>) and allowed by the check constraint (<code>db/schema.sql:514</code>). No production path writes <code>tasks.status = failed</code>. Other <code>failed</code> strings in <code>server/</code> belong to side questions, conversations, and finding retests.&#160;<a class="footnote-backref" href="#fnref:failed" title="Jump back to footnote 17 in the text">↩</a></p>
</li>
<li id="fn:floor">
<p>The heartbeat prompt rule is at <code>agent/planner.go:455-461</code>, and the same rule is in the system template at <code>agent/planner.go:302-304</code>. Nothing after the planner call counts new intents or retries the round.&#160;<a class="footnote-backref" href="#fnref:floor" title="Jump back to footnote 18 in the text">↩</a></p>
</li>
<li id="fn:allmet">
<p><code>prove_goal</code> only sets <code>GoalMet</code> when every goal returned by <code>ListByKind(KindGoal, 1000)</code> is <code>met</code> (<code>agent/tools.go:1187-1198</code>). Proving one goal sets that goal to <code>met</code> and nothing else.&#160;<a class="footnote-backref" href="#fnref:allmet" title="Jump back to footnote 19 in the text">↩</a></p>
</li>
<li id="fn:goalless">
<p>The goalless branch needs <code>HasOpenGoal</code> to be false and no intent in <code>open</code> or <code>running</code> (<code>server/engine.go:845-857</code>, queries at <code>db/exploration.go:1155-1169</code>).&#160;<a class="footnote-backref" href="#fnref:goalless" title="Jump back to footnote 20 in the text">↩</a></p>
</li>
<li id="fn:plancap">
<p>The “must emit at least one ticket” rule is prompt text (<code>agent/planner.go:303</code>, <code>457-458</code>); nothing retries a round that emits none. Each round is one <code>Plan()</code> call whose turn cap defaults to unlimited, and <code>Plan()</code> doesn’t apply the planner’s 20-minute <code>run_seconds</code> (<code>agent/planner.go:400</code>, <code>429</code>).&#160;<a class="footnote-backref" href="#fnref:plancap" title="Jump back to footnote 21 in the text">↩</a></p>
</li>
<li id="fn:abandoned">
<p><code>abandoned</code> is allowed by the goal check constraint (<code>db/schema.sql:188</code>). <code>HasOpenGoal</code> treats it as not open (<code>db/exploration.go:1162-1169</code>), but the task only closes on that path when zero goals are open (<code>server/engine.go:845-857</code>), and an abandoned goal isn’t <code>met</code>, so it blocks the latch (<code>agent/tools.go:1187-1194</code>). No production code path sets it.&#160;<a class="footnote-backref" href="#fnref:abandoned" title="Jump back to footnote 22 in the text">↩</a></p>
</li>
</ol>
</div><aside class="note method"><p><strong>A note on method.</strong> This post is based on a static analysis and code review of <strong>ARTEX v0.3.15</strong>, done with <strong>Grok</strong> as an AI assistant. Grok was used to read and trace the source. The tests were read but not run, and no real runtime logs are quoted, so everything here describes what the code says, not measured behaviour. File and line references in the footnotes point to that version.</p></aside>
</div>

<script>
(function () {
  if(!document.getElementById('meter'))return;
  // ----- token meter -----
  var track = document.getElementById('track');
  var meter = document.getElementById('meter');
  var count = document.getElementById('count');
  var state = document.getElementById('state');
  var narrow = window.matchMedia('(max-width: 560px)').matches;
  var total = narrow ? 32 : 48;
  var stopAt = Math.round(total * 0.68);
  var segs = [];
  for (var i = 0; i < total; i++) {
    var s = document.createElement('span');
    s.className = 'seg';
    track.insertBefore(s, track.lastElementChild);
    segs.push(s);
  }
  meter.style.setProperty('--stop', 'calc(' + (stopAt / total * 100) + '% - 2px)');
  var perSeg = 1873;
  function finish() {
    for (var j = 0; j < stopAt; j++) segs[j].className = 'seg on';
    segs[stopAt - 1].className = 'seg hot';
    if (count) count.textContent = (stopAt * perSeg).toLocaleString('en-US');
    state.textContent = 'illustration only';
    meter.classList.add('stopped');
  }
  var reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  if (reduce) { finish(); }
  else {
    var n = 0;
    var timer = setInterval(function () {
      if (n >= stopAt) { clearInterval(timer); finish(); return; }
      segs[n].className = 'seg on';
      n++;
      if (count) count.textContent = (n * perSeg).toLocaleString('en-US');
    }, 55);
  }
})();
</script>
