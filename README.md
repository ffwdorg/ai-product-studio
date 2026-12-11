# AI Product Studio

Have a product idea but no tech background? The AI Product Studio is a 30-minute guided session that helps nonprofit founders turn a product idea into a plan. The Studio, compatible with Claude, ChatGPT, and Gemini, walks you through questions about the problem you're solving and surfaces assumptions to test. You'll leave with a plan that covers what your product does, who it's for, and how to start building.

The AI Product Studio is built by [Fast Forward](https://ffwd.org/), an organization focused on scaling mission-driven AI. The tool uses the same lens Fast Forward applies to tech nonprofits. Fast Forward never sees what you type in a session. Your AI provider's privacy terms still apply.

## How to install the Studio

Download [**ai-product-studio.zip**](https://github.com/ffwdorg/ai-product-studio/raw/main/ai-product-studio.zip). The same file works in Claude, ChatGPT, and Gemini. Remember to keep it zipped.

To add the zip to the AI you use, follow the corresponding instructions:

- **Claude** (claude.ai or the desktop app): [Plugins in Claude](https://claude.com/docs/plugins/overview). Open **Plugins** in the sidebar, then **Add**, then **Upload**, and choose the zip. On Free, Pro, and Max plans, skills only appear once file creation is turned on in **Settings**.
- **ChatGPT**: [Plugins in ChatGPT](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt). Open **Plugins** in the sidebar, then **Add**, and upload the zip. If you do not see Plugins yet, it is still rolling out to your plan.
- **Gemini** (gemini.google.com): [Create & manage skills for Gemini Apps](https://support.google.com/gemini/answer/17094296). Open **Customize**, then **Skills**, then **Create**, then **Upload**, and choose the zip. Needs a personal Google account. Work and school accounts cannot use skills yet.

Once the zip is uploaded, start a new chat and type **Start the AI Product Studio**. The tool takes it from there.

### Claude Code

If you're installing the Studio through Claude Code, run these two commands in your terminal, one at a time. The first tells Claude Code where the Studio lives. The second installs it.

```
claude plugin marketplace add ffwdorg/ai-product-studio
```

```
claude plugin install ai-product-studio@ai-product-studio
```

Then open a new Claude Code session. Type `/ai-product-studio` and select it from the list. You can also run **Grill**, **Review**, and **Build plan** as separate skills in Claude Code.

## Before you start

The Studio isn't designed to create a finished build plan. The tool helps you refine your product idea, surface assumptions, and figure out where to start building.

Leave out any personal identifying information, including: names, contact details, and case records. If the Studio sees any, it will stop and ask you to remove those details. But it's best not to provide the information at all.

## How the Studio works

Start a new chat. Type **Start the AI Product Studio**.

The Studio works in three stages:

1. **Idea.** Describe one real moment when the problem shows up. Then explain why it happens, how big the problem is, and what should change.
2. **Choices.** Decide what AI should handle and how people will use the product. The Studio will surface assumptions your plan rests on.
3. **Plan.** The Studio writes the plan, also known as a product requirements document (PRD). The PRD includes a product overview, building notes, open questions, and instructions on how to proceed.

After the Studio creates the PRD, choose your next step in the same chat or a new conversation: **Fill the gaps**, **Review**, or **Build plan**.

If you want to skip ahead, you can jump to any of the following steps. You can also redo one at any point. Just type the step's name or say what you want in your own words.

| **Step** | **What it does** |
|---|---|
| **Idea** | Starts the session and plays your problem back so you can correct it |
| **AI jobs** | Lists what AI could do for the people you serve and flags the best fits |
| **Setup** | Asks two questions: how people will use the product, and what it runs on |
| **Assumptions** | Names assumptions and ranks them by what could affect the product most |
| **PRD** | Writes a first plan from the whole session and lists open questions |
| **Fill the gaps** | Asks the PRD's open questions one at a time, then updates the PRD |
| **Grill** | Challenges your idea one question at a time |
| **Review** | Reads the finished PRD like an outsider and tests its biggest claims |
| **Build plan** | Turns the PRD into four files a coding agent can build from |

## Updating the Studio

Your AI won't automatically update the Studio. The Studio is whatever version of the zip file you uploaded, even after we release a new version. The download link above always has the latest one.

To get the newest version:

1. Download the zip again.
2. Remove the old Studio plugin or skill from your AI.
3. Upload the new zip.

Not sure which version you have? Ask the Studio, "What version are you?"

Using Claude Code? Run `claude plugin update ai-product-studio@ai-product-studio`, then restart Claude Code.

## Help us improve

Tell us [how the session went](https://survey.ffwd.org/ai-product-studio), even if you stopped midway. It will only take two minutes.

If you encounter an urgent fix, please email [hello@ffwd.org](mailto:hello@ffwd.org) or [open an issue in GitHub](https://github.com/ffwdorg/ai-product-studio/issues).

## License

[CC BY 4.0](https://github.com/ffwdorg/ai-product-studio/blob/main/LICENSE). Use, adapt, and share it, with credit to Fast Forward.
