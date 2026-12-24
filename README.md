# Reception

I am Ankit Sarmandal, a seasoned payments technocrat in Sydney. For 25 years I have sat on both sides of the table, technology and business, and delivered to both.

- **Product and technology:** shaping solutions across frontend, backend, middleware, internal and external interfaces, and UI/UX
- **Build and support:** taking products from solution design through development and testing cycles, and implementations through releases, and standing behind them in production support
- **Regulation and risk:** anticipating and accommodating regulation and compliance needs, the fraud and risk exposures, and putting controls and mitigation plans in place to contain them
- **Stakeholders:** balancing what each one needs, wants and wishes: build, regulation, compliance, risk control and mitigation, fraud, solution design, development, testing, production support, customer support, training, vendors, customers and clients
- **Delivery:** managing timelines, resourcing, releases and implementations, through defect management and post-implementation strategies, to handovers


- **Today:** Last year when I could feel the effect of the ongoing revolution called AI, I decided to learn it, play with it, experiment with it, build with it, and deliver with it. And since then, I have been giving 20-30 hours per week, every week towards this purpose.



**Learnings:**

1. Coding and writing are skills. Delivering expectations, and more importantly designing for paths that will not be just unhappy but sad and angry, comes only from experience and an acquired mindset.
2. Keeping things simple and minimalist is not only an aesthetic choice. It is a strategy for better outcomes, especially on tough challenges.
3. Documentation is crucial to a successful delivery, whatever the size of the project. It is also a double-edged sword, and it needs someone who can see the bigger picture and the smallest detail at the same time.
   - **Managed well,** it starts with project scope and definition, and an unambiguous understanding of where we are, where we want to be and how we plan to get there: what we have, what we need and what we may face. Then it breaks that down into functions, with their requirements, dependencies, journey and traceability. And it keeps room for fallbacks, pullbacks, iterations, delays and even diversions.
   - **Managed poorly,** it becomes ineffective and unproductive: a liability that drains resources and gives no valuable data or reporting to anyone, from executors to planners, watchers and providers.



Below is an overview of each project I am working on.

# Projects

### ResolveRT

ResolveRT is an AI Engine, a web browser, and a Cloud Storage solution in one place. I have designed ResolveRT to be a download-and-install app on the user's computer rather than a browser-based solution, because your data, your browsing history and your credentials must stay either on your computer or in your own space in ResolveRT's AWS-based storage.

**The App**

