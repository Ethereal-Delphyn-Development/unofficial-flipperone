# Guidelines (v0.1)


1. AI
2. Repo Structure
3. Workflow
4. Documentation



## AI

This project is driven by human passion, commitment, and love. And so, we would like to limit the usage of AI throughout the entirety of this project. AI is a wonderful tool, but it definitely cannot replace a human. 

What you may use AI for in your work:

- Fixing errors;
- Throughput testing;
- Penetration testing for security;
- Raw processing power;
- Analysis of huge amounts of data;
- Assistance (as a tool).

What you may **not** use AI for in your work:

- Vibecoding;
- Instances of programming where the AI does the majority of the work;
- Documentation writing;
- Using it to replace minimal work;
- Having agents e.g. Claude Code contribute directly to the repository.


The reason for these limits, is to prevent so-called "AI Slop" from accumulating in our content. While of course, usage of AI is not fully prohibited, it is best to minimise such exposure beforehand. 
Even with the limits such as documentation writing and programming, you may use AI for end polishing or fine-tuning the correctness of your documents. The same goes with programming — fixing errors and polishing formatting.

The general idea is for the work to be done by you. So that you yourself, as the developer, understand what you have written, and can work on your work at anytime in the future.

**TL;DR: Work should be majorly human-driven, while responsibly using AI as a tool.**

---

## Repo Structure

To better organise our workflow, the repository must be properly structured. 

Here's the general layout:

- main branch — this is where the face of the project lives, and the starting point;
- collaborator-made branches — this is the main deal, here lives the content of each different mini-project.

---

## Workflow

#### Branches

Whenever you want to create something new, make a new branch. Please **never** touch the main branch, ever. You may create as many branches as you wish.
However, there is a general workflow that you *could* (not required to) follow:

- Main branch of your project (for example, "Tree");
- Testing branch of your project ("Tree [TESTING]");
- Development branch of your project ("Tree [DEV]").


#### Issues

It is recommended that you assign issues to yourself, or any other collaborators whenever you wish to test their software. This is so that it is easier to keep track of commits and revert back anytime something breaks.


#### Pull Requests

Try to request pulls whenever you make a change from your development to your testing branch, and your testing branch to your main branch. Or any other branch in general. 

Please try to avoid merging other collaborators' branches. If you have to, **always** make a pull request!!!


#### Testing

It is *highly* recommended to test your software in a dedicated testing branch, before pulling it to your main branch. This is due to the fact that your main branch will be used by users, and it would be unpleasant for them to experience untested software.


---

## Documentation

Each project should have the following documents:

- README.md;
- docs/LICENSE.md;
- docs/third_party_LICENSES.md;
- [OPTIONAL] docs/{your_own_documents_such_as_a_manual}.

A copy/template of docs/LICENSE.md and docs/third_party_LICENSES.md can be found in this directory.


#### README.md

The README.md must have clear, consice, and structured information regarding the utilisation of your project. 
You can follow this checklist when making a README.md:

- What this software is for — what problems does it solve?;
- How this software works — in short detail;
- How would the user install and setup this software?;
- How would the user **use** and go about with this software?;
- Is there anything that you would explicitly mention the user to know?;
- Do you have any optional manual documentation that you have created in docs/? — let the user know where to read;
- How is this project structured?;
- How can anyone contribute and help you develop the software? — (perhaps specify how to create an issue with a specific template?);
- Do you have a FAQ/Troubleshooting section?;
- What configuration options exist (if any), and where are they documented? — (would be better if it's located in docs/{your_own_documents_such_as_a_manual})
- Do you plan to include visuals and screenshots/GIFs for a better experience?;
- Did you mention that this software includes third party licenses located in docs/?;
- Did you list which license the software uses and where it's located? — (remember! The license is in docs/LICENSE.md!);
- Roadmap/TO-DO list for the future? — (if any).

If the README.md becomes too long, you can always cut down the information and keep it short. The information you cut down could be moved to docs/{your_own_documents_such_as_a_manual}. 
This isn't a strict checklist, but this is what makes a README.md very clear. Although, making it too long would discourage the user from reading it.


---

Hope these guidelines help improve our workflow together, and structure our project beautifully. 
Guidelines are subject to be updated.
