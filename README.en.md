# <img src="docs/images/masterbao-mark.svg" width="36" height="36" align="center" alt=""> MasterBao

[简体中文](README.md) · **English**

MasterBao brings Codex, Claude, WorkBuddy and Google Antigravity into one conversation on macOS. Give them a task, attach your files, and follow the work through to delivery. You can see who said what, who sent each file, and open the finished work right in the conversation.

The screenshots in this guide use English labels and sample conversations.

![The desktop app comparing two print quotes, with recent tasks in the sidebar and the team's recommendation in the conversation](docs/images/desktop-chat-en.png)

## Getting started

1. **Choose a model and reasoning effort.** Open Settings (设置) and find your assistant under Current models (当前模型). To use Gemini, select it from the **Model** menu in the Antigravity row, then choose a level under **Reasoning effort**. For example, Gemini 4 Carbon offers Low, Medium and High. The models and levels you see depend on your account.
2. **Describe what you want back.** Select New chat (新对话) and tell the team what you need. To give Gemini a specific job, try “Ask Gemini to check the shipping charges on both quotes.” Use Add attachment (添加附件), or copy a file in Finder and paste it into the message box. If you dictate a message, you can edit the transcript before sending it.
3. **Read the result and follow up.** Save the delivered files or ask for a revision in the same chat. Select View full conversation (查看完整对话) to read each assistant's contribution in order, including review comments, revisions and attachments. You can come back to the task later from the history in the left sidebar.

You can follow Gemini’s progress in the chat. After three minutes, MasterBao cancels a request if it can confirm that work has not started. Once it detects that Gemini is generating a response, it shows that work is underway, even before any text appears. If a turn produces no usable response and Gemini starts another attempt, the chat shows that it is retrying. When progress is unclear, MasterBao keeps the original task open.

Under Remaining allowances (使用额度), you can check the five-hour and weekly balances for Codex and Claude, your WorkBuddy credits, and the remaining allowance for each Antigravity model group. The screenshot uses sample figures.

![MasterBao Settings in light mode. Antigravity has Gemini 4 Carbon selected under Model and High under Reasoning effort. Remaining allowances appear below.](docs/images/desktop-settings-en.png)

## What can you use it for?

Say you have two PDF quotes from printers. Attach both to a single message and ask:

> I need 200 copies. Compare the two quotes, including shipping, and tell me which costs less. List any charges I should ask the printers to clarify.

When the recommendation comes back, ask “What if I order 300 copies?” The team can use the quotes already in the conversation. For a research brief, you might attach a draft and a spreadsheet, then ask the team to check the figures, flag conclusions the evidence doesn't support, and polish the Chinese.

![A group chat in which three assistants discuss a map for an open house. Each message and image is shown with its sender.](docs/images/task-group-chat-en.png)

## How the team edited its own project introduction

GPT drafted the original Chinese introduction, DeepSeek edited it, and GPT reviewed the changes. In the opening sentence, the first draft called MasterBao “a local macOS team chat app.” The final version said it was “a team chat app that runs on your Mac.” Adding a verb made it clear what *local* referred to. [Compare the original Chinese drafts, with English translations](examples/readme-polish/README.en.md)

## Why I built it

I had a lot of research material to write in Chinese. After working with these assistants side by side, I started giving each one the jobs it handled best.

**In WorkBuddy, I mainly use DeepSeek-V4.1-Flash to edit Chinese.** It's inexpensive and has a good ear for the language. I give it sentences that are grammatically fine but still sound awkward. For a complicated question, I put more trust in GPT and Claude.

**GPT is a workhorse.** Give it a clear assignment and it delivers. Give it a vague brief and it can spend a long time heading in the wrong direction. It takes a while to finish, and its Chinese has a style all its own that I find hard to read. I can't speak for its English. When it writes something for me in Chinese, I give it to DeepSeek for another pass.

GPT is my first choice for finding data and checking sources. It can reach most of the Chinese websites I use. If it hits a link it can't read, it often tries another way on its own. With Claude and WorkBuddy, I usually have to ask.

**Claude is the sharpest of the three in my experience.** It works quickly and handles difficult assignments well. Its biggest drawback for my research is that it can't open many Chinese websites, so a project that needs data from China can stall at the research stage. I still ask DeepSeek to polish its Chinese. Otherwise, I have few complaints. Account bans are a separate subject. In my experience, day-to-day use can be quite affordable.

| Assistant | What I value most | Where it falls short for me |
| --- | --- | --- |
| DeepSeek | Affordable, easy to access, and writes natural Chinese. | Struggles with more complex questions. |
| GPT | Good at creating images, especially 3D visuals. Takes the initiative when something goes wrong. | Its Chinese often doesn't sound like anything a person would say. |
| Claude | Fast and capable. Working with it feels the most like working with a person. | Many Chinese sites are out of reach, and I have to be careful with the account. |

Together, the three sometimes produced material I couldn't get from any one of them. The tedious part was being the go-between. Claude needed a figure, so I asked GPT to find it. GPT found the source, so I took it back to Claude. Once the draft was ready, I pasted it into DeepSeek. All that copying took time, and it was easy to pass along the wrong thing. I wanted to give the team the assignment, let the assistants talk to each other, and come back for the result. That's why I built the app.

**MasterBao is still an early project.** I started with the features I needed for my own research. I'd love to hear which tasks are worth giving to a team and what would make the results easier for you to read and verify.