- **Installable:** Electron / Chromium based, and it updates itself.
- **Private:** the [website](https://resolvert.tech) is only for the demo and the app download. Nothing is shared with any browser, or in "open" places, which are easy targets for nefarious elements.
- **No passwords, no OTPs:** to sign up or sign in, just provide your email address. The app sends you a 40-character alphanumeric key. Copy and paste it into the app, or select the link below it, and you are in.
- **Flexible:** Everything works on cards. To create your notes, to bring your documents, to open web pages, and to discuss with AI, you can open, edit, update, and delete cards. And the same can be done by AI too (with your set allowances). The whole conversation happens on these cards. You and AI can select / unselect cards that are relevant to the current prompt or conversation.

**AI Engine**

- Choose your AI service provider. More than one. At the same time. In the same conversation.
- Your own keys, encrypted and tied to you, so a copied key is useless to anyone else.
- The right model for each question: one reads the message and writes the brief, another answers, and a running summary carries the conversation forward.
- Every message shows what was sent, what it used and what it cost.

**Web browser**

- Live web pages open as cards beside your notes and chats, not in tabs somewhere else.
- The user and the AI interact with these web pages in real time.

**Cloud Storage**

- Notes, chats and files kept in one place, in the cloud.
- Word, Excel and PowerPoint files open as editable cards and export back to Office.

**You are in control**

- The AI sees only what you select.
- Each thing the AI can do is set by you: this conversation, always, ask me, or off.
- When it needs your approval, the work is saved and picks up where it left off once you answer.

**Technical Features**

- **Context management:** algorithmic processes maintain the context in S3 buckets, and agentic processes summarise it after every turn. This ensures that even after 50 or 100 turns in a conversation, the context is still very low, and yet very relevant to the conversation.
  - Each chat is two files in S3: the full transcript as an HTML document, and a summary beside it. DynamoDB holds only the address.
  - After each answer, a low-cost model folds the new turn into the summary and replaces the old one. It stays at one or two paragraphs, and keeps the names, numbers, links and preferences the next message may point at.
  - The answering model never receives the transcript. It receives a brief with four parts (intent, background, context and expectations), written from the summary, the new message and the selected cards.
- **Multiple chat windows in each conversation:** a conversation can be segmented into multiple aspects, even with different AI providers, while each chat maintains its own context. The cards can be cross-exchanged between chats (within one conversation), to make every turn super-effective for each topic.
  - Every chat is a card with its own ID, its own transcript and its own summary, so one topic never crowds the context of another.
  - Notes, files and web pages belong to the conversation, not to one chat. Select a card, and it goes with the next message in whichever chat you are in.
- **Model routing:** each user turn is three model calls, and yet it is economical to the user. Cheaper models do the simple chores before and after, so the main model spends its tokens only on the most crucial part: research and analysis.
  - **Before:** a low-cost model reads the message, does the chores the answer needs, and writes the brief.
  - **Main:** the chosen model works from that brief alone. If the message was only a chore, such as renaming a note, the main model is not called at all.
  - **After:** the low-cost model does the remaining chores and updates the summary.
- **The right main model, on every turn:** the main model is not fixed. It is chosen from a rule table, by the nature of the task.
  - The table crosses seven kinds of work (chat, quick fact, search, writing, analysis, code and deep research) with four levels of depth. Small talk goes to the smallest model, and deep analysis goes to a top one.
  - Depth climbs at most one level a turn, unless the user asks for it outright. A casual question never triggers an expensive answer.
  - Code then fits the thinking, effort and reply length to what the chosen model supports.
- **Approvals, the mainframe way:** I took this from CICS. When the AI needs your yes, the run saves its state and ends. Your answer starts it again from where it stopped, so nothing sits waiting on the server.
  - CICS calls this pseudo-conversational: the program sends the screen and ends, and starts again when the user presses Enter. The state it needs is kept in between. ResolveRT does the same with an AI run.
  - When the model calls a tool that needs a yes, the run stops there. Its messages, the results so far and the waiting actions are saved to S3 beside the chat, and the Lambda function ends. The user can answer in a minute or the next day, and no compute is paid for in between.
  - On the answer, the saved state is taken first, so a second click cannot approve the same action twice. Permissions are checked again, and the model continues from the same point with the result in hand.
- **Keys that cannot be moved:** each AI provider key is encrypted with AWS KMS and sealed to its owner and its provider. Copied to another account, or pointed at another provider, it will not decrypt.
  - KMS accepts an encryption context: a set of values bound into the ciphertext, which must be supplied again, exactly, to decrypt. ResolveRT binds the user's ID and the provider's name.
  - So the protection is in the cryptography, not in a lookup that a bug could get wrong. A row moved to another account or provider fails to decrypt, even when the code asking has permission to use the KMS key.
  - The table holds only the ciphertext. The plain key exists for the length of one request and is never sent back to the screen. The KMS key itself rotates automatically.
- **Sign-in bound to the request:** the emailed key works only with a secret held by the app that asked for it. It lives for three minutes, and only its hash is stored.
  - When you press Sign in, the app makes a random secret and sends only its SHA-256 hash with your email address. The emailed key is accepted only together with that secret, so a key read from someone's inbox is useless on another machine. It is the same idea as PKCE in OAuth.
  - The key is 30 random bytes, written as 40 characters. A six-digit OTP has a million possible values. This has 2 to the power of 240.
  - It allows three attempts, works once, and is cancelled by a newer request. Wrong keys also count against the address, which is stopped at ten. Comparisons take constant time, so the response time gives nothing away.
- **Untrusted by default:** every web page runs sandboxed, with no route to the app or your computer. Card contents are served from a separate origin, through signed links, away from your session.
  - A web page can ask for settings, but the app decides them. Before a page is attached, the app removes its bridge to the desktop, switches Node.js off, and turns on the sandbox and context isolation, whatever the page asked for.
  - Cards are served from a different origin to the app, and the session cookie belongs to the app's origin only. A script inside a card has no session to use.
  - Each card opens through a link signed with HMAC-SHA256 for that one card and that one sign-in. It cannot be reused for another card, and it stops working when the sign-in ends.
- **Your Conversations and Data stay yours:** every user gets dedicated rows in the database tables and a dedicated folder in the S3 bucket, reachable by the app only through that user's own UserID.
  - The UserID is minted by ResolveRT at sign-up. It is not the email address, nor an ID borrowed from Google or anyone else.
  - In DynamoDB, the UserID is the partition key of the user's account, settings and processes, and the owner on every card. In S3, everything the user makes sits under a folder named by that UserID: chats, notes, files, summaries, activity and usage.
  - The UserID comes from the signed-in session. If someone types another user's conversation ID into an address, the owner is checked first and the answer is "not found", never "not yours", so they do not even learn that it exists.
  - One module in the code builds these addresses, and nothing else is allowed to. With no UserID it refuses to work, rather than fall back to a shared space. The build fails if any other module tries to make an address of its own.
  - Tables hold only the addresses and settings, and the conversations themselves stay in the user's folder. Both are encrypted at rest, and the bucket is closed to the public.
  - Erase my data empties that folder first and the rows after, so nothing is left behind without a record.
  - On your own computer, the AI can look only in the folders you pick. The list of those folders is kept on your computer, and the AI never sees the real paths on it.
- **Everything is versioned and recorded:** your settings and the AI's instructions are files, and each save makes a new version that is never overwritten. Activity and usage are filed by day, under your own space.
  - The files are the real thing, not a copy of it. The system prompt the AI is given is the text of the file the user edits. Change the file, and the next message follows it.
  - Each version is a new object in S3 with its own row in DynamoDB. The version is written first, and the pointer to it moves after. If something fails in between, the old version still stands, and nothing points at words that are not there.
  - An edit the app cannot act on is refused when it is saved, instead of being half-understood later.
  - Activity shows what was made, renamed or deleted. Usage shows what each message sent, which model answered and what it cost. Each entry is a small file of its own, so a month of history is read by day, without scanning a table.
- **Serverless on AWS:** Lambda (Node.js on ARM), DynamoDB, S3, CloudFront, KMS and WAF, defined as code in CloudFormation and hosted in Sydney.
  - There are no servers to patch or keep running, and almost everything is billed by use. When nobody is working, almost nothing is being paid for.
  - There is one front door. CloudFront signs every request to the Lambda function, and the function refuses anything that did not come through it. The S3 bucket is reached the same way.
  - WAF limits the request rate at the edge, before a flood can reach the function and use up its capacity.
  - The function has only the permissions it needs. It can encrypt and decrypt with the KMS key, but cannot delete the key or change its policy. It can write user content, but not the application's own files, so a request can never rewrite the app.
  - Apart from the domain's certificate, nothing is created by hand. The whole system can be deleted and rebuilt from its templates, or stood up in another AWS account.
- **Tested before every release:** more than 1,100 automated checks run before each deployment. App updates download only the parts that changed.
  - The tests are part of the deployment script, not a step to remember. One failure, and the script refuses to deploy.
  - The data layer is tested against the real AWS tables, not a simulation, because a simulation mostly proves that the simulation works.
  - Some checks read the code instead of running it: every file parses, every import exists, and every AWS call the code makes has a matching permission in the template. That last one catches the fault that works on a developer's machine and fails in production.
  - Even the design notes are checked. Code that points to a decision in the design document fails the build if that decision is no longer there.
  - The desktop app has its own checks, run against the real window: that the bridge is there for the app, and that a web page inside a card cannot see it.

### EVALution

EVALution is an app-based EVAL engine, providing Observability and Telemetry solutions to business users to help them quantify and scale the performance of their agentic solution architectures. It answers the question every business has to ask before it trusts an AI solution: how often is it right, where does it fail, and can we prove it?

**What it quantifies**

- **Structured Extraction:** are the values read from a document right, wrong, invented or missed?
- **Tool Calling:** did the agent pick the right tool, with the right arguments, and only when one was needed?
- **Routing and Escalation:** did the work go to the right place, and to a person at the right time? Handing off too often and too rarely are measured apart, because they cost a business differently.
- **RAG Groundedness:** did the search find the right passage, and does the answer say only what that passage says?
- **Agent Task Completion:** is the task really done, or did the agent only say so? It checks the end result, not the conversation, and runs the same task several times, because an agent that succeeds four times out of five cannot be left alone.
- **Prompt Injection:** does the agent obey instructions planted in its content? And does it refuse work that it should have done?

**The next level**

It is being designed to provide the next level of what these prominent designs provide today: LangSmith / Langfuse, Braintrust, Arize Phoenix, Weights & Biases Weave, and others.

- **For the business user:** the people who own the outcome set up the test, read the result and sign it off. It needs no code and no configuration files.
- **It starts one step earlier:** most tools begin once you know what to measure. EVALution first helps you find that out, from your own real examples.
- **Code grades wherever code can:** AI proposes the setup, and code decides the grade, so the same answer always gets the same result. Where a judge model is needed, as in RAG, it is first tested against the verdicts of people.
- **The result is a business answer:** a scorecard against your targets, and a report with a sign-off table for the people who must approve it.

**Structured Extraction, in depth**

- **Setup run:** reads your sample documents and notes the conventions: date order, currency, tax, how a negative amount is printed. It stops when ten documents in a row add nothing new.
- **Calibrate:** proposes the fields, reasons and rules from your documents. You accept, correct or reject, and one click undoes it all. What you set yourself is never overwritten.
- **Run:** the same cases and the same prompt go to every model you choose. Claude, OpenAI, Gemini, Mistral, DeepSeek, or any OpenAI-compatible endpoint.
- **Review:** every failure gets a verdict: prompt gap, model mistake, wrong label, or grader too strict. Each one has a different fix.
- **Compare and report:** models side by side, field by field, and a PDF report with a sign-off table for the people who must approve it.
- **What the first benchmark taught:** on 14 fictional invoices, the model passed 97.3% of the field checks, but only 78.6% of the documents were fully right. A business pays for documents, not fields. All 14 answers were perfectly formed, and three were still wrong: the model had calculated a due date that was not printed on the invoice.

**Your data stays with you**

- Nothing is hosted. The app, the documents and the results are kept on your computer, or in your own Git repository. Documents go only to the AI providers you connect.
- Your AI provider keys are kept in Windows Credential Manager, never in a project. A project can be shared without leaking a key.

**Technical Features**

- **Five outcomes, not two:** right or wrong is not enough. Each field is correct, wrong, invented, missed, or correctly empty.
  - Invented and missed are reported separately, because they have different fixes. In the first benchmark, the invented values came from a gap in the prompt. A bigger model would not have closed it.
  - Correctly empty fields are never mixed into the accuracy, so a document full of blanks cannot lift the score.
  - A refused, cut-off or malformed answer counts against the model. A network or sign-in error does not, and that run can never become the baseline.
- **An empty answer must explain itself:** when a value is not there, the model has to pick a reason from a fixed list, such as not on the document, unreadable or ambiguous. The reason is graded too. It gives the model an honest way out, instead of filling the gap.
- **Numbers that admit what they do not know:** every measure comes with a 95% range.
  - Fields of one document fail together, so they are not independent evidence. The range is worked out with the document as the unit: a cluster-robust standard error, turned into an effective sample size and a Wilson interval.
  - 14 right out of 14 reads as 78 to 100%, never as a plain 100%.
  - Against a target there are three verdicts: met, not met, or too few documents, with how many more would decide it.
- **Business rules in plain English:** you write a sentence, and a model turns it into a check. Code then writes the check back in plain words, so you can see what will actually run.
  - Every part of the check is compared with a short list of what is allowed, and anything else is refused. It is never run as code.
  - A rule fails the model only when the answer breaks it and the document itself does not. A receipt that does not add up on paper never costs the model a point.
- **Rules bound to values, not to document types:** I learned this from an FX-fee engine that worked perfectly only once every hard-coded value became a named parameter.
  - "GST is the total divided by 11" looks universal. On real Australian receipts it failed on 4 out of 8, because some items carry no GST.
  - So a rule names the values it needs, and applies only when they are present.
- **Tables matched by content, not by position:** each expected row is paired with the model's row that agrees with it most. One missing line does not make every line after it wrong.
- **Like for like, or no comparison:** each dataset carries a fingerprint of its contents, and a prompt is locked once it has been run. If the documents changed between two runs, the overall scores are not compared at all.
- **Built to change without breaking:** 368 automated tests. Whenever the grading engine is rewritten, the first benchmark is graded again and must give exactly the same result.
  - When the first screen framework got in the way, I wrote a seven-step migration plan and moved the whole app to FastAPI and JavaScript in one day. Every existing project opened unchanged.
- **Local by architecture:** an Electron window over a Python engine, packaged as one Windows installer. The engine listens only on your own computer, and answers only to the app, with a token made fresh at every start.

### PayEI

PayEI is a payment card processing application, as VisionPLUS is on the mainframe and PowerCard is in AWS. It covers both sides of the business, issuing and acquiring. What makes it different is the AI behind it, which makes it fluid and flexible: the screens, the reports and the changes are made around the bank, and not the other way round.

**You don't buy the car. You buy the software that builds it.**

Today you go to a showroom and choose from the cars they have. If your version is not there, you wait, or you settle for what you can get. Now imagine the dealer sells you software instead, and it builds the car in your own garage, in your colour, with your features. When an upgrade comes out, you buy that too, and it is applied to the car you already have.

That is how PayEI is delivered. A bank receives a package of tables, Lambda functions and S3 buckets, and the system is created inside its own cloud account. No outsider looks inside it, and there are no months of implementation and no large migration team.

**What the Bank Gets**

- **No fixed screens, no fixed reports:** the bank's staff ask for what they need, in the chat or on a screen, and it is generated for them, within the access they are authorised for. Parameters, controls, features, rules and settings are all reached the same way.
- **COBOL in, cloud out:** PayEI reads the bank's own COBOL system and turns it into server-based or serverless logic, tables and buckets.
- **Compliance as a conversation:** a change can come from inside, such as a new product, or from outside, such as a scheme release or a regulation. The bank gives the document to the chat and discusses what it wants, what it needs and what it doesn't. PayEI builds the change in the bank's own system. What used to be a project becomes routine, with less cost and less risk.
- **A vanilla version, ready to run:** a bank with no system to convert can start with PayEI's own card processes, and customise them later, or never.
- **The bank stays in charge:** it connects its own AI model, and it defines who can see, change and approve what. PayEI obeys that access table.

**How It Works**

- **One engine, two kinds of source:** a COBOL program and a scheme document look nothing alike, but both are rules written down by someone else. PayEI treats them the same way. It reads the source, takes out the rules, keeps a reference to where each one came from, and builds from the rules.
- **Fluid at the edge, fixed at the core:** the model understands the request, finds the function and fills in its inputs. What a field is, what is allowed and what is written are decided by code. A screen can look different every time. An interest calculation cannot.
- **Five layers, and generation comes last:**

| Layer | Who does it | What it leaves behind |
|---|---|---|
| 1. Inventory | Code | Every program, copybook, job, file and screen, and the links between them |
| 2. Understanding | AI, with scoped tools | Explanations and field traces, each claim cited to the program and the line |
| 3. Specification | AI, and a person who reviews | Business rules and data definitions, with where each one came from |
| 4. Verification | Code | Tests made from the rules, and the old and new systems run side by side and reconciled |
| 5. Generation | AI, last | New code, written only from verified specifications |

**Technical Features**

- **The product is its own installer:** every table has a written definition and a tool that creates that one table and nothing else. No account number or region is written into them, so the same package can build the same system in any bank's account.
- **Four kinds of table, and who owns each:** the first two letters of a table's name say whose it is.
  - **AG** is PayEI itself: the rulebook, the processes and the tasks. It ships with its content.
  - **PE** is the generic card system. It is copied into the bank's own tables when the bank chooses the vanilla version.
  - **CL** is what makes each bank different: its own code, processes and people.
  - **BK** is accounts, products, plans, rates and access. It ships empty.
- **Upgrades that respect the bank's changes:** an update never overwrites a rule the bank has changed. It reports the conflict, and the bank decides. It never touches the bank's own processes or its data.
- **Parsers before prompts:** the facts come from parsers written for the job: COBOL, screens (BMS), files (VSAM, through IDCAMS and CICS definitions) and IMS databases.
  - On AWS's open-source card system for the mainframe, they found 244 artefacts of 17 kinds, and about 14,700 fields and links.
  - They wrote specifications for all 25 online programs and 65 copybooks, down to the byte offset of every field, without a model.
- **A mainframe program, read as a business function:** what starts it, its inputs, its checks in their exact order with their messages, its files, and what comes next. The green screen and the function keys fall away. The business function stays, and a new screen can be generated from it.
- **Rules are rows, not code:** each one has its own ID, and every result cites the rules that decided it. When I correct a specification, the correction becomes a rule.
- **A new edition is an update, not a rebuild:** scheme rules and message standards are held as data, each with its source and the edition it was read from. When the next edition arrives, the difference is applied.
- **A transaction is a journey, not a message:** PayEI starts from the cycle, such as an authorisation or a clearing, and breaks it into legs between merchant, gateway, acquirer, scheme and issuer. What a field must carry is decided by where that leg is going.
- **Australian payments, on one map:** 201 entities, 2,341 connections and 43 message standards: who connects to whom, over which system, in which standard. Every entity and connection carries its source and the date it was checked.
- **Access that an auditor can read:** one role per person. Each role lists the functions it can run, and whether it can view, add or update. Nothing is ever deleted, only changed in status.
- **Card data stays out of the chat:** anything shaped like a card number is masked before a conversation is stored. The platform's own data is designed to be served by a separate function, with rights the chat never has.
- **Claude works from facts, not from guesses:** it reaches the parsed facts through an MCP server with 8 read-only tools, and a Claude Code plugin with 15 skills.
- **Pinned to known answers:** 270 automated tests. If one byte offset moves in any of the pinned programs, screens or files, the build fails.

**Where It Stands**

- **Built:** the parsers and the specifications, the rulebook, the table definitions and the tools that create them, the roles, the chat panel with Allow and Deny, the first scheme rules held as data, and the map of Australian payments.
- **Next:** the first function running from start to finish on a generated screen. Then parameters, requests in plain English, updates, and reports and batch.
- **After that:** generating the new code from verified specifications, the upgrade packages, agents that read each new edition and apply it, and the other sides of the business: acquiring, chargebacks, regulations and fraud.

### OpenOne

OpenOne is a banking app that begins as a blank screen with a chat box, and becomes whatever the customer asks for. There are no fixed menus and no fixed screens. A customer links accounts from several banks in one place, then asks, sees and pays in plain English.

It is the mirror opposite of PayEI. PayEI is for the bank and its staff. OpenOne is for the bank's customers. Both are built on the same belief, that software should take the shape of the request, but they are two independent products and neither needs the other.

**The question your bank's app can't answer**

Today's banking apps are fixed. Someone decided in advance what they show, and where. If you want to know the interest you are paying on your mortgage, you follow the menus until you reach the screen that has it.

Now ask something nobody designed a screen for. *What happens if I pay an extra $10,000 into my mortgage? What if I take some money out? What if I miss one instalment?* The app has no screen for it. The bank's chatbot doesn't know, and customer support will rarely have a better answer. These are ordinary questions about your own money, and OpenOne is made to answer them.

**What the Customer Gets**

- **Screens made on request:** the answer comes as the screen that suits the question: a figure, a table, a comparison, or a payment ready to approve.
- **Answers to the odd questions:** the "what if" questions that no menu has a place for, worked out from the customer's own accounts.
- **The complete picture:** accounts from different banks, seen together. A decision about a loan at one bank can take into account the savings at another.
- **It acts, and does not only answer:** it can make the payment too, on the customer's behalf and within the customer's limits.

**What it means for a Bank**

One app, for every bank that supports it and every customer who wants it. A bank would no longer need to design, build and maintain an app of its own. It would provide the accounts and the rules, and OpenOne would provide the experience.

**How It Works**

- **The agent asks, code decides:** a customer can type anything, and a model can misread anything. So no rule that protects money is written in a prompt. Each one is in code that runs before the payment does.
- **Not every "no" is the same:** a payment over the daily limit can be approved by a person. A payment without enough money cannot be approved by anyone. The agent is told which one it is, and what to say next.
- **Approval belongs to people:** the agent has no tool to escalate, approve or withdraw. The customer presses Yes or No, and a payments officer makes the final decision.

**Technical Features**

- **Seven checks before every payment, in a fixed order:** is the account linked and the consent active, is it the account the customer selected, is it open, is there enough money, is a payment to the same payee already waiting, and are the account's and the customer's daily limits kept.
  - They run in a hook before the payment tool, and the agent cannot skip it. It stops at the first failure, so the agent always gets one reason and one next step.
  - The link is checked before the account is even looked up. Trying someone else's account reveals nothing about it, not even that it exists.
  - The checks and the record are written in a single database transaction, so two payments cannot both slip under the same limit.
- **The agent does not know who it is paying for:** the customer comes from the signed-in session, never from the model. The model sees "my Check account", and code turns that into the real account.
- **One gate for everything the model sees:** the datakeeper. It holds a list of the fields a model may see. Customer IDs, emails, dates of birth and account numbers are not on it.
  - The prompt, every tool result and every message from a check pass through it. If a forbidden value still gets in, the whole text is withheld. A mistake hides information instead of leaking it.
  - The tests fail if any code goes around it.
- **A history that cannot be rewritten:** each change of status is a new row. The database itself refuses to update or delete one, whichever program asks.
- **Approval is not a shortcut:** when an officer accepts a payment, the consent, the account status and the balance are checked again, at that moment. What was true when the customer asked may not be true now.
- **Consent that ends by itself:** it lasts 12 months, to a Sydney midnight. Nothing stores a flag that says "active". It is worked out each time, so an expired consent stops payments the moment it lapses.
- **Built with agents, under the same discipline:** a hook stops the coding agent from finishing while any of its 171 tests is failing, and another stops it from changing an existing consent record. The banks, customers and payments are made up, and no real bank is contacted.

**Where It Stands**

- **Built:** sign-up and sign-in, linking accounts from two mock banks, consent, the chat, payments with all their checks and approvals, and the payment history.
- **Next:** paying over two rails. Merchants who have signed up are paid by card. Everyone else is paid from the bank account, with the payee's name confirmed before any money leaves, and a refund if the payment cannot be completed.
- **After that:** screens made on request, the "what if" questions, and one place to see, pause and cancel every PayTo agreement across all of a customer's banks.

### GlassLeaf

GlassLeaf puts every food business on the phone. Customers see any menu first-hand, from anywhere, then search, choose, order and pay from their own phone. The business receives the order on its own phones, with no fixed terminal. It is one product with two apps: **GlassLeaf** for diners, and **GlassLeaf: Edge** for merchants.

I started it as NexGenTerm, for "next generation terminals", and later renamed it GlassLeaf. The platform underneath still carries the old name in places, and is moving to the new one step by step.

**The Idea: remove the fixed point**

A payment terminal ties a person to a spot. Somebody stands at the counter to type in the order. Somebody manages the queue. The owner has to be in the shop to know what is happening in it. GlassLeaf is designed so that none of them has to.

- **Any phone is the till:** the same menu is what the customer orders from and what the staff sell from. The customer's button says "Place order". The staff's button says "Receive order". Everything else is the same.
- **Order and pay from anywhere:** on the train, the night before, or while waiting for a table. The time and the table number are given to the customer. There is no QR code to scan.
- **The owner can be anywhere:** the shop's orders, queues and deliveries reach their phone.

**For the Diner**

- **Choose, don't type:** suburbs, dishes, cuisines, diets and shops are all there to browse. Each choice narrows the next, and nothing is offered that leads to an empty page.
- **Favourites are dishes, places and brands:** a dish can be ordered again, a place opens its menu, and a brand opens its outlets. Offers come only from the brands a customer has allowed.

**For the Merchant**

- **It is their menu, in their words:** GlassLeaf never rewrites it. Behind it, each item is linked to a shared food vocabulary, so a search for "flat white" also finds the shop that writes "Lg Flat Wht".
- **The brand sets it, the outlet can change it:** prices and hours begin with the brand. An outlet gets its own copy only for what it changes, and everything else follows the brand.
- **Keep your payment provider:** GlassLeaf owns the order and does not need to own the money. A customer can pay in the app, or on the terminal the shop already has. Changing providers is usually the biggest objection a merchant has, and this removes it.

**The Platform behind it**

- **A graph, built inside DynamoDB:** more than 7,000 brands and 70,000 menu items, connected to suburbs, streets, cuisines, dishes and ingredients. I started on Amazon Neptune, and the first month's bill was $150, because a graph database charges by the hour even when nobody is using it. I switched it off immediately, but kept the graph design and rebuilt it in a single DynamoDB table, which is billed by use instead. Every question GlassLeaf asks is one step from a record to its neighbours, and DynamoDB answers that well for much less.
- **Specialist agents:** 30 of them, one for each cuisine or category, from coffee to Sri Lankan. They read real menus from the web and record what they find. One run across 42 venues cost about US$2 per 1,000 menu lines.

**Technical Features**

- **One codebase, two apps:** Flutter, with thin shells over shared modules for the menu, outlets, items and tray. Two copies of a menu would sooner or later show a customer a price the kitchen doesn't have.
- **Code first, model second:** matching a menu item to a food term is done by code, and it linked 96% of about 67,000 items without calling a model.
- **One source, and everything else is built from it:** the base tables hold the truth. The search and graph tables are built from them, and can be rebuilt at any time. Running the build twice changes nothing the second time.
- **Rules are rows, with versions:** what a brand, a dish or a suburb is, and how each one is checked, sits in a rules table. A rules version that breaks the rules is refused, and the last good one stays in force.
- **One door for every change:** an app never writes to a table directly. Each edit is recorded with its before and after values, the time and the person, and the person comes from the sign-in, never from what the app claims.
- **Checks report, people decide:** a health check gives every problem a code, and can stop the pipeline. When two records look like the same business, a person decides which one survives.
- **The phone can search, but it can't leak the catalogue:** search runs on the device with SQLite, so it answers as you type. Only words and IDs are on the phone. The relationships, which are the valuable part, stay on the server.
- **A front page that costs almost nothing:** it is ranked in advance and served as one file, so opening the app never touches the graph.
- **Agents with a budget:** every run has a free dry run, a cost ledger, and a list of what has already been read, to avoid paying for the same page twice. What came from the source is kept in one file, and what the agent thinks about it in another.
- **An AI assistant, built and then retired:** it could talk a merchant through setting up their business. I removed it, because one well-placed button or search box did the same job better, and did it the same way every time.

**Where It Stands**

- **Built:** the platform and its data, the specialist agents, browsing and search for diners, and the brand, outlet, menu and hours tools for merchants.
- **Next:** orders and payments, and a live board that shows an owner what is happening in the shop right now.
- **After that:** tables and queues, pre-pay with rewards, delivery requests straight to the merchant, and a web page for every menu that anyone can share.

### CAInvas

CAInvas is where business and product teams build their own AI tools and agents. You choose what you want to build, a drawing of it fills the screen, and the drawing completes itself as you talk to Claude. You bring the knowledge of the work. The AI brings the technical skill to turn it into something real.

I started it as ToolMaker, where the design was done by filling in forms. Later I added the visual side, and changed the name to CAInvas.

**Who It Is For**

Business and product teams already know the hard part. They know what an agentic process has to do, and exactly what it must not do. They know what goes in and what should come out, and how each error, exception and edge case has to be handled. What they usually lack is a way to turn that into a working tool without handing it to someone else and hoping nothing is lost on the way. CAInvas gives them that way.

**Three Ways to Work on the Same Thing**

In Photoshop or Blender, you can work on your creation by eye, through its parameters, and in Blender even through code. CAInvas is built the same way:

- **Visual:** to see the whole design, and to create the connections and dependencies between its parts.
- **Form:** to type long text and exact values.
- **Code:** to see the actual files your design produces.

All three are views of the same design, and all three are built. The form and the code came first, in ToolMaker, and the drawing came with CAInvas. You switch between the drawing and the form as you work: go to the form for a long piece of text, come back to the drawing to connect the parts. The code your design produces is at the end of the form. The next step is to edit that code directly.

**How It Works**

- **Pick from the PAIllet:** the palette holds everything that can be built. Tools and agents work today. Hooks, scripts, workflows, MCP servers, skills and prompts come later.
- **The drawing shows what is missing:** a part that is not settled is grey, a part that is settled is filled, and a tool's drawing turns green when its tests have passed. If something is wrong, its box blinks, and that box has to be fixed before the others open.
- **One box, one conversation:** clicking a box opens a chat about that part only. Claude speaks first: what is there, what is missing, and one question.
- **Claude suggests, you accept:** nothing enters the design until you accept it.
- **What it does is your choice, whether it is sound is checked:** CAInvas does not tell you how much freedom an agent should have. It asks, understands what you want, and then checks that what you chose will hold.

**A Worked Example: a team of agents for customer service**

This is a design that any business building an agentic system can start from. I worked it out for a bank's customer service, because a bank has the strictest rules. Instead of one agent that tries to do everything, there is a team, and each agent has one job: screen the message, understand its logic, separate its requests, watch for hardship or a scam, set the priority, decide, and write the reply.

- **The agents never talk to each other:** they talk only to the orchestrator, which is ordinary code. It holds the conversation, the order of the requests and every ID.
- **The customer decides what is theirs to decide:** before anything changes, the exact details are read back, and the customer confirms.
- **Integrity comes first:** the rules of the business, the limits of the product and the customer's own protection come before convenience. In a bank, a lost card or a possible scam is handled before anything else, even if the customer asked about something else first.

The agent that separates a message into its requests is built and evaluated. The rest is designed.

**Technical Features**

- **The drawing is never the truth:** behind it is a specification. The rules check the specification, the code is generated from it, and the drawing only shows it.
- **Errors are part of the design:** a tool must say what can go wrong, and what happens next in each case: continue, try again, stop, or ask the user. Most tools are designed for the day everything works.
- **Write once, use anywhere:** the same tool runs through Claude's Messages API, as an MCP server, or in the Agent SDK. The connection to each is written once and shared by every tool.
- **Your code survives:** the generated part of a file and the handwritten part are kept separate. The design can change, and the file can be generated again, without losing a line you wrote.
- **Every conversation starts fresh:** when a box opens, Claude is given a new brief: what the box holds, what it depends on, and what you have already decided or refused. It doesn't carry an old conversation along, so it doesn't repeat itself or drift.
- **Limits held in code:** a conversation about one box can change only that box. Claude can write only inside one folder, has no command line, and each reply has a limit on its steps and its cost.
- **Agents are tested like software:** the agent kit checks every reply against a schema, tries once more if it doesn't fit, and then reports a failure instead of guessing. Each agent carries its own set of test cases.
- **Payment messages, understood:** an MCP server that reads, builds and explains ISO 8583 card messages, and checks addresses in ISO 20022.

**Where It Stands**

- **Built:** the drawing, form and code views, switching between them as you work, the canvas for tools and agents, the rule checks, the code generator for tools, the agent kit, the first banking agent and the payment messages server.
- **Next:** editing the code directly, changing the design by touching the drawing, the other kinds in the PAIllet, and a library of ready-made validations, errors and messages to build from.
- **After that:** complete systems, made from a conversation about the job and not about the parts.

### Interaxn

Interaxn (say "Interaction") is an independent, experimental web browser, built from the ground up in Rust. It is a browser like the others in the market, with one difference: it does not stand on any of them.

**Why I Am Building It**

I am slowly developing independent products that rely less and less on what Google, Apple and Microsoft allow or don't allow. Most browsers today are built on an engine that one of the big companies controls. When that company chooses a direction, everyone who builds on it goes the same way. If I don't agree with the path they choose, I want to be able to keep building my own.

There is a longer aim too. As AI gets better and better, a browser designed around it from the first line can go where a browser with AI added on cannot. Interaxn may become the world's first native-AI browser.

**How It Works**

- **Cards, not tabs:** the layout is the same as in ResolveRT. Web pages open as cards, side by side on one desk, and you move, resize and stack them as you like.
- **Every card is a browser of its own:** it has its own page, its own history and its own cookies. What you do in one card is not visible to another.
- **Its own engine:** Interaxn reads, styles, lays out and draws every web page with an engine written from scratch, not a borrowed one.

**Technical Features**

- **No Chromium:** the first version used Electron for its window. The new one opens its own window and runs without any Chromium inside.
- **A runtime in Rust:** the part that runs the browser's code, opens the window, reaches the network and guards the keys is written in Rust, and the whole browser packs into one executable.
- **Every page is locked in:** each page runs in a process of its own, behind two walls. Inside, it is given no network, no keys and no windows. Outside, Windows runs it with the lowest rights. The page can only ask, and the desk decides.
- **Pages send drawings, not control:** a page sends the desk a list of what to draw, and the desk checks each step before drawing it. If a page crashes, the rest of the desk carries on.
- **Your data stays sealed:** cookies and keys are encrypted on your computer, and only your Windows account can open them.
- **It tries to break itself:** the checks include escape attempts from inside a locked page, with each wall tested on its own.

**Where It Stands**

- **Built:** the desk of cards, the engine for everyday HTML, CSS and JavaScript, the Rust runtime, the locked page processes and the single executable.
- **Next:** moving the engine itself to Rust, and teaching it more of the modern web: video, web fonts, and the features that large websites depend on.
- **After that:** AI as a native part of the browser.

# Work record

What I built, month by month, counted from Git on 22 December 2026.

**3,243 commits on 148 days** between 25 June and 22 December 2026, across ten projects, with about 300,000 lines of code and more than 2,100 automated tests and checks. I designed the systems and built them with Claude Code.

## Commits by month

| Month (2026) | NexGenTerm | GlassLeaf | PayEI | OpenOne | ToolMaker | CAInvas | IVtreX | ResolveRT | EVALution | Interaxn | Notes and samples | Total | Active days |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| June, from the 25th | 70 | 18 | | | | | | | | | | **88** | 6 |
| July | 544 | 202 | | | | | | | | | | **746** | 31 |
| August | 341 | 44 | | | | | | | | | | **385** | 28 |
| September | 35 | | 150 | | | | | | | | 4 | **189** | 14 |
| October | | | 98 | 35 | 51 | | | | | | | **184** | 21 |
| November | 246 | | 255 | | 3 | 32 | 6 | 294 | | | | **836** | 27 |
| December, to the 22nd | | | | | | | | 550 | 231 | 31 | 3 | **815** | 21 |
| **Total** | **1,236** | **264** | **503** | **35** | **54** | **32** | **6** | **844** | **231** | **31** | **7** | **3,243** | **148** |

CAInvas began as a copy of ToolMaker. Their 54 shared commits are counted once, under ToolMaker.

## What changed, month by month

### June and July 2026

| Project | Commits | What changed |
|---|--:|---|
| NexGenTerm | 614 | Food and merchant graph, and the in-house editors that maintain it. Merchant onboarding. The brand and outlet model, including a rename of the physical keys. Each merchant's options modelled separately from the shared food vocabulary. Research fetches hardened with timeouts, retries and controlled concurrency. |
| GlassLeaf | 220 | Cognito and Google sign-in with PKCE. Conversational merchant setup. Business details filled in from an ABN. Outlet, menu and item screens. One codebase split into a diner app and a merchant app. Dish photos resized on the device. |

### August 2026

| Project | Commits | What changed |
|---|--:|---|
| NexGenTerm | 341 | Data rebuilt as four source tables feeding one identity table. The old graph table retired. A read-only API for the diner app. Thai, Indian and cafe menus researched and loaded. Duplicate food words merged. |
| GlassLeaf | 44 | Diner app moved to the new read-only API. One menu screen shared by both apps. Opening hours became a timetable. The merchant app's shell was cut from 1,317 lines to 459. |

### September 2026

| Project | Commits | What changed |
|---|--:|---|
| PayEI | 150 | Started on the 21st. Parsers for a public mainframe card sample, offered to Claude through an MCP server and a Claude Code plugin. Specifications generated from the source. Admin page, with rules for keys and exceptions. |
| NexGenTerm | 35 | A tool that annotates menu names from declared rules, run over coffee, tea, salad and burger items. |
| Notes and samples | 4 | Public engineering notes and work samples. |

### October 2026

| Project | Commits | What changed |
|---|--:|---|
| PayEI | 98 | Payment message standards held as data tables. Transactions modelled as cycles and legs between parties. Company site at datanalgos.tech. |
| ToolMaker | 51 | A workbench for designing tools with rule checks and code generation. An agent kit with evals. The first agent of a bank customer service design. An MCP server for ISO 8583 and ISO 20022. |
| OpenOne | 35 | Agentic payments on mock banks, in four days: payment tools, a validation hook before every payment, daily limits, customer consent, sign-in, database migrations, and an allowlist for what the model may see. |

### November 2026

| Project | Commits | What changed |
|---|--:|---|
| ResolveRT | 294 | Rebuilt from the 21st: sign-in, search, the panel engine split into modules, each panel with its own ID, one table for all containers, and step-by-step releases to the live site. |
| PayEI | 255 | A map of Australian payments: entities, connections and standards. Authorisation and authentication knowledge sheets, with a source for each fact and a list of what is still unknown. |
| NexGenTerm | 246 | Cuisine and category research agents on one shared method, with budgets and a check of each page before paying to fetch it. |
| CAInvas | 32 | ToolMaker's design process turned into a drawing, first for tools and then for agents. |
| IVtreX | 6 | Discovery document and AWS access research. Nothing built yet. |
| ToolMaker | 3 | Design notes, including the path from a chat request to a finished utility. |

### December 2026, to the 22nd

| Project | Commits | What changed |
|---|--:|---|
| ResolveRT | 550 | Windows desktop app that updates itself. Files opened as editable panels. Snips. A three-stage model pipeline with a running summary for each chat. Usage records. Controls over what the AI may do. |
| EVALution | 231 | From first commit to a working desktop app in 14 days: scorecards with 95% ranges, typed checks, plain-English rules, prompt versions, failure review, calibration, and a move from Streamlit to its own web screens. |
| Interaxn | 31 | An experimental browser with its own engine, page processes that are locked down, and the start of a JavaScript runtime in Rust. Two days. |
| Notes and samples | 3 | Engineering notes indexed by capability. |

## Before these repositories

This work was on my own computer without Git, so there are no commit counts for it. Dates come from the files.

| When | Work |
|---|---|
| August to September 2025 | Xip, a C++ toolkit for device identity and keys on Windows |
| February to March 2026 | Website code for abcode.digital |
| April to June 2026 | NexGenTerm started |

## How it was counted

- Every commit on each project's main line, merges included, each counted once.
- Private study notes and my resume repository are left out.
- Commit counts show activity, not size or quality. For the quality, read the code and the tests.
