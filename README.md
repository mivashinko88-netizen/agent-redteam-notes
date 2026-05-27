# Bug bounty hunting and LLM agent red teaming come from the same place

I spend roughly half my time hunting bugs on production web apps (Bugcrowd as [@vgapunk](https://bugcrowd.com/h/vgapunk), $15K+ in payouts) and half my time at [LemeBreak](https://lemebreak.ai), an AI security training platform that uses LLMs to generate vulnerable web apps on demand. Both halves are pointed at the same question from opposite directions: **what makes a system insecurely capable**.

For a human bounty hunter looking at a web app, the answer is a learned heuristic. You look at a login form and you know within seconds whether something feels off. You walk into a JWT laden auth flow and you are already reaching for the algorithm confusion playbook before you have read the source. The pattern recognition is built up over thousands of targets. None of it is in a textbook.

For an LLM agent operating in adversarial environments, the answer is mostly unwritten. The closest published precedent is Anthropic Frontier Red Team work showing autonomous agents can find smart contract exploits. But the experiential pattern recognition that makes a strong human pentester effective has not really been systematized into how we evaluate or harden agents.

I think the most interesting open question is whether that gap can be closed. Can the heuristics a bounty hunter uses to detect web app exploitability be encoded into evals that catch LLM agent failures earlier? Can the prompts that drive LemeBreak to reliably produce vulnerable code be flipped around and used to probe agents themselves? Can an agent be trained on the kind of structured curiosity that makes humans effective at this work without inheriting the harm potential?

I am writing this down because both of my day jobs sit at the intersection of these questions, and almost no one else has both perspectives at the same time. If you are working on similar problems, reach me at mivashinko88@gmail.com.
